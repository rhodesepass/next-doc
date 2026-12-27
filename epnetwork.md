# epnetwork 3

适用于 D1s 和 ESP32-C3 组合。设备的 Wi-Fi 接口和 IPv4 TCP 栈在 C3 上，D1s 应用通过 Unix 套接字访问 `epnetworkd`。主界面无需常驻才能保持租约。配网入口和手机管理流程见[连接与客户端](connections.md#设备配网和飞行模式)。

## 安装与版本

应用加载 SDK 的 `environment-setup` 后可用以下命令检查开发文件。跨包联调先确认 [local.mk](workspace.md#联调首级和-bmc) 中的源码覆盖。

```sh
pkg-config --atleast-version=3 epnetwork
pkg-config --cflags --libs epnetwork
pkg-config --cflags --libs epnetwork-tls
pkg-config --cflags --libs epnetwork-http
```

`epass_applications` 在 SDK 安装头文件、静态库与 pkg-config 描述，在根文件系统安装 `/usr/sbin/epnetworkd` 和 `/usr/bin/epnetctl`。启动脚本为 [S00epnetwork](../buildroot-next/board/rhodesisland/epass-next/overlay/etc/init.d/S00epnetwork)。TLS 由 `epass-crypto` 提供静态 mbedTLS 3.6，系统信任根由 Buildroot `ca-certificates` 安装至 `/etc/ssl/certs/ca-certificates.crt`。更新静态库后要重新链接应用。旧版已链接的应用继续用原来的独占文件锁，无法同时加入共享会话。

## 网络租约

所有对象先清零。在工作线程调用，返回负值时按 Linux errno 处理。一个进程可以持有多份租约，每份租约对应独立的控制连接。请勿复制句柄后重复释放，跨线程关闭前应先让使用者停止。最后一份主动租约结束时关闭物理网络，手机仍在借用时等它归还。应用崩溃后服务通过控制连接关闭来回收资源。

| `epnetwork_acquire` 策略 | 已有本地网络 | 无本地网络 |
| --- | --- | --- |
| `EPNETWORK_STA` | 共享 STA，AP 占用时返回 `-EBUSY` | 使用已保存的网络，无配置返回 `-ENOENT` |
| `EPNETWORK_AP` | 共享本地热点，STA 占用时返回 `-EBUSY` | 创建带随机凭据的临时热点 |
| `EPNETWORK_ANY` | 复用本地网络 | 尝试已保存的 STA |
| `EPNETWORK_FOLLOW` | 跟随当前本地网络 | 可提前登记监听，不触发联网 |

C3 同时使用一种 Wi-Fi 模式。本地热点最多接入两台 Wi-Fi 终端，手机专用管理热点限一台。专用热点不向普通应用开放 TCP。通行证「设置 → 连接与设备 → 无线网络 → 保持 Wi-Fi 连接」对应系统 STA 租约，关闭时其他主动租约不受影响。飞行模式撤销活动连接并暂停监听，关闭飞行模式后由系统开关或新的主动申请联网。

`epnetwork_status` 读设备状态。用 `epnetwork_lease_status` 查询自己能使用的网络，`epnetwork_wait_change` 等待状态、错误或代次改变，返回 1 时已更新传入的快照。通用接口的 token 是状态比较用的代次标识，不能用于 HTTP 管理。设备上的程序仍处于同一受信环境，租约用于资源归属，不构成不可信应用沙箱。

## 后台监听

以下函数由工作线程调用。监听和流分别释放，两个句柄的生存期都不能超过租约。示例中 `handle_client` 自行处理短读写和超时，返回后由调用者关闭流。

```c
#include <epnetwork.h>
#include <errno.h>
#include <stdatomic.h>

int handle_client(epnetwork_tcp_t *client);

int serve(atomic_bool *stop)
{
    epnetwork_lease_t lease = {0};
    epnetwork_status_t status;
    epnetwork_tcp_listener_t listener = {0};
    int rc = epnetwork_acquire(&lease, EPNETWORK_FOLLOW, &status);
    if (rc < 0) return rc;
    rc = epnetwork_tcp_listen(&listener, &lease, 8080, 1, NULL);
    while (!rc && !atomic_load(stop)) {
        epnetwork_tcp_pollfd_t item = {.listener=&listener, .events=EPNETWORK_ACCEPT};
        rc = epnetwork_tcp_poll(&item, 1, 250);
        if (rc < 0) break;
        if (!rc) continue;
        if (!(item.revents & EPNETWORK_ACCEPT)) { rc = -EIO; break; }
        epnetwork_tcp_t client = {0};
        rc = epnetwork_tcp_accept(&listener, &client, NULL);
        if (rc == -EAGAIN) { rc = 0; continue; }
        if (rc < 0) break;
        handle_client(&client);
        epnetwork_tcp_close(&client);
    }
    epnetwork_tcp_listener_close(&listener);
    epnetwork_release(&lease);
    return rc;
}
```

- 用 `epnetwork_tcp_listener_status` 区分 WAIT_NETWORK、LISTENING、SUSPENDED、LISTEN_ERROR 和 CLOSED。FOLLOW 在离线时可注册，只有 LISTENING 才能公布端点。端口为 1–65535，保留系统 HTTP 的 80，重复绑定返回 `-EADDRINUSE`。backlog 取正值，C3 目前按 1 处理。
- 设备预算为 2 个监听加 3 个活动流，主动与接入流共用配额。连接额度满时回收新接入，应用可能收到 `-EMFILE`。端点地址均为 IPv4 文本，端口使用主机字节序。`epnetwork_tcp_addresses` 查询已连接流的本端和对端。
- 同一轮 `epnetwork_tcp_poll` 最多查询同一租约的五个对象，每项只指定 listener 或 stream。返回就绪项数，超时返回 0，超时参数单位毫秒。收到 READ 或 HUP 后继续读完剩余字节。流失效时关闭本地句柄并重建应用协议会话。
- 单次发送上限 84 字节，读取上限 1920 字节。`-EAGAIN` 表示暂不可用。按实际成功字节数移动指针，不能假设一次调用传完全部数据。避免在一个客户端上阻塞其他连接，按就绪事件分配读写机会。非空读取返回 0 表示 EOF。收发进度未知时关闭流，不自动重发。
- 断网、IP 变化、管理切网、副屏流和升级期间，旧流不可继续使用。监听在本地网络恢复后重新绑定，旧客户端须主动重连。若服务进程本身重启，应用要重新申请租约、登记监听。

## TLS 和 HTTP

`epnetwork_tls.h` 封装 mbedTLS。普通客户端用 `epnetwork_tls_connect`，已有流用 `epnetwork_tls_wrap`，服务端在 TCP accept 后调用 `epnetwork_tls_accept`。传入有效流后由 TLS 层接管，握手失败也负责关闭。用 `epnetwork_tls_read/write` 收发，再调用 `epnetwork_tls_close`。已有协议栈也可只用 `epnetwork_mbedtls_bind` 绑定字节流回调，自行管理 TLS 对象和 TCP 生存期。

客户端要求可信证书和主机名匹配，默认使用系统 CA 包，`ca_file` 可指定独立的测试或私有信任根。校时失败先修复系统时钟。服务端必须设置 `cert_file` 和 `key_file`，需要双向认证时再指定 `require_client_cert` 和 `ca_file`。不要在分发包内放真实设备私钥。调用失败时可读取 `tls_error` 和 `verify_flags`。

`epnetwork_http.h` 的 `epnetwork_http_request` 使用已取得的网络租约，支持 HTTP/1.1、HTTPS、自定义请求头和正文、流式回调、Content-Length、分块和关闭定界。返回 0 只表示收到完整响应，还要检查 `result.status`。默认正文限制为 4 MiB，重定向默认关闭。仅无正文的 GET/HEAD 可以跟随，最多十次。跨来源不转交自定义请求头，配置客户端证书时禁止跨来源，拒绝 HTTPS 降为 HTTP。回调可能在发生错误前已经收到部分正文，下载时可先写临时文件，最终核对成功再替换。

旧版 `epnetwork_http_get` 仍经 C3 的明文 HTTP 客户端，正文上限 4096 字节。新代码优先选择上述独立模块。

## 启动和排查

在通行证 Linux shell 中运行 `epnetctl status`，核对模式、地址、状态、代次和系统常开开关。用 `epnetctl hold ap` 或 `epnetctl hold sta` 维持临时租约，前台命令退出即释放。系统开关可通过 `epnetctl keep on` 和 `epnetctl keep off` 操作。避免在应用运行时直接读写共享的 sysfs 请求节点。

后台应用可使用 [FOLLOW 策略](#后台监听)预先登记端口。只有监听状态为 `LISTENING` 时才向客户端公布地址。验证方法见[联网应用](testing.md#联网应用)。
