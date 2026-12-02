> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# ImgDedup

A local image deduplication tool for Windows. It finds byte-identical copies, near-identical images that have been resized or recompressed, and semantically similar shots of the same scene — then lays them out as thumbnails, group by group, for you to judge each case yourself.

The tool never deletes anything for you. Deletion only ever goes through the system Recycle Bin or a folder you specify, and every run writes an undo record.

![Main window](docs/screenshot-main.png)

## Documentation map

| What you want to do | Where to look |
|---|---|
| Install it and start using it | This file |
| Build and publish it yourself | The “打包与发布” (build and release) section of this file |
| Change the code in this repo | [docs/开发文档.md](docs/开发文档.md) |
| Understand the constraints and design trade-offs | [PLAN.md](PLAN.md) |
| Change the theme colors | [docs/流萤主题美化设计方案.md](docs/流萤主题美化设计方案.md) |
| Ship binaries and check licensing | [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) |

## What problem it solves

Over time a photo library accumulates the same image several times over: once saved from WeChat, once as a screenshot, once more imported from a camera. Some are originals, some were compressed before being posted to social media, some had a watermark cropped out. Filenames won't find them, and neither will modification times.

Existing tools mostly fall into two camps, and neither feels safe to use. One camp only compares hashes: it catches byte-identical copies, but misses every compressed version of the same picture. The other claims to be a smart cleaner and pre-selects a pile of files for deletion — sometimes cleaning up automatically by default. One wrong deletion in a photo library is irreversible damage, so nobody dares press that button.

ImgDedup takes a third path: scan as thoroughly as possible, and leave the deleting to you. It lays out the differences, offers a suggested keeper, and you confirm group by group. When it does delete, it only goes to the Recycle Bin or a folder you chose, and it leaves an undo record behind.

## Three scan modes

Pick a mode in the toolbar. The mode determines how much compute you spend and what can be found.

| Mode | What it compares | What it finds | What it misses | Cost |
|---|---|---|---|---|
| Quick | File size plus a 64 KB fingerprint from the head and 64 KB from the tail (128 KB total) | Byte-identical copies | Recompressed, resized, or watermarked images | Seconds; the CPU only reads a few thousand bytes |
| Accurate (default) | Quick, plus full hashing, plus perceptual features (pHash / dHash / color histogram) | Everything above, plus images that stay similar after resizing, slight color adjustment, or re-encoding | Images with a similar composition but different content | One decode per image at 256 px |
| Deep | Accurate, plus CLIP semantic-vector cosine clustering | Everything above, plus different shots of the same scene or subject | Abstract similarity the semantic model can't grasp | One extra neural-network encode per image |

A line of text always sits next to the mode selector spelling out what that mode catches and what it misses, and it changes as you switch. It says exactly that: “what it catches, what it misses” (能抓到什么、会漏掉什么).

Deep mode needs the CLIP model (see “Two external components” below). If the model isn't in place, switching to this mode brings up a dialog asking whether to download it now; if you choose “not now,” the selector snaps back to whichever mode you had selected previously, so you never start a scan on a mode that can't run.

## Four result categories

| Category | Meaning |
|---|---|
| Exact duplicate | Byte-for-byte identical |
| Near duplicate | Perceptual features are close; usually the same image resized, color-adjusted, or re-encoded |
| Semantically similar | CLIP cosine similarity above the threshold |
| Cluster (over-merged) | The connected component is larger than the cap, so it's quarantined and excluded from batch deletion |

A file appears in exactly one category. The category is decided by the weakest relationship in the group: if even one pair inside a group is only “similar-looking,” the whole group counts as near duplicate, and it doesn't get promoted to exact duplicate just because another pair in it is byte-identical.

Byte-identical images necessarily also satisfy perceptual closeness. If the two were counted separately, you'd have to judge the same files twice and the reclaimable space would be counted twice, so here they're merged into one group. After merging, a single row may contain several byte-duplicate groups, and a badge reads “含 N 组字节重复” (contains N byte-duplicate groups).

Seeing that badge means the row has pulled in images that merely look alike. Each row keeps only 1 image selected by default, so look through them one by one before deleting.

## Installation

### Portable version

1. Download `ImgDedup-portable-win64.zip` from Releases and unzip it into any folder;
2. Then download `cv2-win64.zip`, unzip it, and move the `cv2` folder inside into `extra\` next to `ImgDedup.exe` (see the next section);
3. Double-click `ImgDedup.exe`.

If you want to check a download for corruption, verify its checksum against `SHA256SUMS.txt` in the Release.

### Installer version

Download `ImgDedup-*-setup.exe` and double-click it. It installs to `%LOCALAPPDATA%\Programs\ImgDedup`, adds Start menu and desktop shortcuts, and uninstalls normally from Settings → Apps. The installer doesn't trigger UAC; this tool needs no system-level permissions.

### Running from source

```bash
pip install -r requirements.txt
python -m dev.fetch_model     # optional, only needed for the "Deep" mode
python -m imgdedup_ui
```

On a dev machine you can also just `pip install opencv-python` and skip putting anything in `extra/`. Note that the packaged build doesn't include it — it's an external component.

## Two external components

To keep the installer from ending up over 300 MB, these two large pieces aren't bundled with the app; both go into an `extra\` folder next to `ImgDedup.exe`. PDFs and AI files don't need external components — they're decoded by the bundled pypdfium2 and work out of the box.

### 1. cv2 (86 MB), required for scanning

Unzip `cv2-win64.zip` and move the whole `cv2` folder inside, so that this file can be seen:

```
extra\cv2\cv2.pyd
```

### 2. CLIP model (85 MB), needed only for “Deep” mode

Unzip `models-*.zip` and move the `models` folder inside:

```
extra\models\Xenova__clip-vit-base-patch32\vision_model.onnx
```

### Rather not place them by hand?

The app shows a prompt whose dialog has two buttons, “自动下载” (download automatically) and “打开该文件夹” (open that folder). A missing cv2 is reported at startup; a missing model is only reported when you switch to “Deep” mode.

## How to use it

1. Choose a scan source: pick a folder at the far left of the toolbar; subfolders are scanned too.
2. Choose a mode: Quick / Accurate / Deep.
3. Adjust the threshold: only “Deep” mode uses it, default 0.97. This value has to be tuned per photo library — don't dial it down.
4. Start: a multi-stage progress bar runs along the bottom, one segment per stage; you can pause during a scan.
5. Review: the grid in the middle shows groups; click a thumbnail to toggle between “to delete” and “undecided,” and use the button in the right panel to set an image as the keeper. The top half of the right panel is a large preview (scroll to zoom, up to 16×); the bottom half shows the full details for that image.
6. Filter: the
用安装包装的走「设置 → 应用」正常卸载。卸载会连 `extra\` 一起删掉，避免留下一个 171 MB 的孤儿目录。你自己放了 cv2 或模型的话，卸载前先拷出来。

免安装版直接删目录就行。

## 常见问题

**启动就提示缺 cv2。** 扫描必需，装上才能用。对话框上有「自动下载」，也可以手动解压 `cv2-win64.zip`，放成 `extra\cv2\cv2.pyd`。

**切到「深度」档提示缺模型。** 只有这一档需要它，快速与精确两档不需要。同样可以自动下载；不想下就把档位换回去。

**删掉的文件去哪了？** 默认在系统回收站；选过「移动到指定目录」的话就在那个目录里，原目录结构保留。

**撤销能还原到什么程度？** 底栏「撤销上次删除」按撤销记录还原，还原前校验哈希；目标位置已有同名文件时报冲突，不覆盖。

**十万张图会不会卡？** 网格用 Qt 原生虚拟化，只渲染可见行，控件数与图库规模无关。启动路径上也不导入核心引擎，所以窗口是秒开的。

**「快速」档找不到我明明重复的图。** 它只比文件大小和头尾各 64 KB 的指纹，重压缩过的图字节不同，它看不见。要抓这类图请用「精确」档。

## 项目结构

```
imgdedup_core/    核心引擎（不依赖 Qt）
imgdedup_ui/      PySide6 界面
dev/              开发脚本：打包、取外置组件、探针、截图、门禁
tests/            单元测试（23 个模块，只用标准库 unittest）
resources/        图标；models/ 是外置模型的开发来源，不进 git
docs/             开发文档与主题设计文档
```

核心引擎按扫描顺序分工，每个模块只做一段：

| 模块 | 负责 |
|---|---|
| `scan.py` | 目录遍历、噪声过滤、文件身份、硬链接识别、按大小分桶 |
| `decode.py` | 元数据探测与缩略图；按格式派发到 pyvips / Pillow / pypdfium2 |
| `feature.py` | 短指纹 / 全量哈希、pHash / dHash / HSV 直方图 |
| `group.py` | 并查集与分层合并、推荐保留项 |
| `embed.py` | CLIP 语义向量与余弦聚类 |
| `cache.py` | 指纹复用库与缩略图缓存 |
| `catalog.py` | SQLite 目录库（界面只用 settings 表） |
| `action.py` | 删除路径 A：永不真删，走回收站 / 指定目录 + 撤销记录 |
| `scratch.py` | 删除路径 B：真删，但被白名单限定在 `.scratch/` |
| `opencv.py` | cv2 的定位与惰性加载（全仓唯一 `import cv2` 的地方） |
| `cv2_fetch.py` | 从 PyPI 取 cv2 轮子并抽出到 `extra/` |
| `infra.py` | 格式化、内存闸门、预算、计时与进度 |

界面层：`window.py` 主窗口（三栏 + 删除汇合点）、`model.py` 分组行与决策、`widgets.py` 自绘控件、`theme.py` 主题、`worker.py` 扫描线程、`dialogs.py` 删除方式对话框、`report.py` 导出、`_entry_symbols.py` 启动期杂事、`__main__.py` 入口。

模块职责与依赖方向的完整说明见 [docs/开发文档.md](docs/开发文档.md)。

## 第三方组件与许可

本仓库自己的代码是 [MIT](LICENSE)。打包产物里含第三方组件，其中 PySide6 与 libvips 是 LGPL-3.0，分发二进制时要附上许可全文，并保证用户可以替换这两个库。完整清单、版本、许可类型与分发义务见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)，发布二进制前请先读它。

PDF 与 AI 解码用 pypdfium2（BSD-3-Clause / Apache-2.0），随包分发。产物里没有 AGPL 组件。

## 系统要求

- Windows 10 / 11，64 位
- 不需要装 Python，免安装版与安装版都自带运行时

## 打包与发布

Release 页上挂着五个文件：安装包、免安装版 zip，加上两个外置组件的 zip 和一份校验和。前两个是本工具本体，自己打包也只需要这两个。

前置：

```bash
pip install -r requirements-dev.txt       # 里面有 PyInstaller
winget install --id JRSoftware.InnoSetup  # 只有要编安装包才需要
```

打包前先把正在运行的 `ImgDedup.exe` 关掉。它锁着产物时，PyInstaller 的 COLLECT 可能产出一个新旧文件混在一起的目录。

四种跑法，按你要什么挑：

```bash
python -m dev.make_installer --build      # 两个形态都出：先免安装版，再安装包
python -m dev.make_installer --portable   # 只出免安装版，不编安装包
python -m dev.make_installer              # 只编安装包，要求免安装版已存在
python -m dev.make_installer --check      # 只体检已有产物，不重新编译
```

`--build` 与 `--portable` 互斥。每条路的退出码都是体检结论，0 才算过，所以脚本里可以直接拿它当判据。

`--portable` 之后的体检只看免安装版那一半，不会因为「安装包不存在」判失败。没装 Inno Setup 的机器上就用它验证免安装版。

| 形态 | 产物 | 怎么用 |
|---|---|---|
| 免安装版 | `dist\ImgDedup\` | 整个文件夹拷到哪都能跑，不写注册表 |
| 安装版 | `dist\installer\ImgDedup-<版本>-setup.exe` | 双击安装，能在「应用和功能」里卸载 |

版本号读的是 `imgdedup_core/__init__.py` 里的 `__version__`，改版本只改那一处。

`--check` 只看图标嵌进去没有、体积对不对。要更实一层，拿 `python dev/check_artifacts.py` 跑一遍产物自检：它会启动 exe、核对缺 cv2 与缺模型时的提示、扫包里有没有混进 AGPL 组件。

两个会绊人的地方：

`--build` 内部带 `--clean` 重跑 PyInstaller，`dist\ImgDedup\extra\` 跟着被清掉重建。你之前把 cv2 放进去了的话，得再放一次。

免安装版的 zip 和 `SHA256SUMS.txt` 不是这个脚本产的。它们由 [.github/workflows/release.yml](.github/workflows/release.yml) 在发版时生成；本地想自己压，把 `dist\ImgDedup\` 压成 zip 就行。

发版不用打标签：改掉 `imgdedup_core/__init__.py` 里的 `__version__`、推上 `master` 就行。release.yml 会先跑一遍测试，再打包、下载两个外置组件、算校验和，按版本号建出 `v<版本>` 标签，最后把五个文件挂到 Release 上。本机不需要装 Inno Setup。

版本号没动的话这一步会跳过。一个版本号只发一次，否则同一个 `1.0.0` 会对应上两份不同的二进制，`SHA256SUMS.txt` 也就没意义了。想重发同一个版本，去 Actions 页手动跑一次 Release workflow 即可。

## 参与开发

```bash
pip install -r requirements-dev.txt
python -m unittest discover -s tests -p "test_*.py"   # 全量测试
python dev/check_no_network.py          # 门禁：测试不许依赖网络
python -m imgdedup_ui --selftest        # 核心引擎 / 界面 / 底层库 / 外置组件能否加载
QT_QPA_PLATFORM=offscreen python -m imgdedup_ui --interact-test   # 界面交互冒烟
python -m pyflakes imgdedup_core imgdedup_ui dev tests             # 静态检查
python dev/check_deps.py                # 依赖声明与第三方组件表是否一致
python dev/check_fresh_clone.py         # 按 git 的口径在干净副本里再跑一遍
python -m dev.make_installer --build
```

测试在 `tests/` 下，23 个模块、443 项断言。它不弹窗口、不需要图库、不需要模型、也不联网：离屏跑，用 Pillow 现场生成小图，外置组件缺失时相关用例自动跳过。

提交前过一遍 [.github/pull_request_template.md](.github/pull_request_template.md) 的自查清单。编码约定、质量门禁和常见改动怎么做，都在 [docs/开发文档.md](docs/开发文档.md)，动手之前值得看一遍。


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
