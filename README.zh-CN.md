<p align="center">
  <img src="Resources/Brand/AppIcon.svg" width="112" height="112" alt="">
</p>

<h1 align="center">APFSearch</h1>

<p align="center"><strong>在 Mac 上搜索本地文件</strong><br>All-Purpose File Search · macOS 14+ · <a href="LICENSE">MIT</a></p>

<p align="center">
  <a href="https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Universal.dmg"><strong>下载通用版 DMG</strong></a> ·
  <a href="https://github.com/JamesLinYJ/APFSearch/releases/tag/v1.0.1">v1.0.1</a> · <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center"><a href="#开始使用">开始使用</a> · <a href="#搜索">搜索</a> · <a href="#从源码构建">从源码构建</a> · <a href="#文档">文档</a></p>

<p align="center">想不起文件名？找出今天改过的 PDF。<br><code>ext:pdf dm:today</code> &nbsp; → &nbsp; <kbd>空格</kbd> 预览 &nbsp; · &nbsp; <kbd>⇧⌘R</kbd> 在访达中显示</p>

APFSearch 为你选定的文件夹和本机 APFS 卷建立独立索引。Mac 应用和命令行工具共用这份索引，不依赖 Spotlight。

## 开始使用

1. **安装。** 打开[通用版 DMG](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Universal.dmg)，把 APFSearch 拖进“应用程序”文件夹，再打开应用。[其他安装包](#下载) · [自行构建与签名](#从源码构建)
2. **选择索引范围。** 可以先选一个存有 PDF 的文件夹。打开 **索引 → 选择索引文件夹…**，选好后点击 **开始索引**。也可以选择本机 APFS 卷。
3. **试着搜索。** 先输入 `ext:pdf`，再加上 `dm:today`，只看今天改过的文件。选中结果后按 <kbd>空格</kbd> 即可预览。

> **找不到文件？** 先看 **索引 → 索引范围与覆盖情况…**。未覆盖的原因可能是之前扫描失败，不一定是权限不足。如果系统提示，请在 **系统设置 → 通用 → 登录项** 中允许后台活动。只有在所选范围确实需要时，才授予完整磁盘访问权限。APFSearch 会跳过仅在云端的占位文件，不会自动下载。

## 搜索

| 想找什么 | 输入 |
| :--- | :--- |
| 名称含有 invoice 的文件或文件夹 | `invoice` |
| 路径中有 Documents 的 PDF 或 DOCX 文件 | `path:Documents ext:pdf;docx` |
| 今天改过、大小超过 10 MiB 的文件 | `file: size:>10mb dm:today` |
| 名称含有“annual report”或“invoice” | `"annual report" \| invoice` |
| 名称里不含 draft 的 PDF | `ext:pdf !draft` |
| 名称以 report 开头、紧跟数字 | `regex:^report[0-9]+` |
| 正文中出现 annual report 的 PDF | `ext:pdf content:"annual report"` |

空格表示**同时满足**，`|` 表示**满足其一**，`!` 表示**排除**。在大小筛选中，`1mb` 代表 1,048,576 字节。搜索正文时，加上扩展名或路径能减少要读取的文件。文本、代码、PDF、DOCX、XLSX 和 PPTX 的内容按需提取，通常比只查文件名更费时。

### 在终端里搜索

先打开已安装的应用，选好索引范围。随应用提供的命令行工具以 JSON 返回结果，`search` 命令请求前 200 条。

```sh
cli=/Applications/APFSearch.app/Contents/MacOS/apfsearch-cli
"$cli" status
"$cli" search 'ext:pdf dm:today'
```

## 功能

| 在结果列表中操作 | 快捷键 |
| :--- | :--- |
| 快速查看 / 打开 | <kbd>空格</kbd> / <kbd>回车</kbd> |
| 在访达中显示 / 复制路径 | <kbd>⇧⌘R</kbd> / <kbd>⇧⌘C</kbd> |
| 将当前搜索存为书签 | <kbd>⌘D</kbd> |
| 增加排序列 | 按住 <kbd>⇧</kbd> 点击列标题 |

- **批量处理文件。** 重命名、复制、移动或移入废纸篓前可以检查冲突，操作后可查看记录。
- **比较文件。** 检查重复内容，查看图像或媒体属性；也能导出文件列表，离线搜索。
- **切换界面语言。** 支持英语（默认回退语言）、简体中文、繁体中文、日语、韩语、俄语、西班牙语和葡萄牙语。数字、日期格式跟随系统地区设置。

## 下载

**[v1.0.1](https://github.com/JamesLinYJ/APFSearch/releases/tag/v1.0.1)** · macOS 14 及以上 · [SHA-256 校验值](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/SHA256SUMS.txt)

| 机型 | 安装包 |
| :--- | :--- |
| **通用版** （不确定时选这个） | [DMG](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Universal.dmg) · [ZIP](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Universal.zip) |
| Apple Silicon （M 系列） | [DMG](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-AppleSilicon.dmg) · [ZIP](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-AppleSilicon.zip) |
| Intel Mac | [DMG](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Intel.dmg) · [ZIP](https://github.com/JamesLinYJ/APFSearch/releases/download/v1.0.1/APFSearch-1.0.1-Intel.zip) |

不确定芯片类型就选通用版。应用和 DMG 均通过 Developer ID 签名和 Apple 公证，ZIP 内含已附公证票据的应用。Intel 代码已通过 Rosetta 运行检查，但在 Intel Mac 和 macOS 14 上的实机验证仍然有限。

[1.0.1 更新说明](docs/releases/1.0.1.md)：选中结果时，路径栏不再同步等待文件系统返回信息。这个版本也修正了图标尺寸，减少了大量删除或重命名时的重复计算。升级无需重建索引。

## 当前限制

- **兼容性。** APFSearch 与 voidtools 无关联。Everything 1.5 的查询语法、属性函数、重复文件处理和高级批量操作尚未全部支持。
- **文件操作。** 单批最多处理 100,000 项。快速查看和拖放要求相关行已加载。若无法解析全部选中项，操作会停止，不会只处理其中一部分。仅凭内容相同，无法判断是否为 APFS 克隆，也不能推算能释放多少空间。
- **覆盖范围与性能。** 缓存日志溢出或失效后，可能要从 SQLite 恢复，启动会更慢。部分快照与排序操作的耗时仍随索引规模增加。整卷覆盖、崩溃或事件丢失后的恢复、整机延迟和安装版界面表现仍需在实际负载下验证。

<details>
<summary><strong>索引存在哪里？它是怎么工作的？</strong></summary>

索引和设置（格式版本 1）保存在 `~/Library/Application Support/APFSearch/v1`。从 0.1.6 升级会保留这些数据，其他位置的早期开发版数据也不会被改动。卸载前请注销后台服务、关闭登录启动。想保留索引和设置时，保留这个目录即可。

Swift 负责 AppKit 搜索窗口和 SwiftUI 设置界面。Rust 核心先启动 FSEvents 监听，再用 `getattrlistbulk` 遍历目录，收到变更事件后核对文件系统。硬链接的各个目录项会分别保留，扫描时不会沿目录符号链接递归。无需 root 权限、内核扩展或关闭 SIP。

SQLite 以 WAL 模式保存数据。每次查询读取同一份不可变快照，派生缓存可以重建。查询引擎使用子串候选过滤、Roaring 位图、数值列、Unicode 规范化、大小写折叠和 PCRE2。内容提取和哈希计算可单独取消。

在同一组 5,692,629 条记录的[五轮对照](docs/SHARED_PATH_LAYOUT.md#acceptance-results)中，共享路径布局让查询后的驻留内存中位数降低了 49.5%，但实际物理内存占用指标几乎没变。对照组是上一阶段的紧凑列布局，并非 0.1.3 正式版。这是一次 Apple Silicon 实测，不能推及所有机器。

</details>

## 从源码构建

在 macOS 上进入仓库根目录，准备 Rust 稳定版、Python 3，以及带有 **macOS 26 或更新版 SDK**、Swift 编译器和 `xcstringstool` 的 Xcode。应用的**最低运行版本仍是 macOS 14**。[工具链检查](docs/BUILD_TOOLCHAIN.md)

```sh
# 首次构建前安装两种 macOS 编译目标。
rustup target add aarch64-apple-darwin x86_64-apple-darwin

# 编译应用、服务和 CLI，不签名、不安装。
APFSEARCH_COMPILE_ONLY=1 ./build.sh
```

这会编译通用版应用、索引服务和命令行工具，但不安装。脚本会打印产物的完整路径，默认位于系统临时目录下的 `APFSearch-build/APFSearch.app`。

**要运行 XPC 服务**，应用、命令行工具和索引服务必须由同一受信任的 Apple 开发者团队签名。请把下方示例换成自己的签名身份。未签名或临时签名的构建无法通过身份验证。正式分发还需要[公证](docs/DISTRIBUTION.md)。

```sh
APFSEARCH_SIGN_IDENTITY='Developer ID Application: Your Name (TEAMID)' ./build.sh
```

<details>
<summary><strong>构建选项与验证命令</strong></summary>

- 只编译一种架构时，设置 `APFSEARCH_ARCHITECTURES=arm64` 或 `APFSEARCH_ARCHITECTURES=x86_64`。可通过 `DEVELOPER_DIR` 选择 Xcode。
- 用 `APFSEARCH_BUILD_DIR` 指定自己拥有的目录。构建脚本会拒绝不安全的上级目录、符号链接和其他用户可写的输出项。
- 应用构建和测试采用[统一的最低运行版本](scripts/build_configuration.py)。在 `core/` 下单独运行 Cargo 时有[独立的默认配置](core/.cargo/config.toml)。构建使用 `core/Cargo.lock` 锁定依赖，并静态链接 SQLite 和 PCRE2。
- Rust 包名为 `apfsearch-core`。应用、服务和命令行工具的 Bundle 标识见[应用身份定义](macos/ApplicationIdentity.swift)。

```sh
cargo fmt --manifest-path core/Cargo.toml --check
PCRE2_SYS_STATIC=1 MACOSX_DEPLOYMENT_TARGET=14.0 cargo test --locked --manifest-path core/Cargo.toml -- --test-threads=1
APFSEARCH_SWIFT_ONLY=1 ./tests/run.sh
python3 tests/run_search_window_tests.py --report validation/search-window.json
python3 tests/run_feature_tests.py
python3 tests/check_localization.py
```

测试使用隔离样本。界面测试需要 WindowServer，控制器测试不能替代前台动画与输入法验证。大规模合成测试和真实索引基准测试需主动启用。不要将本地路径、报告、索引、文件列表、日志或签名材料提交到仓库。

</details>

## 文档

| 主题 | 指南 |
| :--- | :--- |
| 搜索与索引 | [核心接口](core/README.md) · [增量索引](docs/INCREMENTAL_INDEX.md) · [快照共享](docs/SNAPSHOT_SHARING.md) |
| 应用功能 | [文件操作与更新](docs/WORKFLOWS.md) · [本地化](docs/LOCALIZATION.md) · [图标与标志](Resources/Brand/README.md) |
| 参与开发 | [贡献指南](AGENTS.md) · [验证流程](.github/workflows/validate.yml) · [分发](docs/DISTRIBUTION.md) |

## 许可证

原创代码和图标采用 [MIT 许可证](LICENSE)。再分发时须保留版权和许可声明，软件不提供担保。依赖项遵循[各自的许可证](THIRD_PARTY_NOTICES.txt)。
