# Trip Agent · 校验增强 + 一句话旅行 Demo

> 基于 [Jolyndra/trip-agent](https://github.com/Jolyndra/trip-agent) 最新 `main@c3c40f4` 的补充贡献。  
> 本仓库**只保存新增/修改的补丁、说明、演示 PPT 与验证证据**，不复制原项目的业务代码与课程材料；对原仓库应用补丁（或直接看 fork 分支）即可获得完整可运行版本。

**一句话：把“模型说行程满足约束”升级为“服务端逐项校验、界面展示真实核对结果、修订只动允许日期”；再加上“说一句话就生成可视化行程”的 `/demo.html`。**

> 正在向原仓库提交 PR：[Jolyndra/trip-agent#1](https://github.com/Jolyndra/trip-agent/pull/1)  
> fork 分支（可直接查看完整整合后代码）：[lianjingfan4-cloud/trip-agent @ contribution/validation-hardening](https://github.com/lianjingfan4-cloud/trip-agent/tree/contribution/validation-hardening)

## 一句话旅行 Demo（新增）

在首页导航和表单区增加“一句话体验”入口；打开 `/demo.html`，输入一句自然语言：

> 我想从上海去成都玩3天，2个人，预算5000，不想早起，喜欢美食和 Citywalk

- **听得懂**：浏览器本地把句子解析为出发地、目的地、天数、人数、预算、偏好与额外要求，不额外消耗模型调用；没说日期/预算会在页面显示“默认假设”。
- **两种模式都诚实**：配置 `TRIP_AGENT_KEY_FILE` 时为真实 DeepSeek 生成，页面标“DeepSeek 实时生成”；没有 Key 或调用失败时明确标“演示样例 · 未调用大模型”，使用内置成都样例 / 本地规则渲染，不冒充真实 AI。
- **不只文字**：逐日时间线、食宿交通明细、预算环图、结构化核对项（含黄色“未核验”项）、Open-Meteo 天气、地点 OpenStreetMap 搜索链接、复制分享文案/链接、Markdown/JSON 下载。
- **能继续改**：点击“进入完整工作台 · 继续修改 →”把行程存入 `localStorage` 并跳到原工作台，可继续使用 Copilot 局部修订、字段级预览、应用与撤销。

![一句话输入页](docs/demo-input.png)

![真实结果页（本地配置 DeepSeek Key 后实测生成）](docs/demo-result.png)

> 截图为本地配置真实 DeepSeek Key 后的实测页面：来源徽章“DeepSeek 实时生成”，分项合计 ¥4,380；黄色项“实时票价、房价与开放时间核验”仍明确标未核验。

## 校验与修订可信度增强（本次核心）

| 方向 | 原实现缺口 | 本次变化 |
| --- | --- | --- |
| 硬约束校验 | 只查活动–活动重叠；活动与午餐同刻、全零费用、错误去返程都能通过 | 新增活动–用餐、用餐–用餐重叠（每餐按 60 分钟预留）、不跨午夜、去返程 `from/to` 指向出发地/目的地（兼容“上海虹桥站/成都东站”等站名）、去程仅首日/返程仅末日、全部费用为 0 拒绝 |
| 可解释结果 | 响应只有金额字段，前端写死“✓ 检查通过” | `checks.items[]` 返回 `id / label / status / detail`；已通过项为 `passed`；实时票价、房价、开放时间固定为 `unverified` 并在界面显示黄色提示 |
| 修订可控 | 预览罗列整日内容、不标字段差异；中文保护/费用表达易漏 | `changed_days` 只列实际有变化的日期；`changes` 给出逐日变更字段；预览只显示变化字段的前后值；应用后保存检查状态，手动编辑活动会清空旧 `checks` |
| 中文约束 | “第一天保持原样/别动/其他天不变/预算不变”等说法解析不到 | 扩展保护日期与费用不增加表达；服务端仍以勾选的 `protected_days` 为硬约束 |
| 稳定性 | 24 KB 请求体上限卡 10 天修订；JSON 解析失败不重试；默认思考模式可能截断 | `MAX_BODY=200,000` 字节、`max_tokens=32,000`、默认 `thinking=disabled`；单次 45 秒/总 90 秒；JSON 解析失败、空输出、截断、429/5xx、网络超时可重试一次；401/402/403 不重试 |
| 并发与限流 | 全局 2 个并发槽被天气/地图占用时修订 503；所有 POST 共用 IP 限流 | 模型（2）与辅助请求（4）槽位隔离；按 `X-Trip-Client`（缺省回退 IP）分接口限流；同源检查兼容同主机 HTTPS 反代 |
| 测试与文档 | 6 个校验函数单测，无端到端验证 | **20 个单测全部通过**；无头 Edge + mock DeepSeek 走通生成→修订预览→应用→撤销；无 Key 真实本地服务验证成都/杭州样例与保存到完整工作台；配置本地真实 Key 后页面生成/修订实测通过 |

## 展示 PPT

- [docs/TripAgent_一句话旅行_展示.pptx](docs/TripAgent_一句话旅行_展示.pptx)：11 页，含逐页演讲者备注；可直接放映。
- [docs/TripAgent_一句话旅行_展示.pdf](docs/TripAgent_一句话旅行_展示.pdf)：同内容 PDF 备份。
- [docs/10_一句话Demo与展示PPT使用说明.md](docs/10_一句话Demo与展示PPT使用说明.md)：怎么跑 Demo、怎么现场演示、PPT 怎么讲。
- 截图见 [docs/demo-input.png](docs/demo-input.png)、[docs/demo-result.png](docs/demo-result.png)，更多在 `docs/`。

## 验证结果

- `python -m unittest discover -s tests -v`：**Ran 20 tests — OK**（原 6 个 + 新增 14 个）。
- 补丁在干净基线 `c3c40f4` 上可 `git am` 应用（两个提交）；应用后测试通过。
- 浏览器端到端（mock DeepSeek）：生成 → 预览 → 应用 → 撤销，`pageErrors=0`；无 Key 真实服务：`/demo.html` 展示成都样例、杭州本地样例，保存后在 `/index.html#itinerary` 正常显示；390×844 移动端无横向溢出。
- **真实 DeepSeek API 本地实测**：`/demo.html` 一句话输入 → 真实生成成功（约 30.4s，含一次重试），分项合计 ¥4,380，4 passed + 1 unverified，`pageErrors=0`；完整工作台真实修订约 4.7s，只改第 2 天、受保护第 1 天不变、总费用不增加。详见 [docs/真实API本地实测记录.md](docs/真实API本地实测记录.md)。

**诚实边界**：曾用本地 Key 实测页面生成与修订；Key 仅存本机仓库外，服务只绑定 `127.0.0.1`，从未上传到本仓库。酒店、票务、铁路、实时 POI 仍未接入，`unverified` 是明确标注而非已完成核验。分享/导入/删除、手动编辑餐/住/交通等原需求缺口不在本次范围。分享链接只编码输入句子，不编码整份行程；要保留精确结果请用 Markdown/JSON 导出。

## 如何应用补丁

```bash
git clone https://github.com/Jolyndra/trip-agent.git
cd trip-agent
git checkout -b contribution/validation-hardening c3c40f4
git am /path/to/02_TripAgent_改进补丁.patch

cd '01-AI旅行助手/06.源代码/trip-agent'
python -m unittest discover -s tests -v
python server.py          # 打开 http://127.0.0.1:8765/demo.html
```

- 基线：`c3c40f4`；补丁包含：校验增强 + 一句话 Demo + 真实 API 说明一致性修复/展示材料/学习笔记（`git am` 会依次应用多个提交）。最新代码与材料已通过 PR 合入团队主仓库：PR #1（已合并）、PR #2（展示材料）。
- 真实使用 DeepSeek 时按原项目 README 在仓库外保存 Key，并用 `TRIP_AGENT_KEY_FILE=/abs/path/to/deepseek.key` 启动；本仓库不含任何密钥。
- 可选环境变量：`TRIP_AGENT_MODEL_TIMEOUT`（默认 45）、`TRIP_AGENT_MODEL_BUDGET`（默认 90）、`TRIP_AGENT_THINKING`（默认 `disabled`）。

## 文件与证据

| 文件 | 内容 |
| --- | --- |
| [02_TripAgent_改进补丁.patch](02_TripAgent_改进补丁.patch) | 完整补丁（3 个提交，可 `git am`） |
| [docs/真实API本地实测记录.md](docs/真实API本地实测记录.md) | 本地真实 Key 下的生成/修订实测记录（不含密钥） |
| [docs/从零看懂TripAgent_智能体学习笔记.md](docs/从零看懂TripAgent_智能体学习笔记.md) / [PDF](docs/从零看懂TripAgent_智能体学习笔记.pdf) | 从数据模型、prompt、校验、修订到测试的完整学习笔记 |
| [docs/TripAgent_一句话旅行_展示.pptx](docs/TripAgent_一句话旅行_展示.pptx) | 11 页展示 PPT（含备注） |
| [docs/TripAgent_一句话旅行_展示.pdf](docs/TripAgent_一句话旅行_展示.pdf) | 展示 PPT 的 PDF 备份 |
| [docs/10_一句话Demo与展示PPT使用说明.md](docs/10_一句话Demo与展示PPT使用说明.md) | Demo 启动、现场演示步骤、PPT 使用方式（已配本地 Key 版） |
| [docs/01_TripAgent_补充贡献说明.pdf](docs/01_TripAgent_补充贡献说明.pdf) | 校验阶段贡献说明（当时 18 个测试；历史版本） |
| [docs/04_TripAgent_验证报告.md](docs/04_TripAgent_验证报告.md) | 修改前后反例对比、单测清单、浏览器验证方法与局限 |
| [docs/05_TripAgent_调研勘误与口径统一建议.md](docs/05_TripAgent_调研勘误与口径统一建议.md) | 54.2% / 62.5% 调研表述误读、人群/市场口径建议 |
| `docs/demo-input.png` / `docs/demo-result.png` / `docs/demo-revise.png` | 真实 Key 下的一句话输入页、结果页、真实修订预览截图 |
| [docs/08_unittest原始输出.txt](docs/08_unittest原始输出.txt) | 18 个测试阶段原始输出（历史） |
| [docs/09_浏览器端到端验证记录.json](docs/09_浏览器端到端验证记录.json) | 浏览器 QA 记录（mock 模型，已去除本地路径） |

原始项目与课程材料归 [Jolyndra/trip-agent](https://github.com/Jolyndra/trip-agent) 所有。本仓库的改动不直接修改原仓库（通过 PR 提交）、也没有改动任何原始调研 Word/PPT。
