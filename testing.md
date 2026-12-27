# 测试、日志与现场取证

## SPI NAND 与 FEL 擦除

在已有完整镜像和 host-epntool 的工作区根目录运行。以下测试使用模拟寄存器、模拟 NAND 和本地镜像，不会擦写设备。

```sh
out=$(mktemp -d)
make -j8 -C packages/srgnboot test
cc -O2 -Wall -Wextra -Werror -Ipackages/srgnboot -Ipackages/srgnboot/boot-common \
    buildroot-next/package/srgnboot/test-erase-nand.c -o "$out/test-erase-nand"
"$out/test-erase-nand"
buildroot-next/output/host/lib/epntool/venv/bin/python -m unittest discover \
    -s buildroot-next/package/epntool -p test_erase.py
```

首级测试覆盖 READ ID、ECC、坏块缓存、频率回退、设备树和维护擦除范围。FEL 测试覆盖只探测不解锁、三种容量的最后一批、越界拒绝、保留坏块和空白校验失败。主机测试检查每批回执和异常中止。接板验收还需对照芯片型号、Linux 的 MTD 分区大小和实际读写。仅在明确允许清空设备时执行[擦回空片待刷](flashing.md#擦回空片待刷)。

### 用户卷扩容

在工作区根目录用 [QEMU 测试](../buildroot-next/package/epass-tools/test-grow-vm.sh)验证[已有用户卷自动扩容](boot-and-images.md#已有用户卷自动扩容)。主机需有 x86_64 静态 BusyBox、可静态链接的 C 编译器、rsync、mtd-utils、cpio 和 QEMU。使用内建 nandsim、UBI、UBIFS、LZO、UBIFS 扩展属性、devtmpfs、procfs、sysfs、串口控制台并支持 gzip initramfs 的 x86_64 测试内核。先重建 epass-tools 生成空 UBIFS 模板。下面的 `KERNEL_IMAGE` 指向测试内核。

```sh
make -j8 -C buildroot-next epass-tools-rebuild
KERNEL_IMAGE="$KERNEL_IMAGE" bash buildroot-next/package/epass-tools/test-grow-vm.sh
```

虚拟机用 Linux NAND 模拟器和真实 UBI、UBIFS，替代板上的分区名和 BMC 控制节点。按 128 → 256、256 → 512、128 → 512 MiB 三种组合检查文件系统可用空间增长和重复启动。注入控制请求失败、临时卷文件损坏、切换前失败和切换后扩容失败，重新挂接 UBI 后检查文件内容、属主、权限、硬链接、符号链接、FIFO、白化设备及扩展属性。每组都应出现 `DATA_GROW_PASSED`。实机还需检查迁移时长、BMC 超时、断电重启和实际挂载容量。

另可在主机单独运行[布局与恢复出厂测试](../buildroot-next/board/rhodesisland/epass-next/tests/test_layout.py)。它使用 BusyBox 和临时目录，恢复出厂用例还会编译主程序中的 `factory_reset.c`。请将 `DRM_SRC` 指向待验证的 `drm_app_neo` 源码根目录。以下示例适用于已展开配方源码的默认输出树。

```sh
rev=$(awk '$1 == "EPASS_DRM_APP_VERSION" { print $3 }' buildroot-next/package/epass_drm_app/epass_drm_app.mk)
DRM_SRC="$PWD/buildroot-next/output/build/epass_drm_app-$rev" \
    python3 buildroot-next/board/rhodesisland/epass-next/tests/test_layout.py
```

## 无线文件与管理器

从[工作区根目录](workspace.md#仓库与目录)运行。第一组用主机 C 编译器验证 [BLE 请求限制](../packages/bmc_fw/tests/test_ble_read_files.py)和 [Linux 文件服务](../packages/bmc_fw/tests/test_wifi_files.py)，需要 UBSan、本机回环和 Unix 套接字。第二组运行 Android 单元测试，环境见[手机工程](../epass-next-mobile/README.md)。两组都不需要接设备。

```sh
python3 -m unittest discover -s packages/bmc_fw/tests -p 'test_*files.py'
python3 -m unittest discover -s buildroot-next/package/epass-tools/tests -p 'test_epnfiles*.py' -v

out=$(mktemp -d)
cc '-DEPASS_TEST_VOLUME="."' buildroot-next/board/rhodesisland/epass-next/src/epnfiles.c -o "$out/epnfiles"
export EPNFILES_HOST="$out/epnfiles"
cd epass-next-mobile
./gradlew :androidApp:testDebugUnitTest \
  --tests '*.DeviceFilesPageTest' --tests '*.DeviceFileRulesTest' \
  --tests '*.DeviceUploadTest' --tests '*.DeviceUploadHostTest' --tests '*.DeviceDownloadsTest' \
  --tests '*.TerminalInputTest' --tests '*.WirelessTerminalTest' \
  --tests '*.DeviceFeaturesTest' --tests '*.BadgeLibraryTest'
```

[SD 卡隔离测试](../buildroot-next/package/epass-tools/tests/test_epnfiles_sd.py)需要 `bwrap` 和创建用户命名空间的权限。它用私有临时文件系统模拟 `/sd` 未挂载和挂入无关卷的情况，检查请求失败后没有在底层目录误写文件。

[上传冲突测试](../buildroot-next/package/epass-tools/tests/test_epnfiles_guard.py)在最终改名时模拟同名创建、替换、原地修改和中断，检查新旧文件能否保留。[扩列图测试](../buildroot-next/package/epass-tools/tests/test_epnfiles_dispimg.py)检查 NAND 预留 5 MiB 的边界。 [DeviceUploadHostTest](../epass-next-mobile/androidApp/src/test/java/cc/iccmc/epassnext/wireless/DeviceUploadHostTest.kt) 通过 `EPNFILES_HOST` 调用主机版文件服务，未设置时会跳过。

按 [Android 文件管理](connections.md#android-文件管理)检查 UTF-8 路径长度、新建文件夹、同名覆盖前的复核、改名回执丢失和取消后的清理。上板用专门的测试目录，分别在内置存储和 SD 卡传输 65536 与 65537 字节的样本，核对传输方式及最终内容。整包与换卡测试见[更新与换卡逻辑](ota-and-packages.md#验证手机端的更新与换卡逻辑)。

## 擦身通信与名册同步

在包含射频状态和名册同步改动的联调工作树中，从工作区根目录执行以下主机测试。需要 C 编译器和 zlib 开发文件。

```sh
python3 -m unittest discover -s packages/bmc_fw/tests -p 'test_bmc_pass*.py' -v
python3 buildroot-next/package/epass-tools/tests/test_pass_sync.py -v
```

- [BMC 名片测试](../packages/bmc_fw/tests/test_bmc_pass.py)检查编解码、去重和存储。[主机模拟程序](../packages/bmc_fw/tests/bmc_pass_host.c)还覆盖满环转存、部分确认、清空或重置中断、屏蔽表写入失败。[射频测试](../packages/bmc_fw/tests/test_bmc_pass_rf.py)模拟广播及扫描失败和重试。注意确认输出含 `test_gap_failures_and_retry`，较早的检出可能只有名片用例。
- [同步测试](../buildroot-next/package/epass-tools/tests/test_pass_sync.py)分别运行 `epnbmc` 和主界面的同步逻辑。检查写盘失败时不越过失败批次、重试不重复入册、无效正文先隔离再确认。可用 `DRM_SRC` 指定主界面源码目录。未指定时使用 `buildroot-next/dl/epass_drm_app/` 下配方对应的源码压缩包，缺少该缓存时跳过 UI 组。
- 实机双向测试可用另一台已启用擦身且已保存名片的通行证。若工作区另有 `testTools/espBMCTest/`，也可用已装该测试程序的 ESP32-S3 对端，通过 `status` 和 `list` 检查实际收发。使用测试名片，分别核对两端接收结果。BMC 的待同步数和主界面的未读数含义见[名册同步与故障排查](connections.md#擦身名册同步与故障排查)。

## 联网应用

见 [epnetwork 3](epnetwork.md)。从工作区根目录运行[网络租约测试](https://github.com/rhodesepass/epass-applications/blob/65f8bf72f3b23bb754f749cd1d2a7e37e6bfd188/applications/common/epnetwork/tests/lease.c)和服务端集成测试。若本地应用和 BMC 仓库位于别处，调整下方变量。用未加载交叉编译环境的主机 shell，准备独立的临时目录。

```sh
net=epass_applications/applications/common/epnetwork
out=$(mktemp -d)
cc -std=gnu11 -Wall -Wextra -Werror "$net/tests/lease.c" -o "$out/lease"
"$out/lease"
BMC=packages/bmc_fw OUT="$out" sh "$net/tests/host.sh"
```

第二组运行 SDK、真实网络服务、C3 TCP 命令处理器和本机回环 socket。Wi-Fi、sysfs 和 SPI 由测试桥模拟。验证旧版 TCP 接口、FOLLOW 离线注册、同模式共享、AP/STA 互斥、端口冲突、短写、EOF、异常退出清理、切网与飞行模式恢复。另设 `MBEDTLS` 指向主机版 mbedTLS 3.6 安装前缀，脚本还会通过 OpenSSL 生成临时证书，测试双向 TLS、主机名错误、明文降级、HTTP 分块、截断和正文限制。只在临时目录中运行，用完移除测试证书。

实机验证从工作区根目录进入构建树，载入 `. output/host/environment-setup`，使用 `$CC` 和 `pkg-config --cflags --libs epnetwork` 构建 `tests/echo.c`。在通行证临时目录执行，参数选 `ap`、`sta` 或 `follow`。从受控电脑同时连接端口 23450 和 23451，发送不同长度的二进制并逐字节核对，保留空闲连接超过 30 秒，再断开重连。保持 BLE 连接测试 1 MiB 文件回读，检查 `epnbmc wifi-status` 中的堆余量和文件错误计数。不要将含凭据的完整回复存入仓库。

实机双向 TLS 互操作测试使用 `$CC -UNDEBUG -pthread "$net/tests/https.c" $(pkg-config --cflags --libs epnetwork-http) -o "$out/https"`。将程序和同一轮主机测试生成的 `ca.pem`、`server.pem`、`server.key` 放入通行证独立临时目录，私钥仅允许属主读取。保留客户端私钥和 CA 私钥在电脑上。在通行证已连接本地网络时进入该目录执行 `./https --serve`。45 秒内在电脑上从证书目录运行下列命令，`IED_IP` 取通行证本地地址。使用主机测试签发的 localhost 测试证书，预期回显 `hello world`。验证后清理两端临时文件。

```sh
curl --http1.1 --noproxy '*' --resolve "localhost:23452:$IED_IP" \
  --cacert ca.pem --cert client.pem --key client.key https://localhost:23452/test
```

手机测试用 `WifiBoardTest.sharedNetwork`。传入蓝牙管理地址 `epassAddress` 和 `epassNetworkTest` 参数，`reuse` 验证本地网络复用，`keep` 验证手机选「保留当前连接」，`take` 验证手机选「切换热点」后恢复。临时切网会中断现有连接，只能用于实验设备。需要先在通行证启动本地网络。另运行 `WifiBoardTest.roundTrip` 核对批量上传、下载、替换冲突和回执丢失。

验证后台监听恢复时，先在未联网状态启动 `echo follow`，再申请本地热点。核对监听状态和回传内容。释放热点后再次申请，原连接应断开，新连接应能继续收发。

## 没有接板时，先回放一次主菜单

在 Linux 主机用 SDL 运行主 UI。需要宿主机编译器、SDL2、FFmpeg、FreeType、Fontconfig、libpng 和 libdrm 开发文件。下面从工作区根目录开始，在普通 shell 中构建 PC 程序；交叉编译工具链环境留给板端构建。已有 `drm_app_neo/build_pc/app_pc_720` 时可从第二段开始。[PC 构建配置](https://github.com/rhodesepass/drm_app_neo/blob/e3bd6d370d1bafdaea5d798d194f996c2dab2292/CMakeLists.txt)

```bash
cmake -S drm_app_neo -B drm_app_neo/build_pc -DTARGET_PC=ON
CPATH="$PWD/buildroot-next/board/rhodesisland/epass-next/src${CPATH:+:$CPATH}" cmake --build drm_app_neo/build_pc --target app_pc_720 -j
```

```bash
cd drm_app_neo/build_pc
out=$(mktemp -d)
SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy \
  EPASS_AUTOKEY='1500:end:100' EPASS_SHOT_MS=4500 EPASS_SHOT="$out/menu.bmp" \
  ./app_pc_720 >"$out/run.log" 2>&1
file "$out/menu.bmp"
```

从播放态开始，1500 毫秒时按住模拟机身键 100 毫秒再松开，4500 毫秒时写出 720×1280 的 BMP 并退出。打开图片应看到主菜单；若只见背景，先对照日志里的 `[sdl] autokey`、UI 初始化和 `EPASS_SHOT saved`。工作目录会影响 `./pcdata` 素材及设置。 [本例输出（PNG）](references/sdl-menu-720.png)

`EPASS_AUTOKEY` 接受按时间排列的 `毫秒:键名[:持续毫秒]` 序列，逗号分隔；键名为 `end`、`left`、`right`、`enter`、`esc`。例如 `1500:end:100,2600:right,3500:enter` 可打开菜单、移动焦点并选择。需要检验按键逻辑时，把预期页面、焦点或退出码也写进断言。项目已有对比两次截图、检查模态窗口和长短按的 [SDL 输入回归脚本](https://github.com/rhodesepass/drm_app_neo/blob/e3bd6d370d1bafdaea5d798d194f996c2dab2292/scripts/test_sdl_input.py)；它要求同时构建 Debug 版 360 和 720 两个目标，并安装 Python Pillow。

## 按改动选择测试

应用包管理器的[发布检查](../buildroot-next/package/epass-packages/README.md#检查应用目录发布)包括制包解包、并发导入、组件和清单切换、无线读取。默认查找 `packages/srgnboot` 下的 `sha256.c` 与 `sha256.h`。源码单独存放时，用 `SRGNBOOT_DIR` 指向包含这两个文件的目录。

- **擦身总开关**可用 `ctest --test-dir drm_app_neo/build_pc -R streetpass --output-on-failure` 回放两个主题下的取消、长按返回、首次开启和再次开启，覆盖先建名片与先开总开关两种顺序。运行 SDL 程序时设置 `EPASS_STREETPASS_NEW=1` 可模拟未创建名片、尚未确认的设备。控制器端执行 `python3 packages/bmc_fw/tests/test_bmc_pass.py`。
- **改主程序逻辑**：在工作区根目录执行 `cmake --build drm_app_neo/build_pc -j`，再执行 `ctest --test-dir drm_app_neo/build_pc --output-on-failure`。用 `ctest --test-dir drm_app_neo/build_pc -N` 可以查看这个构建树登记了哪些用例。列表布局和菜单渲染还可用项目单列的 `check_catalog` 目标。[主程序测试入口](https://github.com/rhodesepass/drm_app_neo/tree/e3bd6d370d1bafdaea5d798d194f996c2dab2292/tests)
- **改独立应用**时先在主机用 `-DBUILD_TESTING=ON` 配置 epass_applications，构建后运行 `ctest --test-dir "$BUILD" --output-on-failure`。`app_runtime` 测试信号、资源路径和设置存储，`app_ui` 用模拟 HAL 测试 LVGL、输入、双缓冲提交和异常清理。再用[独立 SDK 示例](applications.md#用-sdk-编写原生应用)检查编译和制包。首次设置、读卡、硬解、真实按键和显示时序按[用户态部署](applications.md)上板复测。
- **改刷机工具或镜像**：在工作区根目录用 `python3 buildroot-next/package/epntool/test_epntool.py` 和 `python3 -m unittest discover -s buildroot-next/flasher/tests -p 'test_flash*.py'` 验证目标选择、桥接、写入和回读逻辑。再对计划使用的参数执行 `--dry-run` 并确认分区。写后按[刷写与回读](flashing.md)比对摘要，重启后再查实际功能。
- **改触摸或显示**：先用[板端输入回放](input-testing.md)复现手势，再取[板端截图](screen-capture.md)核对界面。电极灵敏度、面板亮度、闪烁、撕裂和物理拔插需要在实物上观察；截帧只能说明采样时可读的缓冲内容。
- **新板整机检查**：在已配置的 Buildroot 树执行 `make -j8 epass-factory-qc` 生成工位包。工位通过 FEL 加载 RAM 自检，按 SID 保存报告。根据报告分别记录自动检测、操作员目视和跳过项。[工位操作与报告说明](../buildroot-next/factory-qc/README.md)

使用带发布基准的工位包恢复检查时，运行 `python3 qc.py --resume --verify-installed`。工位会先比较运行中的 RAM 自检基准和当前包的 `installed.sha256`，再核对 OpenSBI、boot、rootfs 的长度与摘要。若基准缺失或不匹配，请从正确的工位包重新启动自检。输入复测 `--inputs` 需单独运行。

结束自检后查看报告的 `park`，C3 和 CH32 的 `OK`、`PASS` 均表示正常停测。遇到停测超时、面板未退出或进程异常时，查看 `park_details` 和 `park_status`。停测信息与测试判定分别记录。

### 侧滑输入法

引擎回放只需要 C 编译器。用 [测试用例](../buildroot-next/package/epass-ime/src/test.c) 检查编码、字节限制、滑选、长按、控制键和 HID 事件。

```bash
ime=buildroot-next/package/epass-ime/src
out=$(mktemp -d)
cc -std=c11 -Wall -Wextra -Werror "$ime/engine.c" "$ime/dictionary.c" "$ime/test.c" -o "$out/epass-ime-test"
"$out/epass-ime-test"
```

先在 Buildroot 构建 `epass-ime-data`，再从工作区根目录沿用上面的 `ime` 和 `out` 运行词库测试。

```bash
dict="$PWD/buildroot-next/output/target/usr/share/epass-ime/words.bin"
cc -std=c11 -O2 -DIME_DICTIONARY="\"$dict\"" "$ime/engine.c" "$ime/dictionary.c" "$ime/test_dictionary.c" -o "$out/epass-ime-dict"
"$out/epass-ime-dict"
```

词库测试追加参数 `all` 时从标准输入逐行读取「九键编码 词条」并检查候选。设备内存测试用 SDK 编译 `test_memory.c`，在进程内用 LVGL 分块缓冲重放输入，无需接管屏幕。参数 `engine` 只跑输入引擎，遍历四位编码。`once` 回放一轮界面，不带参数回放三轮。对比同一程序有无词库时的匿名内存、词库映射 RSS、私有脏页及关闭后的释放情况。整机 MemAvailable 受其他进程影响，不能直接当作词库开销。

```bash
. buildroot-next/output/host/environment-setup
$CC -O2 -UNDEBUG "$ime/test_memory.c" $(pkg-config --cflags --libs epass-ime) -o /tmp/ime-mem-check
epntool usb put --perm 0755 /tmp/ime-mem-check /tmp/ime-mem-check
epntool usb exec --shell-timeout 60000 /tmp/ime-mem-check engine
epntool usb exec --shell-timeout 280000 /tmp/ime-mem-check
```

另开未加载交叉编译环境的终端进行主机测试，`ime` 仍指向上面的源码目录，`BUILD` 指向主机构建目录。主机有 LVGL 9.5 的 pkg-config 文件和 FreeType 支持时，执行 `cmake -S "$ime" -B "$BUILD" -DIME_FONT="$FONT"`，其中 `FONT` 是正文字体的绝对路径。执行 `cmake --build "$BUILD"` 和 `ctest --test-dir "$BUILD" --output-on-failure`，检查 RGB565 编辑页、ARGB8888 副屏、回调和输入释放。主程序和应用各自的测试构建另跑 `ctest --test-dir "$BUILD" -R 'input_evdev|input_gestures' --output-on-failure`。`test_ime_overlay` 可选第一参数为仓库外的候选帧文件路径，第二参数用 `light` 或 `dark` 选择主题，第三参数为首屏原始帧文件路径。主机存在 `/usr/share/epass-ime/words.bin` 时 CTest 才会登记 `ime_dictionary`，可用 `ctest --test-dir "$BUILD" -N` 核对。

实机分别检查触摸条两端、跨区短滑、按住后滑选超过 1.2 秒、静止长按、边缘滚动以及中途切屏。确认取消编辑保留旧值，终端中文选词前无输出，密码不在窗口明文回显，投屏中止后不会向下一会话发送旧按键。

### Android 投屏键鼠

同时更新 BMC 和 Android 管理器后，重新扫描管理地址。断开其他实体键盘，保持手机原有输入法设置。每次切换都在同一文本框中核对软键盘，并在系统的「物理键盘」页核对当前连接。蓝牙列表中的已配对记录可以保留。

1. 连接管理器、浏览文件、启动未勾选键鼠的投屏，分别确认没有 ePass 实体键盘。
2. 勾选键鼠，停在屏幕共享授权页，再取消授权。确认未出现系统键鼠配对提示。
3. 再次勾选并同意共享，首帧发出后确认键鼠配对。验证触摸条滚动和字符输入，结束投屏后检查实体键盘消失、软键盘恢复，并再次读取设备电量。
4. 保留系统配对记录，再次投屏。分别测试关闭接收器和强行停止管理器，确认键鼠连接会自动断开，重新扫描时只出现管理设备。

## 关机充电

从工作区根目录运行 `python3 packages/bmc_fw/tests/test_bmc_runtime.py`。BMC 的 `TestChargeDone` 在关机确认后模拟 BootROM 复位，检查 epoch 已变、READY 被拒绝且原定的 300 ms 到期时断电。已有完整的 `buildroot-next/output/` 时，在工作区根目录运行 `make -j8 -C packages/srgnboot test` 验证首级，使用其他输出树时按[首级测试说明](../packages/srgnboot/README.md#构建)指定镜像目录。

实机分别检查[充电显示与普通启动](boot-and-images.md#关机充电)。关机插线，核对首次亮屏、短按延时、灭屏和接电再短按。观察 D1s 供电轨确认断电，用电流表单独确认充电状态。再测拔线、重新插线、带线关机和充满中断，确认没有反复唤醒。最后长按转开机，确认面板重新点亮、Linux 和主界面正常启动、APP READY 到达。纯电池开机与长按救援分别回归。

## 设备服务与驱动的主机回归

从 Buildroot 根目录运行。需准备 BusyBox、libdrm 与 JPEG 开发文件。存储检查仅操作临时目录中的模拟设备。驱动与字体的检查参数见[板级维护说明](../buildroot-next/board/rhodesisland/epass-next/system-recovery.md#字体构建)。

```sh
t=board/rhodesisland/epass-next/tests
CC="cc $(pkg-config --cflags libdrm)" python3 "$t/test_storage_diagnostics.py"
python3 "$t/test_service_recovery.py"
python3 "$t/test_sd_hotplug.py"
python3 "$t/test_fel_request.py"
python3 -m unittest discover -s package/epass-tools/tests
python3 -m unittest discover -s package/epass-bmc-firmware/tests
```

运行 `test_sd_format.py` 时另设 `DRM_SRC`、`BUSYBOX` 和 `MKFS_FAT`。后两项须指向应用过板级磁盘代次补丁的动态链接主机工具，才能模拟换卡。运行安装器的同版本修复测试时，`APK_HOST` 须支持项目的 `add --reinstall`。旧 SDK 需要先重建相关主机工具。

## USB 服务恢复与测试

联调「管理 APP」上传时，从工作区根目录进入 `packages/usb_aio_handler/`，按[组件回归说明](../packages/usb_aio_handler/README.md#文件上传)运行管道测试。核对已有 `.part` 保持原样、两个编号不能抢占同一目标或暂存、其他目录可并行上传、取消或断开后可重新上传。分别验证同一偏移的分块重发和相邻两个内容相同的分块。

核对 `file_commit=conditional-v1` 时，在独立测试目录中上传，首块确认后由另一个进程新建、改写、替换或删除目标。每种情形都应拒绝提交，保留外部修改，随后能够重新上传。NAND 和 SD 卡分别执行。管道测试还会在两次改名之间模拟同名抢占，核对正式文件、恢复文件及回执中的文件名。网页测试在 `web_devmanager/` 运行 `npm test -- src/usb src/composables/useFileBrowser.test.ts`。

用尚不存在的文件作为目标，发出首块后暂停。分别尝试直接创建同名目录、递归创建该路径下的子目录，以及通过目录别名创建同名目录。三次应答均应包含 `upload target busy`。再用递归创建命令复用已有父目录并新建同级目录，确认上传仍能完成。另起一次带偏移上传，在首块确认后的进度回调中模拟用户中断，核对旧文件未变且能立即重传。若在 USB 收发途中中断，应先重建连接再试。

在已配置的 `buildroot-next/` 中，可给本次构建指定包含修复的干净工作副本。覆盖会跳过包内补丁，先确认所需改动都在该版本中。主机和目标包的源码路径应一致，版本都显示为 `custom`。

```sh
src=$(realpath ../packages/usb_aio_handler)
make -s -j16 USB_AIO_HANDLER_OVERRIDE_SRCDIR="$src" printvars \
    VARS='USB_AIO_HANDLER_VERSION HOST_USB_AIO_HANDLER_VERSION USB_AIO_HANDLER_OVERRIDE_SRCDIR HOST_USB_AIO_HANDLER_OVERRIDE_SRCDIR'
make -j16 USB_AIO_HANDLER_OVERRIDE_SRCDIR="$src" usb_aio_handler-rebuild host-usb_aio_handler-rebuild
```

实机测试前检查正在运行的 `/proc/<pid>/exe` 和电脑端 `usbaiohost` 的来源。已安装的 USB 组件可能覆盖系统自带版本。`epntool usb hello` 的 `file_put=offset-sha256` 只表示设备支持带偏移上传，仍需核对两端版本和实际使用的上传协议。见[两种 USB 模式](connections.md#usb-管理与无线管理)。

在设备本地运行 `usbaioctl status`。进程退出由 [S99usbaio](../buildroot-next/board/rhodesisland/epass-next/overlay/etc/init.d/S99usbaio) 监管。进程仍在运行时，查看[管理器](../packages/usb_aio_handler/src/manager.c)返回的状态。

- `state=RETRYING func=-` 表示 gadget 初始化失败或 greeter 未能启动。服务按 2、4、8、16、30 秒的间隔重试，之后每 30 秒一次。收到 `menu` 时立即尝试一次，成功后才受理选单请求。
- `state=NONE func=-` 表示已执行 `usbaioctl none`。定时重试和 `menu` 都不会重新绑定控制器。[终端串口会话](https://github.com/rhodesepass/epass-applications/blob/65f8bf72f3b23bb754f749cd1d2a7e37e6bfd188/applications/terminal/serial-session.sh)在切回外设角色后恢复原功能。如果进入会话前处于重试状态，则执行 `resume`。
- `state=PLUGIN func=<id>` 且 `plugin=1` 表示[已安装的插件](usb-plugins.md)持有控制器。切换插件时可能短暂出现 `HANDOFF`。退出后确认 `plugin=0` 和原常规功能恢复，再试卸载。锁文件会保留，不能用文件存在与否判断占用。
- `state=DISPLAY func=-` 是旧系统接收器使用副屏专用锁的兼容路径。两种副屏入口都可在设备本地检查 `/sys/kernel/config/usb_gadget/epass-display/UDC` 和 `/dev/ffs-display`。插件启动时还应核对 `functions/mass_storage.disk/lun.0/file` 指向应用目录内的驱动盘。

在工作区根目录运行以下[管理器测试](../packages/usb_aio_handler/tests/test_manager.c)，模拟绑定失败、功能回退失败、重试和主动释放，并用 SIGKILL 终止持有副屏锁的测试子进程。测试还检查插件交接、服务重启后的锁恢复，以及蓝牙适配器和其他插件各自的启动失败提示位。测试替代了 USB 硬件和界面 IPC，实际枚举仍需上板验证。

```sh
cd packages/usb_aio_handler
out=$(mktemp -d)
cc -D_GNU_SOURCE -Wall -Wextra -Werror -Isrc tests/test_manager.c src/aio_log.c src/ctl_sock.c -o "$out/test_manager" && "$out/test_manager"
```

## USB 插件联调

连接数据线，在「设置 → 连接与设备 → USB 模式」检查四个内置选项。按[安装方法](usb-plugins.md)依次安装蓝牙适配器、USB 副屏，检查只出现已安装且硬件支持的条目。也要在菜单保持打开时安装、移除，等列表刷新后核对，不手动重启服务。退出插件再反向卸载，确认每次只移除对应入口。

从菜单选择 USB 副屏，核对主机出现视频、光驱和 HID 接口。用 Linux 发送端投屏，检查接收端显示帧数和实际画面。断开投屏，短按机身键，在菜单中选择「退出 USB 副屏」，核对主界面和管理功能恢复。用[手势工具](input-testing.md)可重复测试应用层输入。

## 蓝牙适配器联调

在 Linux 主机上从 `epass_applications/` 根目录单独构建插件并运行测试，无需接板。

```sh
out=$(mktemp -d)
cmake -S applications/usb_ble -B "$out" -DBUILD_TESTING=ON
cmake --build "$out" --parallel 16
ctest --test-dir "$out" --output-on-failure
```

- [传输测试](../epass_applications/applications/usb_ble/tests/test_ble.c)用本地套接字模拟 USB 端点和 HCI 设备，检查描述符、命令、事件、ACL 分片、反压和兼容开关。
- [进程测试](../epass_applications/applications/usb_ble/tests/test_usb_plugin.c)用临时目录中的控制套接字和独占锁，检查重复启动、停止、启动失败、进程异常退出和服务断开。USB 服务自身的交接与恢复另见[管理器测试](#usb-服务恢复与测试)。
- [gadget 测试](../epass_applications/applications/usb_ble/tests/test_gadget.c)在临时目录模拟 ConfigFS 和 FunctionFS，检查设备属性、UDC 绑定、帧号读取和失败清理，确认不会拆除其他进程已有的 gadget。

实机联调时，先准备配套的 C3 固件、内核、USB 服务和主界面，再[安装蓝牙适配器应用](usb-plugins.md#安装和移除)。开发树尚未锁版时，按[开发版构建](usb-plugins.md#开发版构建)设置应用合集、USB 服务和主界面的源码覆盖。BMC 另按[工作区配置](workspace.md#联调首级和-bmc)设置 `EPASS_BMC_FIRMWARE_OVERRIDE_SRCDIR` 并保留构建目录排除规则。内核需从包含补丁的构建树重新解包并构建，已有源码只做 `linux-rebuild` 不会应用补丁。

1. 在通行证上切到「管理 APP」，确认 BMC 的 `boot_ready` 为 1。需要单独检查 SPI 时，在已配置的 Buildroot 树交叉编译[测试程序](../buildroot-next/board/rhodesisland/epass-next/tests/hci_probe.c)，用 `epntool usb put` 传到板上临时目录后运行。程序会短暂接管蓝牙，验证互斥、畸形包、短读重试、控制器信息、兼容查询、超时归还和再次打开。关闭后分别用 `epnbmc ble ble-adv-status` 和 `epnbmc pass-status` 核对管理与擦身两组广播。无连接且允许管理广播时，前者应显示 `advertising=1` 和 `pending=0`。还要用另一台扫描器确认管理广播可见并可重连，擦身正常不足以证明手机管理已恢复。
2. 在电脑上运行 `bluetoothctl list` 记录已有控制器。按[蓝牙适配器](connections.md#蓝牙适配器)切换后，用 `lsusb -t` 确认 `btusb`，再进入 `bluetoothctl`，用 `list` 确认新增的控制器并用 `select <地址>` 选中它。依次执行 `power on`、`scan le` 和 `scan off`，核对已知测试广播。只看到 USB 枚举无法证明射频工作正常。
3. 选择可连接的测试外设，检查 GATT 服务发现和读写。若需配对，另测配对、断开后重连。切换回「管理 APP」并确认 `epntool usb devinfo`、手机蓝牙管理和擦身收发恢复，再分别测试拔线、空闲挂起、服务异常退出和已有手机连接时的拒绝行为。

### 在电脑上查看 S3 短帧

在 Linux 电脑上使用带 `python3-dbus` 和 `python3-gi` 的系统 Python。从 Buildroot 仓库根目录运行下列命令。脚本默认沿 sysfs 查找开发版 USB 设备 `1d6b:0207` 下的控制器。未找到时会退出，不会自动改用电脑的蓝牙。若当前终端已持有硬件锁，可直接执行第二行的 Python 命令。其他会话持锁时，请等它释放。

```sh
flock -n /tmp/epassnext-hw.lock \
    /usr/bin/python3 board/rhodesisland/epass-next/tests/hci_s3.py
```

把 S3 设为发送短帧，等待出现 `ESP32-S3 短帧测试卡` 和 `CRC16 OK`。下一行是厂商编号 `0xe9a5` 和 71 字节数据。按 Ctrl+C 停止，或加 `--once --seconds 20` 限时收一帧。脚本只处理 BlueZ 本次上报的数据，相同的广播可能被控制器合并。要对照原有适配器，可在确认编号后加 `--adapter hci0`。该结果仅说明原有适配器收到了 S3，不能用作通行证转发的证据。

## 系统已启动，用 USB 留存状态

在已核对机型和物理端口、设备处于 APP 管理模式时，从 `buildroot-next/` 载入主机环境。以下重定向都在主机执行，测试结束后日志留在 `$out`。

```bash
. output/host/environment-setup
out=$(mktemp -d)
epntool usb devinfo >"$out/devinfo.txt"
epntool usb exec cat /proc/cmdline >"$out/cmdline.txt"
epntool usb exec cat /proc/mounts >"$out/mounts.txt"
epntool usb exec ps >"$out/processes.txt"
epntool usb exec dmesg >"$out/dmesg.txt"
```

- **判断是否跑到新程序**时，在主机运行 `sha256sum output/target/root/app_720`，与 `epntool usb exec sha256sum /run/epass-packages/live/drm_app/app_720` 比较。再用 `epntool usb exec 'readlink /proc/$(pidof app_720)/exe'` 核对当前进程。进程路径带 `(deleted)` 表示进程仍持有被替换的旧文件。处于独立前台应用时查对应进程名。
- **启动后回到菜单或反复重启**：在保存的 dmesg 中找 `epass_app:` 及 `epass_app_timing:`。结合 `ps` 区分首次设置、独立应用返回和主程序异常退出。监督循环把自己的消息写入内核日志，正常启动的主程序 stdout/stderr 则被重定向。[S01app](../buildroot-next/board/rhodesisland/epass-next/overlay/etc/init.d/S01app)
- **排查内存或存储**：用 `epntool usb exec cat /proc/meminfo`、`epntool usb exec df -k` 对照操作前后数据。遇到掉线或重启，尽早拉回采样；需要跨重启保留时写到已确认可写且空间充足的持久目录，恢复连接后取回。

## 启动太早或 USB 会重新枚举时

板端 `epnbmc fel` 通过 BMC 请求重启到 FEL。派生进程、重定向或执行重启命令失败时会撤销请求。重启命令正常返回后，如果系统仍运行了 30 秒，看护进程会撤销请求。兼容命令 `mstm-fel` 也调用 `epnbmc fel`，不再单独写 RTC。两个入口共用互斥锁，已有请求时请等待该次操作结束。主机需在原 USB 端口核对 FEL 枚举，再执行下一步。

新版主机 `epntool monitor` 先订阅两路通知，再分别处理 APP 串口和 BMC 日志。每路静默 300 毫秒后请求历史，订阅初期已收到的片段不会另行显示。若已收到至少 4096 字节，或订阅就绪后 2 秒内仍在持续输出，则保留已收数据并继续实时显示，该路不再请求更早的历史。遇到历史缺失时，先核对丢失字节数，再缩短采集间隔或降低输出速率。

选用独立通道。开发机运行 `epntool monitor --mac <设备BLE地址> --log-dir ./logs`，一个 BLE 连接同时采集 D1s UART 和 BMC 日志。上窗格可输入 APP 串口命令，下窗格显示 BMC 日志；`Ctrl-a d` 结束采集。对照故障前后最后一条 APP 消息、BMC 复位/电源事件及重新枚举时间。设备操作存在互斥，刷写若报告占用，应结束相应 monitor 会话。手机端也有「诊断采集」入口，该操作会在订阅日志后复位 APP，适合专门采集启动过程。[monitor 行为](../buildroot-next/package/epntool/README.md) · [手机诊断采集](../epass-next-mobile/README.md)
