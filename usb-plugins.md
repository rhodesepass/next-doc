# USB 插件的安装和开发

通行证的「设置 → 连接与设备 → USB 模式」保留「管理 APP」「FIDO 密钥」「文件 / MTP」「仅充电」。接上电脑后，主界面还会显示已安装且满足运行条件的 USB 插件。每个插件只在本次选择时启用，退出后恢复常规模式。超过六项时可继续滑动。

| 应用 | 包 ID | 运行方式 | 退出方式 |
| --- | --- | --- | --- |
| [蓝牙适配器](connections.md#蓝牙适配器) | `usb_ble` | 后台运行，电脑通过 USB 使用通行证的 BLE。需要 HCI 设备节点，系统盘安装 | 选择另一个 USB 模式或拔线。主界面为其他前台应用退出时也会结束后台插件 |
| [USB 副屏](connections.md#有线和无线副屏) | `usb_display` | 前台运行，包内带接收器和客户端光盘映像 | 短按机身键，选择「退出 USB 副屏」。电脑停止发送时会回到等待页 |

## 安装和移除

先配套更新主界面 `drm_app` 和 USB 服务 `usb`，再安装所需的应用。使用旧主界面可能仍看到固定入口。使用新版主界面和旧 USB 服务时只显示内置功能。蓝牙适配器还需要支持 SPI0 op 10 的 C3 固件与提供 [`/dev/epass-bmc-hci`](linux.md#spi0-蓝牙控制器) 的 Linux 驱动。USB 副屏不依赖该节点。无线副屏继续使用预装的无线入口和系统接收器。

在 Android 管理器中打开「应用 → 应用包 → ⋮ → 选择 .eppk 应用包」，分别安装需要的包。通行证上也可从「设置 → 系统维护 → 系统与应用更新」安装本地包或移除已安装版本。这两个应用在普通应用列表中隐藏。移除前先退出该模式。若同一个应用还有其他有效副本，目录会按[包选择规则](ota-and-packages.md)切换到可用副本。

开发机上载入 SDK 环境，在通行证选择「管理 APP」。以下命令以当前构建的可选应用目录为例，单独下载的包也可将文件路径直接传给 `install`。确认管理接口连接的是目标设备，按实际需要逐条执行。

```sh
epntool package install usb_ble --scope app --feed output/images/apps
epntool package install usb_display --scope app --feed output/images/apps
epntool package list --scope app
```

卸载时使用包 ID。

```sh
epntool package remove usb_ble --scope app
epntool package remove usb_display --scope app
```

## 声明新模式

沿用普通版本 2 应用包。在 `appconfig.json` 中增加 `usb_mode`，为每个应用分配独立 UUID。参考[后台应用清单](../epass_applications/applications/usb_ble/appconfig.json)和[前台应用清单](../packages/epass-remote-disp/usb_display/appconfig.json)。

| 字段 | 约定 |
| --- | --- |
| `id` | 用作 USB 服务中的模式标识，匹配 `[a-z][a-z0-9_-]{0,30}`。保留 `greeter`、`epass`、`mtp`、`fido`、`charge`、`none`。两个选中应用声明同一个模式时，两项都不显示 |
| `name`、`description` | 非空的菜单标题与说明，分别最多 39、383 个 UTF-8 字节。标题使用单行 |
| `exclusive`、`requires_host`、`remember` | 当前协议固定为 `true`、`true`、`false`，表示独占控制器、要求连接主机、本次连接有效 |
| `hide_from_apps` | 可选，默认 `false`。设为 `true` 时仅从 USB 菜单启动 |
| `requires_bmc_hci` | 可选，默认 `false`。设为 `true` 时检查 HCI 节点，启动前检查飞行模式 |

打包工具检查声明和可执行入口。包管理器提交安装或移除事务后更新目录并通知主界面重扫，注册信息来自当前选用的应用清单。无需另写安装脚本、维护第二份注册表或修改内置枚举。打开选单时按 USB 服务的能力位、主机连接状态和硬件条件过滤，选择时再核对 UUID、模式 ID 和入口。

主界面以包目录为工作目录，给入口传入 `--usb`。前台应用使用 `type: "fg"`，沿用 `/tmp/appstart` 和 `S01app` 的退出码 2。后台应用使用 `type: "bg"`，主界面继续运行。插件先独占 `/run/epass-usb-plugin.lock`，通过本地控制通道请求 `acquire <id>`，取得 `OK` 才能绑定 UDC。退出时先拆除 gadget，再释放锁。后台插件须响应控制连接的 `stop` 和断开事件。已知布局的残留由服务回收，自定义布局需配套清理。交接和恢复流程见 [USB 服务与插件协议](../packages/usb_aio_handler/README.md#usb-插件)。

在应用合集中开发后台插件时，链接[客户端](../epass_applications/applications/common/usb_plugin/usb_plugin.c)目标 `epass_usb_plugin`，引用 [usb_plugin.h](../epass_applications/applications/common/usb_plugin/usb_plugin.h)。独立应用使用配套的 D1s SDK 时，引用 `<epass/usb_plugin.h>` 并链接 `-lepass_usb_plugin`。

以蓝牙适配器为例，[入口](../epass_applications/applications/usb_ble/src/ble_main.c)用模式 ID `ble` 请求接管并监听停止事件，[gadget 配置](../epass_applications/applications/usb_ble/src/gadget.c)负责创建和清理 USB 设备，[传输模块](../epass_applications/applications/usb_ble/src/ble_module.c)在 USB 和 HCI 之间转发数据。安装和卸载时使用包 ID `usb_ble`。

## 开发版构建

蓝牙适配器由 [epass-applications](https://github.com/rhodesepass/epass-applications) 的 `eprv` 分支维护，在[应用登记表](../epass_applications/applications/CMakeLists.txt)中仅启用 D1s。USB 服务负责控制器交接和异常恢复。只重建 `usb_aio_handler` 不会更新蓝牙适配器。

Buildroot 已[锁定配套提交](boot-and-images.md#从上电到主界面)。构建锁定版本时按[系统与应用发布](workspace.md#系统与应用发布)跳过本地覆盖。仅在联调工作副本时，将以下四个源码目录合并到本地 `local.mk`。按实际位置设置 `USB_PLUGIN_TREE`，保留其他包的配置。

```make
USB_PLUGIN_TREE = $(abspath $(TOPDIR)/..)
EPASS_APPLICATIONS_OVERRIDE_SRCDIR = $(USB_PLUGIN_TREE)/epass_applications
EPASS_DRM_APP_OVERRIDE_SRCDIR = $(USB_PLUGIN_TREE)/packages/drm_app_neo
USB_AIO_HANDLER_OVERRIDE_SRCDIR = $(USB_PLUGIN_TREE)/packages/usb_aio_handler
EPASS_REMOTE_DISP_OVERRIDE_SRCDIR = $(USB_PLUGIN_TREE)/packages/epass-remote-disp
```

首次切换源码后，在已配置的 `buildroot-next/` 中依次执行以下命令。[应用合集配方](../buildroot-next/package/epass_applications/epass_applications.mk)会先清空 `output/target/app/`，再安装 CMake 的 `applications` 组件，其中 `usb_ble` 目标的程序和清单位于 `output/target/app/usb_ble/`。副屏须在这之后安装，才能保留 `output/target/app/usb_display/`。

```sh
make -j16 epass_applications-reconfigure
make -j16 usb_aio_handler-reconfigure epass_drm_app-reconfigure
make -j16 epass-remote-disp-reconfigure
```

后续只改蓝牙适配器时可运行 `make -j16 epass_applications-rebuild`。若还需打包 USB 副屏，随后运行 `make -j16 epass-remote-disp-reinstall` 恢复已构建的副屏目录。

生成系统镜像时，[镜像打包脚本](../buildroot-next/board/rhodesisland/epass-next/scripts/package-root.py)把两个独立应用放进 `output/images/apps`。单独更新应用时可在已载入 SDK 的终端分别打包，两个命令使用独立输出目录，防止后一次覆盖前一次的 `packages.json`。若沿用已安装版本的 `app_ver`，打包时用 `--revision` 指定更高的修订号。

```sh
epntool package pack output/target/app/usb_ble --feed output/usb-ble-feed
epntool package pack output/target/app/usb_display --feed output/usb-display-feed
```

安装单独打包的应用时，把[安装命令](#安装和移除)中的 `--feed` 改为对应的输出目录。仅用 SDK 交叉编译蓝牙适配器时，见[应用构建说明](../epass_applications/applications/usb_ble/README.md#构建与安装)。安装后按 [USB 插件联调](testing.md#usb-插件联调)和[蓝牙适配器联调](testing.md#蓝牙适配器联调)验证。
