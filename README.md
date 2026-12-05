# U-AVF Android 17 测试版

在 Android 17 手机上跑 Windows 11 的 U-AVF 测试构建。基于上游 U-AVF 1.2，针对 Android 17 做了兼容补丁。

- 上游：`dt0-imsyu/U-AVF`，commit `339ebed`（tag v1.2）
- 目标机型：vivo X200s（天玑 9400+，Android 17），用 AVF 框架跑 Windows 11
- 当前版本：**1.2-a17-test10**（versionCode 25）

## 来源说明（不是原创）

这个仓库不是原创项目。本仓库只包含针对上游源码的补丁和构建配置，App 本体全部来自别人的源码：

- **上游原作者**：[dt0-imsyu/U-AVF](https://github.com/dt0-imsyu/U-AVF) —— U-AVF 的原始作者，本仓库的补丁就是改的这份源码（commit `339ebed`，tag v1.2）。
- **参考的移植版**：[villager1314/U-AVF-iPA2575-port](https://github.com/villager1314/U-AVF-iPA2575-port) —— 该作者基于同一上游做的移植，维护 iPA2575 / Android 16（API 36）的兼容性测试，本仓库的 Android 17 适配工作参考了它的思路。

简单说：代码是上游原作者写的，移植版作者在上游基础上改了一版，我们这个仓库是在这两份工作的基础上，针对 Android 17 另外打的补丁。请勿把本仓库当成原创项目。

## 现在是什么状态

test10 已经在 GitHub Actions 上构建成功，APK 在 Actions 的 Artifacts 里。

**test10 已包含的修复：**

- 显示：安装时写入的 display broker 注册表路径修好了（之前缺 `%` 号导致进桌面黑屏/重连），新装 Windows 显示正常
- 网络：Builder 路径的 `useNetwork` 改成 true，装好的系统会带 virtio-net 网卡；**安装过程中保持离线**，避免 OOBE 卡在“无法在此 Windows 上准备设备”
- 虚拟键盘：App 内自带键盘（⋯ 菜单下的 ⌨ 按钮），支持 Tab、方向键、Enter、Esc，Ctrl/Alt/Shift/Win 可锁定组合
- 触控板模式：屏幕当触控板用，手指滑动移动光标，轻点即点击，双指滑动滚屏（⋯ 菜单的鼠标模式里切换）
- 固定签名：每次构建用同一个签名，升级可直接覆盖安装，不用卸载重装（第一次换成固定签名时仍需卸载一次）

**还没解决的问题：**

- 网络还没在装好的系统上验证过（test10 装完后进设备管理器看有没有网络适配器）
- 没声音
- 画面只有 10 多帧，软件渲染；分辨率固定 1920×1200，App 里改不了

## 怎么构建

仓库里只有补丁和 workflow，不含上游源码。构建时 workflow 会自动 checkout 上游 `339ebed`，打上 `android17-compat.patch`，再编译。

1. 打开仓库的 **Actions** → 左边选 **Build U-AVF Android 17 test APK**
2. 点 **Run workflow**，等跑完（约 3 分钟）
3. 在那次运行底部的 **Artifacts** 里下载 APK（Artifacts 只保留 7 天）

## 怎么发一个新测试版

1. 改 `android17-compat.patch`（对上游 `339ebed` 的补丁，改之前先在干净的上游源码上 `git apply --check` 验证）
2. 改 `.github/workflows/build-a17.yml` 里的版本号和 versionCode（每次 +1）
3. 推到 main，手动跑一次 workflow，确认绿了再下载 APK

## 签名（别动）

仓库的 Secrets 里配了固定签名：`SIGNING_KEYSTORE_B64` 和 `SIGNING_KEYSTORE_PASSWORD`。workflow 构建前会还原这个 keystore 再签名，所以每次构建的签名都一样。**不要删这两个 Secret**，删了签名就变了，用户又得卸载重装。

## 装到手机上

1. 先卸载旧版 U-AVF 再装新包（第一次换固定签名时必须卸载，之后可直接覆盖）
2. 授权（有 root 的话在 root shell 里跑，一条一条来）：
   ```
   su
   pm grant com.example.winavf android.permission.MANAGE_VIRTUAL_MACHINE
   pm grant com.example.winavf android.permission.USE_CUSTOM_VIRTUAL_MACHINE
   ```
   清除 App 数据或重装后授权会丢，要重新跑这两条。
3. 新建工作区、重装 Windows。**开始前确认剩余空间 24GB 以上**，装到一半空间不够会卡住。
4. 注意：只有新装 Windows，显示、网络这些配置类修复才会生效；只换 App 不重装系统，配置类修复不生效。

## 仓库里有什么

- `android17-compat.patch` — 对上游 `339ebed` 的全部修改（test10 版）
- `.github/workflows/build-a17.yml` — 唯一的 workflow，手动触发
- `.gitattributes` — 强制 patch/yml/md 用 LF 换行，避免 Windows 下 `git apply` 失败
