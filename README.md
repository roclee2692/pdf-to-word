# PDF-to-Word

[简体中文](README.md) · [English](README.en.md) · [Deutsch](README.de.md)

本地优先的 PDF → Word（DOCX）转换工具，提供 CLI、PySide6 桌面界面和转换后验证；明确区分**正文可编辑**与**固定版视觉保真**。适合文字版论文、报告和表格的重建与逐页校对，不承诺复杂 PDF 的完全还原。

Python ≥ 3.11 · 包版本 `1.0.4`（[pyproject.toml](pyproject.toml)）· 项目元数据声明 Apache-2.0（当前根目录无独立 LICENSE 文件；第三方材料授权另计）。归档目录中的 v1.0.x 是历史验收标识，不等于包版本。

## 快速开始

macOS / Linux（在仓库根目录）：

```bash
./scripts/setup.sh
./start.sh
```

仅需 CLI 时可用 `SKIP_GUI=1 ./scripts/setup.sh`。Windows 可在命令提示符执行：

```bat
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt -r requirements-gui.txt
.venv\Scripts\python -m pip install -e .
start.bat
```

视觉校验需要 LibreOffice（macOS：`brew install --cask libreoffice`；Linux/Windows 请安装对应版本）。如自动探测失败，在本地 `.env` 或环境变量中设置 `PDF2WORD_SOFFICE` 为实际可执行文件路径。详见 [平台说明](docs/PLATFORM.md)、[LibreOffice 设置](docs/SETUP_LIBREOFFICE.md)。历史完整 CLI/GUI 验收在 macOS；Windows/Linux 有启动支持，但没有完整跨平台 CI 或 Word/WPS/Pages 兼容性验收。

### CLI

```bash
# 默认全部页、positioned
./scripts/cli.sh convert input.pdf --out output.docx --dump-ir
# 选择页码与可编辑模式
./scripts/cli.sh convert input.pdf --pages 1,3-5 --mode editable --strict-visual --out editable.docx
# 批量（非递归）；输出目录使用新目录
./scripts/cli.sh batch ./input_pdfs/ --out ./output_docs/ --mode positioned
```

Windows 安装后可将 `./scripts/cli.sh` 换为 `.venv\Scripts\python -m pdf2word`。批量处理只匹配当前目录的 `*.pdf` / `*.PDF`，按文件 stem 生成 DOCX；请确保文件名 stem 唯一、输出路径未被占用，避免覆盖。

| 参数 | 含义 |
| --- | --- |
| `--mode` | positioned（默认）、editable、hybrid、fidelity |
| `--pages` | 从 1 开始；如 1、1-11、1,3-5；省略为全部 |
| `--workspace` | 作业工作目录，默认 workspace |
| `--dump-ir` | convert 时导出中间表示 JSON |
| `--strict-visual` | 视觉警告计为失败，但缺少 LibreOffice 时视觉层仍可能跳过 |
| `--no-validate` / `--no-visual-diff` | 跳过验证 / 仅跳过视觉比对 |

### GUI

拖入 PDF → Preflight → 选模式 → Convert → 查看验证摘要和左右对照预览（依赖可用的渲染结果）→ Open output。默认 positioned。macOS 若启动失败可查看 `logs/start.log`。Qt 是对照预览而非内嵌 Word 编辑器；实际修改需在目标 DOCX 编辑器中完成。

## 四种模式

| 模式 | 正常转换路径 | 推荐用途 |
| --- | --- | --- |
| `positioned` | 整页源图作为可移动的 Word 图片，附页码页脚 | 固定版交付、逐页校对 |
| `editable` | 流式原生段落、Run 和 Word 表格；尽力保留字体、上下标、简单公式或文字 fallback | 改字、改表、重新排版 |
| `hybrid` | 整页源图 + 隐藏文字/公式对象；不附加原生表格或推断网格线 | 视觉优先，尝试检索文字 |
| `fidelity` | 整页源图 + 页码页脚，无推断表格线 | 外观参考与归档 |

固定版不等同逐字编辑或精确像素复制：栅格化和页码页脚可能影响显示（页码字段存在不保证可见，可能被整页图遮挡）。Hybrid 的隐藏文字层不保证覆盖所有内容或在每个编辑器可搜索。复杂多行/嵌套 OMML、跨页和嵌套表、字体替换、封面引导线均有局限；Agent 自动修复环尚未完成。

## 扫描件与数据

预检会检测文本层，并记录首选、可用和实际执行的解析器。核心链路使用 pdfplumber native；Docling 是可选执行路径且失败会回退。虽然预检可探测 MinerU/PaddleOCR 等资源，当前转换服务未接通这两个完整解析器；仅设置 `PDF2WORD_ENABLE_EXTERNAL_PARSERS=1` 不代表 OCR 可用。无文本层时优先固定页图，若要编辑文字，应先用可靠 OCR 得到文字版 PDF；不要上传敏感文档给不受信任的 OCR 服务。

作业目录可能保留源页渲染图（视觉验证甚至会渲染未选页面）、解析图片、预检、选配 IR 与验证 JSON；报告可能含正文片段。隐藏文字不是脱敏。请检查工作目录及 DOCX 后再共享；勿提交 `workspace/jobs/`、本地 `.env`、`logs/`、`_recycle_bin/` 或下载的外置模型。

## 验证与历史回归

```bash
PYTHONPATH=src .venv/bin/python -m unittest discover -s tests -q
```

全量测试包含 [外置资源检查](tests/unit/test_open_source_resources.py)，要求 [third_party](third_party/README.md) 中三个完整本地仓库，而普通 Git 克隆不包含它们；未准备时该测试会失败。GUI smoke 默认跳过。

核心流程：预检 → 路由 → Canonical IR → DOCX 渲染 → 结构、文本、表格、图片、视觉验证。CER 是解析 IR 正文和 DOCX 抽取正文的归一化字符差异，不是源 PDF 识别率；两边同为空也可得 0，长文本使用有界近似。MAD 是配对渲染页缩放后平均灰度差（0–1），不是还原百分比，不能证明颜色或小公式、表格均准确。页数不同的前缀配对仅供诊断。交付须核对视觉层是否真正运行、页数一致、配对对齐，并在目标编辑器逐页检查。总 PASS / CLI 正常退出不等于所有层均运行且满足验收标准。

历史样本：[Attention 论文](NIPS-2017-attention-is-all-you-need-Paper.pdf)，11 页。以下是归档报告，不是当前分支复测或跨软件承诺：

| 历史版本 | 模式 | 渲染页数 | CER | mean MAD |
| --- | --- | ---: | ---: | ---: |
| v1.0.4 | editable | 11 | 0.0022 | 0.0737（视觉 warn） |
| v1.0.4 | positioned | 11 | — | 0.0194 |
| v1.0.5 | positioned / hybrid / fidelity | 各 11 | — | 各 0.0194 |

数据来源：[v1.0.4 报告](workspace/archive/v1.0.4-paper-90/validation/) · [v1.0.5 报告](workspace/archive/v1.0.5-table-clean/) · [v1.0.8 DOCX 归档](workspace/archive/v1.0.8-page-numbers/docx/)（后者未附完整验证报告）。项目交接门禁要求重新测量当前版本：页数精确匹配、positioned mean MAD ≤ 0.055、editable CER ≤ 0.005，以及对公式、表格和分页的人工检查。历史 47 项测试（1 跳过）不代表当前测试总数。

## 项目结构与文档

- [src/pdf2word/](src/pdf2word/)：核心、CLI、GUI、解析与验证
- [tests/](tests/)：单元与集成测试
- [scripts/](scripts/)：安装、CLI 和 LibreOffice 探测
- [MVP](docs/MVP.md) · [质量报告](docs/QUALITY_REPORT.md) · [交付报告](docs/DELIVERY_REPORT.md) · [下一班交接及验收门禁](docs/NEXT_MODEL_HANDOFF.md)
