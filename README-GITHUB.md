# U-AVF Android 17 测试包 — GitHub Actions 构建

这是一份**可以直接推到 GitHub 上、让 GitHub 的 Windows 电脑帮你编包**的仓库内容。
编出来的不是正式版，是一个测试包，用来验证之前那个 Android 17 补丁在你手机上到底能不能跑。

## 这份东西是什么

- 原仓库：`dt0-imsyu/U-AVF`，commit `339ebed`（tag v1.2）
- 补丁：`android17-compat.patch`，把 U-AVF 里所有用反射调 AVF `Builder()` 的地方改成兼容写法（先试 public 无参，不行试 declared 无参，再试 `Context` 构造，最后枚举全部构造方法）。补丁本身已经通过 Java 编译检查，但**没有编出过 APK，也没在真机上验证过**。
- 构建：GitHub Actions 的 `windows-latest` runner，自动装 JDK 17、Android SDK（platform 36 + build-tools 36.0.0）、Python 3.12，下载 892MB 的原版 1.2 BaseApk，跑 `android-app/build-release.ps1`，产出 `U-AVF-1.2-a17-test1-release.apk`。
- 签名：runner 是全新机器，`~/.android/uavf-release/` 不存在，构建脚本会自动生成一个新的测试签名（不是上游的发布签名）。所以**这个测试包的签名和你手机上原来装的 1.2 / test14 不一样，必须先卸载旧的再装测试包**。你还没建成功过工作区，没有数据可丢。

## ⚠️ 先做一步：把补丁文件放进来

这个文件夹里**没有包含 `android17-compat.patch` 本身**，workflow 需要它在仓库根目录才能 `git apply`。

推送之前，先把补丁复制过来：

- 源文件：`~/workspace/uavf-android17-patch/android17-compat.patch`
- 放到：这个文件夹的根目录，即和 `README-GITHUB.md` 同一级，文件名为 `android17-compat.patch`

确认根目录下有这三个东西再推：

```
android17-compat.patch
.github/workflows/build-a17.yml
README-GITHUB.md
.gitattributes
```

## 用户要做的三步

### 第 1 步：在 GitHub 上建一个空仓库并推上去

建议建**私有（Private）**仓库，名字随便起，比如 `uavf-a17-test`。

在电脑上（装好 git 的地方）：

```bash
cd uavf-android17-github
git init
git add .
git commit -m "U-AVF Android 17 test build"
git branch -M main
git remote add origin https://github.com/<你的用户名>/uavf-a17-test.git
git push -u origin main
```

把 `<你的用户名>` 换成你自己的 GitHub 用户名。

### 第 2 步：点一下 Run workflow，等它编完

1. 打开这个仓库的网页，点顶部 **Actions**。
2. 左边找到 **Build U-AVF Android 17 test APK**，点进去。
3. 点右边的 **Run workflow** → 再点绿色的 **Run workflow**。
4. 等它跑完。下载 BaseApk（892MB）+ 装 SDK + 编译，快的十几分钟，慢的可能半小时以上。页面会实时显示每一步是绿勾还是红叉。

编完后，在那次运行的页面底部 **Artifacts** 里下载 `U-AVF-1.2-a17-test1`，解压得到 `U-AVF-1.2-a17-test1-release.apk`。Artifacts 只保留 7 天，过期就得重新跑。

### 第 3 步：装到手机上测试，把结果发回来

1. 先卸载手机上原来的 U-AVF（1.2 或 test14），再安装测试包。
2. 授权（有临时 root 的话直接在 root shell 里跑）：
   ```
   su
   pm grant com.example.winavf android.permission.MANAGE_VIRTUAL_MACHINE
   pm grant com.example.winavf android.permission.USE_CUSTOM_VIRTUAL_MACHINE
   ```
3. 打开 U-AVF，跑兼容性检测，导出诊断文件发回来。
   - **如果 VM creation 通过了**：说明补丁的 fallback 生效了，再试着建一个 Ubuntu 工作区看看。
   - **如果还是失败**：新报错里会带上你手机上真实的构造方法列表，把诊断文件发回来，就能写下一版针对性补丁。
   - **不管过不过**：如果能在诊断里找到 `auditBuilderSurface()` 那个探测，把它导出的 `avf-builder-surface-api37.txt` 也发回来，那是 Android 17 真实接口的证据。如果在界面上找不到这个探测入口，只发普通诊断文件就行，不用硬找。

## 如果 Actions 失败了

先看是哪一步红了，把那一步的日志发回来。常见情况：

| 失败的步骤 | 可能是为什么 | 怎么看 |
|---|---|---|
| Apply Android 17 patch | 补丁没打上，通常是换行符问题（Windows 把文件转成 CRLF 了），或者 checkout 的 commit 不对 | 看日志里 `git apply` 的报错，是哪个文件哪一行对不上 |
| Download BaseApk / SHA256 mismatch | 892MB 下载超时、中断，或者 GitHub releases 链接变了 | 看下载用了多久、有没有 `curl` 报错、SHA256 对不上时日志里会打印实际值 |
| Install Android platform 36 | `sdkmanager` 没装上 platform 36 或 build-tools 36.0.0，网络或许可证问题 | 看 `sdkmanager` 的报错 |
| Build release APK | `build-release.ps1` 里某一步挂了：可能是 `assemble-release-base.py` / `generate-platform-integrity.py` 的 Python 依赖问题，也可能是签名那步（DPAPI / icacls）在 runner 上不工作 | 看日志里最后抛出的那句英文报错，是哪一步的名字（Release base / integrity generation / dex / signing 等） |
| Upload test APK | 前面其实没产出 APK，`out/` 里没有那个文件 | 先看上一步 List build output 里 `out/` 到底有什么 |

## 不确定的地方（没有把握的，不瞎保证）

这次准备只核对了 `build-release.ps1` 和 `compile-java.ps1` 本身的要求，下面这些**没有在本地验证过**：

1. **`tools/release/` 两个 Python 脚本没核对过。** 本地那份 U-AVF 副本里没有 `tools/` 目录，所以 `assemble-release-base.py` 和 `generate-platform-integrity.py` 的具体依赖（要不要额外 pip 包、支不支持 Python 3.12）是未知的。workflow 里只装了 Python 3.12，没装任何 pip 包。如果构建卡在这两步，大概率是这里的问题，把日志发回来再看。
2. **签名自动生成没在 runner 上试过。** 构建脚本在全新机器上会自动生成 keystore（`icacls` 改权限 + DPAPI 存密码 + `keytool -genkeypair`）。逻辑上应该能在 `windows-latest` 上跑，但没实测过。
3. **PowerShell 执行策略。** workflow 用 GitHub 默认的 `powershell` shell 去调 `build-release.ps1`，正常应该能跑；如果报执行策略错误，需要改成 `powershell -ExecutionPolicy Bypass -File ...`。
4. **BaseApk 下载。** 892MB，GitHub runner 的网通常很快，但如果中途断了，`curl --retry 3` 会重试 3 次；3 次都失败就得重新跑整个 workflow。
5. **VersionCode 16。** 任务要求用 16。1.0 是 14、1.0.1 是 15，1.2 的 code 没在本地确认过。如果 1.2 本来就是 16，版本号相同但签名不同，手机上仍然必须先卸载旧包再装，不存在“直接覆盖升级”的情况。
6. **磁盘和时间。** Windows runner 磁盘一般够用（SDK + JDK + 892MB BaseApk + 源码 + 中间产物 + 产出 APK，大概几 GB），但如果 GitHub 缩减了 runner 磁盘，可能报空间不足。构建总时长预计 15–40 分钟。
7. **就算编出来了，手机上也可能还是失败。** 补丁只是让 `Builder()` 的反射调用更能容错，如果 Android 17 连 `getDeclaredConstructor()` / `setAccessible` 都拦了，或者某个 Builder 在你手机上根本不存在，那还是会在 VM creation 那步失败——但失败信息里会带上真实的构造方法列表，那本身就是下一步需要的诊断。

## 文件说明

- `.github/workflows/build-a17.yml` — 唯一的 workflow 文件，手动触发（`workflow_dispatch`），不监听 push。
- `android17-compat.patch` — 你自己从补丁包里复制过来的那个文件（见上文“先做一步”），workflow 用 `git apply` 打它。
- `.gitattributes` — 强制 `*.patch` / `*.yml` / `*.md` 用 LF 换行，减少 Windows 下 `git apply` 失败的概率。
- `README-GITHUB.md` — 本文件。
