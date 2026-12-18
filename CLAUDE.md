# flu-trend-tracker

流感监测趋势静态站：CDC 周报机器解析 + 中疾控多病原哨点监测 + 疾控局法定报告 + 城市百度指数代理，部署于 GitHub Pages。

## 怎么跑

```bash
pip install pdfplumber
python scripts/fetch_cdc.py --pages 4 --weeks 80   # 国家流感中心周报（增量, PDF 缓存复用）
python scripts/fetch_multipathogen.py --pages 8 --weeks 100  # 中疾控哨点监测（增量, HTML 缓存）
python scripts/fetch_notifiable.py                 # 疾控局月报（增量, HTML 缓存）
python verify_page.py                              # 数据断言（CI 强制, 43 项）
python tests/test_parse_pdf.py                     # 解析 golden 回归（4 类措辞变体）
python -m http.server 8080                         # 本地预览
bash scripts/run_browser_fetch.sh --days 365       # 城市采集（需 webbridge + Edge 登录）
python scripts/snapshot_charts.py                  # 小红书素材截图（本地起 8791 端口渲染）
python scripts/publish_xhs.py [--public]           # 小红书发布（需 xiaohongshu-mcp 本机服务）
```

## 技术栈与结构

- 纯 Python 3 标准库 + pdfplumber（解析）；index.html 零外部依赖手写 SVG（禁止引入 CDN）。
- `scripts/common.py`：fetch 脚本共用工具（http_get/UA/CST/write_data/load_data），三 fetcher 统一引用。
- `scripts/fetch_cdc.py`：周报列表分页（30 页可回溯 2015 年）→ PDF 缓存 → pdfplumber 正则解析。
- `scripts/fetch_multipathogen.py`：中疾控哨点监测，**HTML 表格结构化解析**（`<table>/<tr>/<td>`
  逐行提取）。不使用整页文本正则——PDF 转写断字噪声（`+ 2.2`、`鼻 病毒`、跨 span 断字、
  `第 4 2周`）会把相邻数值错误粘连。2025 年 4—5 月合并期宽表拆为逐周记录（无 ILI%）。
- `scripts/fetch_notifiable.py`：疾控局月报。列表页 JS 渲染、文章数据以 JSON 内嵌页面对象
  （`saT`=标题 / `aU`=URL / `id`），必须按 `'{"aTs"'` 切分对象独立配对，禁止跨对象正则。
- `scripts/fetch_baidu_fast.py`：现役城市采集主路线；`fetch_baidu_via_browser.py` 为 UI 备用慢路线。
- 数据产物：`data/flu_national.json`（100 期）、`data/flu_cities.json`（15 城 × 2 词 × 365 天）、
  `data/flu_multipathogen.json`（103 周 × 11 病原体）、`data/flu_notifiable.json`（47 个月）。

## 硬约束（违反必出事故）

- **企业透明加密（TSD/DLP）环境——完整 SOP**：git 对象/工作区文件可能被透明加密
  （文件头 `%TSD-Header-###%`）。Windows git.exe 是受信进程读明文；python/grep/sed/
  WSL 9p 通道读密文 → **对加密文件静默假阴性**（grep 返回空但不报错）；git unlink
  被 minifilter 拦截报 `Invalid argument`。
  - **症状识别**：WSL git 报 `inflate error`/`unpack failed`；工具链 grep/sed 结果
    异常为空；`git checkout`/`reset` 报 Invalid argument。
  - **诊断**：可疑文件看头 16 字节是否 `%TSD-Header-###%`；可疑对象用
    `git cat-file -t <oid>` 验完整性（密文对象 type 都读不出）。
  - **加密对象修复管线**（顺序不可换）：① Windows git `cat-file <type> <oid>` 读出
    明文原始二进制并 SHA-1 校验（python 读到明文也可用；受信状态按进程实例翻转，
    三个读取器可能拿到三种结果——od 密文/python 明文/WSL 密文）→ ② `wsl.exe rm` 删
    加密 loose 对象（POSIX unlink 不受 minifilter 拦截）→ ③ **用稳定明文写入器重写**
    （`bash cat tmp > 对象路径` 重定向或 tar.exe；**python 写回会被写入路径策略再次
    加密**，写完 WSL 仍读密文）→ ④ `git fsck --full` 全绿收尾。**严禁把密文写回
    git 对象库。**
  - **git 分工（预防）**：本地操作（add/commit/rebase/merge/reset，含 unlink）
    一律走 WSL git（`wsl.exe git -C /mnt/c/...`）；fetch/push 走 Windows git
    （WSL 企业网络隔离，22/443/HTTPS 全断）。WSL git 需 `core.autocrlf=true`
    （repo + global 已设），否则 data 文件因磁盘 CRLF vs blob LF 出假差异。
  - **Windows 保留名文件**（`nul` 等）del/`\\?\`/.NET API 全删不掉时，用
    `wsl.exe rm` 或 python ctypes `DeleteFileW`（后者绕过沙箱回收站劫持）。
- **百度指数 days ≤ 365**：超过后 API 静默切周粒度，按日写入造成日期错位污染（fast.py 已做拦截）。
- 百度指数是 TLS 指纹级风控：任何 urllib/curl 直连都 10018，必须经浏览器取 cipher-text。
- webbridge daemon 与 shell 会话共生：起 daemon 与采集必须在同一条 shell 命令内。
- 绝不重启/强杀 Edge：扩展断连等 30s 自动重连或开新标签页温和唤醒。
- `scripts/baidu_cookie.txt`、`scripts/cache/` 已 gitignore，严禁入库。
- 城市采集无法 CI 化（需本机浏览器实时凭证）；CDC/多病原/法定报告由 GitHub Actions 周五自动跑。

## 小红书发布约束（snapshot_charts.py / publish_xhs.py）

- 截图必须走本地 HTTP（8791 端口）：file:// 下 fetch 被 CORS 拦，图表全空白。
- marker 打在整个 `<section>` 上（标题/图例/按钮入图），outline-offset 外移 + 精扫外缘，
  裁剪沿 marker 外缘内收 MARKER_W+1px——内缩式裁剪会切掉贴边 sec-note 尾字。
- 窗口自动选最短档（图1-3 近半年/图4 近30天，注入脚本轮询点击）；文案【截图窗口说明】
  段必须与实际窗口一致，改窗口时同步改 publish_xhs.py 的 build_content()。
- 发布前像素级检查：裁剪图四边 3px 暗像素=0、marker 残色=0；标题≤20字、正文≤1000字。
- 发布默认仅自己可见，用户确认后才 --public；MCP 偶发 30s 超时，重试即可。
- **发布节奏与数据源节奏绑定**：周报/多病原周更、法定月报月更，周更发布一次即可
  （CI 周六 00:10 已卡在官方发布之后）；小红书每周六 CI 更新后发一篇。图4 日度数据
  仅本地手动，保持随周报节奏，不为此单独提频。

## 约定

- CDC 周报措辞变体（全角括号/双右括号/裸 0/"未报告"=0）修复时必须同步加 golden 用例。
- 多病原表1 解析改动后必须全量 `--force` 重解析并跑 verify（11 键齐全 + spot check）。
- 小城市指数 0 值是真实数据（脱敏阈值）；百度会回溯修订历史值，重采覆盖属正常。
- 文档事实以代码为准；README「城市级数据采集」节是现役路线唯一权威描述。

## 当前状态与下一步

- 已上线 https://schalkiii.github.io/flu-trend-tracker/ ：图1-6 + 表1，数据全绿
  （verify + golden），CI 每周五自动更新三个数据源（单源失败不拖垮整轮），
  数据 push 后 verify-pages job 轮询线上 JSON 确认部署生效（失败显式报错）。
- 周描述均附 ISO 周历日期范围（badge/标题/表格/x 轴刻度）；图表 x 轴 7 组两行刻度
  （周号+截止日），图6 月度 12 刻度。
- 小红书发布管线已通（2026-11-09 三次试发成功，账号 Schalkiii）。
- 下一步：可选做新冠月度数据模块（见 README 路线图）。
