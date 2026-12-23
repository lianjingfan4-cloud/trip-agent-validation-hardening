# 一句话旅行 Demo 与展示 PPT · 使用说明

## 一、这次交付了什么

1. **一句话旅行 Demo**：新增页面 `/demo.html`，并在首页导航和表单区加入口。输入一句自然语言 → 看到可视化行程、预算环图、系统核对项、天气与导出/分享入口；可一键保存到完整工作台继续修改。
2. **已整合进同学仓库的 PR**：<https://github.com/Jolyndra/trip-agent/pull/1>
   - 我的 fork：<https://github.com/lianjingfan4-cloud/trip-agent>
   - 分支：`contribution/validation-hardening`
   - PR 状态：OPEN、MERGEABLE（clean）；我没有同学仓库的写权限，所以需要同学在 GitHub 点 Merge。
3. **展示 PPT**：`TripAgent_一句话旅行_展示.pptx`（11 页，含逐页演讲者备注），同内容 PDF 备份 `TripAgent_一句话旅行_展示.pdf`。
4. **截图与讲稿**：`截图/` 下 4 张实测页面图；`演示讲稿_逐页.md` 与 PPT 备注一致。

> 本机没有真实 DeepSeek Key，所以页面截图均为“**演示样例 · 未调用大模型**”模式；配置密钥后同一页由真实 DeepSeek 生成。真实场景 ¥4,230 样例来自团队 992bf10 的既有实测记录。

---

## 二、怎么把 Demo 跑起来（Windows 最简步骤）

### 方式 A：无 Key，先看完整效果（推荐演示前先确认页面）

1. 打开 PowerShell。
2. 复制粘贴：

```powershell
cd '01-AI旅行助手\06.源代码\trip-agent'
Remove-Item Env:TRIP_AGENT_KEY_FILE -ErrorAction SilentlyContinue
python server.py
```

3. 终端出现启动提示（服务默认监听 `127.0.0.1:8765`）后，浏览器打开：

<http://127.0.0.1:8765/demo.html>

4. 输入框已经预置了示例，也可以点下方示例标签；按 Enter 或“生成我的行程”。
5. 右上角会显示 **“演示样例模式”**，结果页显示 **“演示样例 · 未调用大模型”**。这是诚实标注，不是报错。
6. 演示结束回到终端按 `Ctrl+C` 停止。

> 端口被占用时先设 `$env:TRIP_AGENT_PORT='8766'` 再运行，页面改开 `http://127.0.0.1:8766/demo.html`。

### 方式 B：接真实 DeepSeek Key（现场真模型演示）

1. 把有权限使用的 DeepSeek Key（一行纯文本）保存到**仓库外**的文件，例如 `C:\Users\你\deepseek.key`。不要放进仓库或截图里。
2. 在同一个 PowerShell 里：

```powershell
$env:TRIP_AGENT_KEY_FILE = 'C:\Users\你\deepseek.key'
python server.py
```

3. 打开 `http://127.0.0.1:8765/demo.html`。右上角应显示 **“DeepSeek 已连接”**。
4. 输入同一句话提交，结果页应显示 **“DeepSeek 实时生成”**；若调用失败，会退回样例并在黄条提示失败原因，不会假装成功。
5. 首次从没运行过该服务时，用 `/api/health` 确认 `"ready": true`。

### 用 Git Bash / Linux / macOS

在仓库根目录执行：

```bash
./01-AI旅行助手/06.源代码/trip-agent/start-local.sh
# 有 Key 时：
TRIP_AGENT_KEY_FILE=/absolute/path/to/deepseek.key ./01-AI旅行助手/06.源代码/trip-agent/start-local.sh
```

然后打开 `http://127.0.0.1:8765/demo.html`。

---

## 三、现场演示怎么点（约 60–90 秒）

1. 打开 `/demo.html`，右上角确认状态（已连接 / 演示样例模式）。
2. 输入：

   > 我想从上海去成都玩3天，2个人，预算5000，不想早起，喜欢美食和 Citywalk

3. 回车后先看黄色/白色“**我先听懂了你说的**”条：上海 → 成都、3 天、2 人、预算 ¥5,000、美食、Citywalk；如果没写日期，会显式给出“默认假设：12月30日出发”。
4. 看结果：总预算 ¥5,000、预计花费（样例 ¥4,230 / mock 实时 ¥930）、预算环图、逐日时间线、食宿交通、系统核对项、天气。
5. 点“**DAY 2 / DAY 3**”切日；点活动后的“**地图 ↗**”可跳转 OpenStreetMap 搜地点。
6. 演示“真检查”：指出右侧“**系统核对**”有 5 个绿色 ✓ 和 1 个黄色“**实时票价、房价与开放时间核验**”；黄色项表示没接入数据源，不是全部通过。
7. 点“**进入完整工作台 · 继续修改 →**”：行程会存入浏览器，跳到原项目完整工作台；在这里可输入“第一天保持原样，第二天晚点出发，费用不增加”，预览字段差异后点“应用修改”，再点“撤销”。
8. 其他入口：
   - **复制分享文案**：把 Markdown 行程文案写进剪贴板。
   - **复制分享链接**：复制 `...?wish=你的那句话`；对方打开会自动填入并重新生成（对方需要能访问你的服务；结果不是把整份行程编码进链接）。
   - **Markdown / JSON**：下载文件，可发给同行的人。
   - 需要保留**同一份精确结果**时，请用 Markdown/JSON 导出，不要只发 `?wish=` 链接。

### 没 Key 时输入其他城市的说明

- 内置真实样例城市：**成都**（3 天、2 人、预算 ≥ 4,230，沿用团队真实样例并兼容新版校验）。
- 其他常见城市（杭州、北京、上海、西安等）由本地规则生成“演示样例”，页面上始终标“演示样例 · 未调用大模型”；
- 配置真实 Key 后，目的地、天数、人数、预算按你句子解析并交给模型生成。

---

## 四、PPT 怎么用

- 文件：`TripAgent_一句话旅行_展示.pptx`（16:9，11 页）。
- 每页都写了**演讲者备注**：PowerPoint 里用“幻灯片放映 → 演讲者视图”能直接看到；同内容也导出在 `演示讲稿_逐页.md`。
- `TripAgent_一句话旅行_展示.pdf` 是同一份 PPT 的 PDF 备份，现场 PowerPoint 不方便时可直接放 PDF；截图在 `截图/`。
- 建议讲述顺序（约 7–8 分钟）：
  1. 封面：把一句话变成一趟能走的旅行；
  2. 为什么做：24 人调研痛点（标注便利样本）；
  3. 我们做的闭环：说人话 → 听懂 → 排行程 → 核对 → 看得见；
  4. 实际页面：一句话输入；
  5. 实际页面：可视化结果；
  6. 技术架构：浏览器 + 单文件 Python 服务 + DeepSeek/Open-Meteo/OSM；
  7. 本次核心贡献：把写死的“检查通过”变成服务端真检查；
  8. 局部修改：只改允许日期，字段级 diff，可撤销；
  9. 证据：19 个测试、浏览器 0 脚本错误、团队真实样例 ¥4,230；
  10. 诚实边界与下一步；
  11. 现场 60 秒演示口令 + 谢谢。

---

## 五、这次实际验证了什么

- 单元测试：**19 个全部通过**（原 6 个 + 本次新增 13 个）。
- 无头 Edge + mock DeepSeek：→ 表单/一句话页输入 → 结果渲染 → 切日 → 修订预览 → 应用 → 撤销；`pageErrors=0`；移动端 390×844 无横向溢出。
- 无 Key 真实本地服务：`/demo.html` 输入后展示“演示样例 · 未调用大模型”，成都样例 ¥4,230 和杭州本地规则样例均渲染正常；点击“进入完整工作台”后在 `/index.html#itinerary` 能看到保存的样例，并展开系统核对。
- 未做真实 Key 下的端到端实拍；现场有 Key 时建议先按“方式 B”跑一遍。

## 六、如果后面要继续更新

- PR：<https://github.com/Jolyndra/trip-agent/pull/1>（同学合并后即可在他的仓库看到全部改动）。同学没有合入前，也可以直接看我的 fork 分支 <https://github.com/lianjingfan4-cloud/trip-agent/tree/contribution/validation-hardening>。
- 本展示仓库（补丁、说明、PPT 与截图）：<https://github.com/lianjingfan4-cloud/trip-agent-validation-hardening>；在线展示页 <https://lianjingfan4-cloud.github.io/trip-agent-validation-hardening/>。
- 本地完整整合分支在 fork 仓库 `<https://github.com/lianjingfan4-cloud/trip-agent/tree/contribution/validation-hardening>`。
