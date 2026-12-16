# omlx-dmg-builder

用 GitHub Actions 从 [jundot/omlx](https://github.com/jundot/omlx) 源码直接编译出 macOS App 的 DMG（无需本地 Mac / Xcode）。

## 用法

1. 打开仓库的 **Actions → Build oMLX DMG → Run workflow**
2. 填写参数：
   - `ref`：`jundot/omlx` 的分支或 tag，例如 `main`（最新源码）或 `v0.8.6rc2`
   - `publish_release`：勾选后会把 DMG 发布为本仓库的 GitHub Release（不勾则只作为 workflow artifact 上传，保留 30 天）
   - `release_tag`：可选，自定义 Release tag（留空自动生成 `omlx-<版本>-<短commit>-run<编号>`）
3. 等待约 30–60 分钟，在 run 页面底部下载 artifact 或到 Releases 下载。

## 产出

与官方 release 同名同结构的两个 DMG：

| 文件 | 说明 |
|------|------|
| `oMLX-<版本>-macos15-sequoia.dmg` | 内嵌 `mlx`/`mlx-metal` 的 `macosx_15_0` wheel，最低 macOS 15 |
| `oMLX-<版本>-macos26-27.dmg` | 内嵌 `macosx_26_0` wheel（含 M5 Neural Accelerator / NAX kernels），最低 macOS 26 |

构建流程与仓库自带脚本一致：`packaging/build.py --venvstacks-only` 生成内嵌 Python 3.11 层 → `apps/omlx-mac/Scripts/build.sh release --with-custom-kernel` 编译 Swift App + 5 个原生 Metal custom kernels（含 NAX metallib）+ ad-hoc 签名 → `hdiutil` 打包（附带 `/Applications` 快捷方式）。

## 与官方 release 的区别

- 官方 DMG 由维护者在仓库外的流水线用 Developer ID（team `PSK5Q5T46L`）签名并经过 Apple 公证；本仓库没有该证书，只能像源码构建一样做 **ad-hoc 签名**。
- 因此首次打开需要右键 → 打开，或执行 `xattr -dr com.apple.quarantine /Applications/oMLX.app`。
- 应用内自动更新会校验官方 Developer ID 签名，本仓库构建的 App 无法通过该校验（只会更新失败，不会损坏现有安装）。
- 功能、内嵌依赖、原生 kernels 与官方构建相同。
