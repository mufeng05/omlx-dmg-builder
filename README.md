# omlx-dmg-builder

用 GitHub Actions 从 [jundot/omlx](https://github.com/jundot/omlx) 源码直接编译出 macOS App 的 DMG（无需本地 Mac / Xcode）。

## 用法

1. 打开仓库的 **Actions → Build oMLX DMG → Run workflow**
2. 填写参数：
   - `source_repo`：oMLX 源码仓库 `owner/name`，默认 `jundot/omlx`；也可以填自己的 fork，例如 `mufeng05/omlx`
   - `ref`：`source_repo` 的分支或 tag，例如 `main`（最新源码）、`v0.8.6rc2` 或 fork 上的自定义分支
   - `dmg_variant`：要构建的 DMG 变体：`both`（默认，两个都构建）、`macos15-sequoia` 或 `macos26-27`（只构建其中一个，节省约一半时间）
   - `publish_release`：勾选后会把 DMG 发布为本仓库的 GitHub Release（不勾则只作为 workflow artifact 上传，保留 30 天）
   - `release_tag`：可选，自定义 Release tag（留空自动生成 `omlx-<版本>-<短commit>-run<编号>`）
   - `pbs_installer_version`：可选，固定 `pbs-installer` 版本（决定内嵌 CPython 3.11 运行时来自哪个 python-build-standalone 构建）
   - `dep_cutoff`：可选，传给 uv 的 `UV_EXCLUDE_NEWER`，把 PyPI 依赖解析冻结在该时间点之前
3. 等待约 30–60 分钟，在 run 页面底部下载 artifact 或到 Releases 下载。

### 复刻官方某个 release

官方流水线在发布当天用当时的 Xcode（v0.8.6rc2 是 Xcode 27.2 / SDK 27.2）、当时的 PyPI 最新版依赖和当时的 `pbs-installer` 构建，本仓库的 `xcode-27` runner 已默认使用 Xcode 27.2。要尽量复刻某个版本，再加上对应的冻结参数，例如 v0.8.6rc2：

| 参数 | 值 |
|------|-----|
| `ref` | `v0.8.6rc2` |
| `pbs_installer_version` | `2026.12.1` |
| `dep_cutoff` | `2026-12-13T11:00:00Z` |

（2026-12-13 发布之后的 PyPI 更新，如 fastapi 0.168.1、filelock 4.6.1、uvicorn 0.57.0 等，靠 `dep_cutoff` 排除；官方 v0.8.6rc2 的 CPython 运行时是 PBS 20261201 构建（tcl 9.0.4、itcl 4.3.8、pip 26.3），对应 `pbs-installer` 2026.12.1：再新的版本是 PBS 20261208+，tcl 升到 9.0.5、PyPI 上 12-10 起 pip 升级到 26.3.1。）

## 支持范围

- 适用于 `jundot/omlx` 从 **v0.5.0 到 v0.8.6rc2 及更新的 tag / `main`**（同一套 Swift app + venvstacks + custom kernels 构建管线）。
- 版本号从 `omlx/_version.py` 读取，依赖从 `pyproject.toml` 动态解析，custom kernels 列表由上游 `setup.py` / `native_kernel_status()` 自动决定，不写死。
- v0.4.x 及更早版本没有 `--with-custom-kernel` 参数、`pyproject.toml` 里也没有 `mlx==` 固定版本；v0.3.x 及更早还是 PyObjC 管线（没有 `apps/omlx-mac`），不在本工作流支持范围内。

## 产出

与官方 release 同名同结构的两个 DMG：

| 文件 | 说明 |
|------|------|
| `oMLX-<版本>-macos15-sequoia.dmg` | 内嵌 `mlx`/`mlx-metal` 的 `macosx_15_0` wheel，最低 macOS 15 |
| `oMLX-<版本>-macos26-27.dmg` | 内嵌 `macosx_26_0` wheel（含 M5 Neural Accelerator / NAX kernels），最低 macOS 26 |

构建流程与仓库自带脚本一致：`packaging/build.py --venvstacks-only` 生成内嵌 Python 3.11 层 → `apps/omlx-mac/Scripts/build.sh release --with-custom-kernel` 编译 Swift App + 5 个原生 Metal custom kernels（含 NAX metallib）+ ad-hoc 签名 → 生成 `omlx/_build_info.py`、预编译 `omlx` 的 `.pyc` → `hdiutil` 两步打包（先创建未压缩 APFS 镜像 `UDRO`，再 `convert -format ULMO` 成 APFS + LZMA/XZ 压缩的只读 DMG，内含 `oMLX.app` 和 `/Applications` 快捷方式）。

构建在 GitHub 的 `xcode-27`（macOS 27 arm64，Xcode 27.2）runner 上运行，写死 `/Applications/Xcode.app` 的 `actool` 路径会在 workflow 里改成跟随 `DEVELOPER_DIR`。

## 与官方 release 的区别

- 官方 DMG 由维护者在仓库外的流水线用 Developer ID（team `PSK5Q5T46L`）签名并经过 Apple 公证；本仓库没有该证书，只能像源码构建一样做 **ad-hoc 签名**。
- 因此首次打开需要右键 → 打开，或执行 `xattr -dr com.apple.quarantine /Applications/oMLX.app`。
- 应用内自动更新会校验官方 Developer ID 签名，本仓库构建的 App 无法通过该校验（只会更新失败，不会损坏现有安装）。
- 功能、内嵌依赖、原生 kernels 与官方构建相同。
