# Windows + WSL2 构建记录

本文记录 2026-12-27 在 Windows 侧使用 WSL2 完成的 iDroid APK 构建。构建使用独立分支 `build/ios-components`，没有把构建相关更改直接提交到 `main`。

## 最终结果

- APK：`C:\Users\atololv\Projects\iDroid\build\apk\idroid.apk`
- WSL 路径：`/home/owo233/projects/idroid-build/build/apk/idroid.apk`
- 文件大小：40,734,222 bytes
- SHA-256：`bc4e7f44d8d14a950b9db471ab6fc16e56e939761d68a58d8c67d348031824d5`
- 包名：`dev.idroid.panel`
- `versionCode`：`1891`
- `versionName`：`0.0-unknown`
- 签名校验：APK Signature Scheme v2 和 v3 均通过

APK 内包含以下关键 arm64 库：

| 文件 | 大小 |
| --- | ---: |
| `libikernel.so` | 22,934,728 |
| `libgpuhost.so` | 731,056 |
| `libreims_vgpu.so` | 24,138,608 |
| `libreims_vgpu_compile.so` | 1,885,264 |
| `libidroid_vulkan.so` | 334,656 |
| `libvulkan_freedreno.so` | 8,531,672 |
| `libvulkan_panfrost.so` | 18,917,040 |
| `libfwprep.so` | 8,617,040 |

## 构建环境

- Windows 工作区：`C:\Users\atololv\Projects\iDroid`
- WSL 工作区：`/home/owo233/projects/idroid-build`
- WSL 发行版：Ubuntu 24.04
- Android SDK：`$HOME/Android/Sdk`
- Android Platform：API 37
- Android Build Tools：37.0.0
- Android NDK：29.0.14206865
- Java：21
- Rust：仓库指定的 `nightly-2026-11-03`
- Go：用于构建 `fwprep`

## 为什么使用 WSL 内部目录

直接在 `/mnt/c/Users/...` 构建时，Linux Git 读取 Windows 工作区的 CRLF 文件，导致 `gpu/sources.lock` 中的提交哈希带入回车字符。`gpu-sources.sh` 因此报了无效 refspec。

使用 WSL 内部的 ext4 工作区可以避免这个问题。推荐从 Fork 克隆指定分支：

```sh
git clone https://github.com/callng/iDroid.git ~/projects/idroid-build
cd ~/projects/idroid-build
git checkout build/ios-components
git config core.autocrlf false
```

## 环境变量

```sh
export ANDROID_HOME="$HOME/Android/Sdk"
export ANDROID_NDK="$ANDROID_HOME/ndk/29.0.14206865"
export PATH="$HOME/.local/bin:$HOME/toolchains/go/bin:$HOME/.cargo/bin:$ANDROID_HOME/cmake/4.1.2/bin:$PATH"
```

下面的变量只在本次无 root 依赖安装方案中需要：

```sh
export BISON_PKGDATADIR="$HOME/local/usr/share/bison"
export LD_LIBRARY_PATH="$HOME/local/usr/lib/x86_64-linux-gnu:$HOME/local/usr/lib/llvm-20/lib:$HOME/local/usr/lib:$LD_LIBRARY_PATH"
```

构建 PanVK 的 Android 阶段时，需要清除 `PKG_CONFIG_PATH` 和 `PKG_CONFIG_SYSROOT_DIR`。否则交叉链接会把主机 x86_64 的 SPIR-V 静态库带入 arm64 链接命令。

```sh
unset PKG_CONFIG_PATH PKG_CONFIG_SYSROOT_DIR PKG_CONFIG_LIBDIR
```

## 构建顺序

### 1. 构建 ikernel

```sh
scripts/build.sh
```

产物是 `build/android/ikernel`。本次 57 个 C++/汇编目标全部编译成功。

### 2. 解包 iOS 预编译组件

`ios.tar` 来自 Fork 中 `build/ios-components` 分支的 GitHub Actions 构建。Windows 工作区中的归档是：

```text
C:\Users\atololv\Projects\iDroid\build\ios\ios.tar
```

SHA-256 是 `D3300E4724F4E0FD7A41875AFC403BBE85E91D7E67B2538217A71FB4788D0CE9`。

在 WSL 工作区解包：

```sh
tar -xf build/ios/ios.tar -C build
```

归档包含相机、音频、AirPlay、DNS、蜂窝网络、定位、安装器、游戏手柄、Metal bundle 和 stopwatch 等 iOS 侧组件。

### 3. 构建 fwprep

```sh
scripts/build-fwprep.sh android
```

产物是 `build/android/fwprep`。`build-apk.sh` 会再次调用 Android 版 `fwprep`，并把它打包成 `libfwprep.so`。

### 4. 获取 GPU 源码

```sh
scripts/gpu-sources.sh
```

本次固定到仓库记录的 reims-vgpu、metal2vulkan、libadrenotools、Mesa 和 PanVK 提交，并应用 `gpu/patches` 中的补丁。

### 5. 构建 GPU 主机库和 gpu-host

```sh
scripts/build-gpu.sh lib
scripts/build-gpu.sh host
```

主要产物位于 `build/gpu/dist` 和 `build/gpu/host`。

### 6. 构建 Vulkan 驱动包

```sh
scripts/build-gpu.sh driver
```

成功后，`build/gpu/driver` 应包含：

```text
libidroid_vulkan.so
libvulkan_freedreno.so
libvulkan_panfrost.so
libadrenotools` 相关 hook 库
LICENSES.txt
```

### 7. 构建 APK

```sh
scripts/build-apk.sh
```

APK 输出为 `build/apk/idroid.apk`。脚本会编译 Java、生成 dex、编译 JNI、打包 GPU 和 iOS 组件、对齐并签名。

## APK 校验

```sh
"$ANDROID_HOME/build-tools/37.0.0/apksigner" verify --verbose build/apk/idroid.apk
unzip -t build/apk/idroid.apk
sha256sum build/apk/idroid.apk
```

本次校验结果是 `Verifies`，v2 和 v3 签名均为 `true`，`unzip -t` 通过。

## 调试版和发布版

仓库当前的 `scripts/build-apk.sh` 没有 `--debug` 或 `--release` 参数。它固定使用 `build/apk` 作为输出目录，并以 `aapt2 link --debug-mode` 生成可调试 APK。

默认本地构建会在 `build/debug.keystore` 生成调试密钥，参数是：

```text
alias: debug
storepass: android
keypass: android
```

因此上面构建出的 APK 是本地调试签名版本。要同时保留两种 APK，需要在两次构建后立即复制结果：

```sh
# 调试版
rm -f build/debug.keystore
scripts/build-apk.sh
cp build/apk/idroid.apk build/apk/idroid-debug.apk

# 发布版使用项目私钥。不要把私钥提交到仓库。
# 将项目提供的 keystore 放到 build/debug.keystore 后再构建
scripts/build-apk.sh
cp build/apk/idroid.apk build/apk/idroid-release.apk
```

GitHub Actions 的发布流程也调用同一个 `scripts/build-apk.sh`。区别在于工作流先把 `ANDROID_KEYSTORE` secret 解码到 `build/debug.keystore`。本地没有项目私钥时只能生成调试签名版本。调试密钥和发布密钥不同，Android 不允许用它们互相覆盖安装。

版本可以通过环境变量覆盖：

```sh
VERSION_NAME=local-debug VERSION_CODE=1900 scripts/build-apk.sh
```

## 遇到的问题和处理

### Windows 工作区的 CRLF 导致 GPU refspec 失败

第一次执行 `scripts/gpu-sources.sh` 时，提交哈希末尾带有回车字符，报错 `fatal: invalid refspec`。把同一分支重新克隆到 WSL ext4 目录后恢复正常，没有修改源码来绕过这个问题。

### fwprep 缺少 zlib.h

无 root 权限时，`scripts/build-fwprep.sh` 首次失败于 `fatal error: zlib.h: No such file or directory`。使用 apt 下载 deb，再解包到用户目录：

```sh
mkdir -p /tmp/idroid-debs "$HOME/local"
cd /tmp/idroid-debs
apt-get download zlib1g-dev
dpkg-deb -x zlib1g-dev_*.deb "$HOME/local"
CGO_CFLAGS="-I$HOME/local/usr/include" \
CGO_LDFLAGS="-L$HOME/local/usr/lib/x86_64-linux-gnu" \
scripts/build-fwprep.sh host
```

### 无 sudo 安装 GPU 依赖

当前会话没有可用的 sudo 密码，所以没有把 WSL 系统包改成全局安装。GPU 主机工具所需的 Bison、Flex、glslang、LLVM 20、libclc、SPIR-V translator 和 SPIR-V tools 都通过 `apt-get download` 下载，再用 `dpkg-deb -x` 解到 `$HOME/local`。

Bison 的可执行文件默认把数据目录写成 `/usr/share/bison`，因此还需要：

```sh
export BISON_PKGDATADIR="$HOME/local/usr/share/bison"
```

构建过程中出现过 `lxml not found, skipping validation`。这是 Mesa 的可选校验提示，没有阻止构建。

### PanVK 误链接主机 x86_64 SPIR-V 静态库

第一次 PanVK 链接失败，错误是 `libSPIRV-Tools-*.a is incompatible with aarch64linux`。原因是为了让主机阶段找到 `LLVMSPIRVLib.pc`，临时设置的 `PKG_CONFIG_PATH` 也被 Android 交叉阶段继承了。

修复步骤是清除这些环境变量、删除旧的 Android Meson 目录，再重新构建：

```sh
unset PKG_CONFIG_PATH PKG_CONFIG_SYSROOT_DIR PKG_CONFIG_LIBDIR
rm -rf work/src/panvk/build-android
scripts/build-gpu.sh driver
```

之后 Mesa Turnip 和 PanVK 都成功生成。

### 第一次 APK 没有 GPU 驱动

在驱动完成前运行 `scripts/build-apk.sh` 会得到 33,233,722 bytes 的部分 APK，并打印 `build-apk.sh: no build/gpu/driver`。这个文件不包含 Vulkan 驱动，不能作为最终成品。完成 `scripts/build-gpu.sh driver` 后重新运行 APK 构建，最终文件是上面列出的 40,734,222 bytes 版本。

### Java 编译警告

APK 编译输出了 Kotlin 注解缺失和 deprecated API 警告，Java 编译仍以退出码 0 完成。这些警告没有改变 APK 产物。

## 复现时的最短命令串

在依赖已经准备好、`ios.tar` 已经解包的 WSL 工作区中，可以使用：

```sh
cd ~/projects/idroid-build
export ANDROID_HOME="$HOME/Android/Sdk"
export ANDROID_NDK="$ANDROID_HOME/ndk/29.0.14206865"
export PATH="$HOME/.local/bin:$HOME/toolchains/go/bin:$HOME/.cargo/bin:$ANDROID_HOME/cmake/4.1.2/bin:$PATH"
export BISON_PKGDATADIR="$HOME/local/usr/share/bison"
export LD_LIBRARY_PATH="$HOME/local/usr/lib/x86_64-linux-gnu:$HOME/local/usr/lib/llvm-20/lib:$HOME/local/usr/lib:$LD_LIBRARY_PATH"
unset PKG_CONFIG_PATH PKG_CONFIG_SYSROOT_DIR PKG_CONFIG_LIBDIR

scripts/build.sh
scripts/build-fwprep.sh android
scripts/gpu-sources.sh
scripts/build-gpu.sh lib
scripts/build-gpu.sh host
scripts/build-gpu.sh driver
scripts/build-apk.sh
```

