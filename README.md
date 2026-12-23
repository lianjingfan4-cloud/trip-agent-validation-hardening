# Trip Agent · 校验与修订可信度增强

> 基于 [Jolyndra/trip-agent](https://github.com/Jolyndra/trip-agent)（`main@992bf10`）的一次独立补充贡献。  
> 本仓库**只包含新增/修改的补丁、说明与验证证据**，不复制原项目的课程材料与业务代码；应用补丁即可得到完整可运行版本。

**一句话：把“模型说行程满足约束”升级为“服务端逐项校验、界面展示真实核对结果、修订只动允许日期、异常可重试”。**

![生成后的系统核对：预算构成与结构化检查徽章](docs/06_验证截图_生成后的系统核对.png)

![修改预览：真实检查项、未核验提示与字段级差异](docs/07_验证截图_修改预览与字段差异.png)

## 这次补了什么

| 方向 | 原实现缺口 | 本次变化 |
| --- | --- | --- |
| 硬约束校验 | 只查活动–活动重叠；活动与午餐同刻、全零费用、错误去返程都能通过 | 新增活动–用餐、用餐–用餐重叠（每餐按 60 分钟预留）、不跨午夜、去返程 `from/to` 与出发/目的地一致、去程仅首日/返程仅末日、全部费用为 0 拒绝 |
| 可解释结果 | 响应只有金额字段，前端写死“✓ 检查通过” | `checks.items[]` 返回 `id / label / status / detail`；已通过项为 `passed`；实时票价、房价、开放时间固定为 `unverified` 并在界面显示黄色提示 |
| 修订可控 | 预览罗列整日内容、不标字段差异；中文保护/费用表达易漏 | `changed_days` 只列实际有变化的日期；`changes` 给出逐日变更字段；预览只显示变化字段的前后值；应用后保存检查状态，手动编辑活动会清空旧 `checks` |
| 中文约束 | “第一天保持原样/别动/其他天不变/预算不变”等说法解析不到 | 扩展保护日期与费用不增加表达；服务端仍以勾选的 `protected_days` 为硬约束 |
| 稳定性 | 24 KB 请求体上限卡 10 天修订；JSON 解析失败不重试；默认思考模式可能截断 | `MAX_BODY=200,000` 字节、`max_tokens=32,000`、默认 `thinking=disabled`；单次 45 秒/总 90 秒；JSON 解析失败、空输出、截断、429/5xx、网络超时可重试一次；401/402/403 不重试 |
| 并发与限流 | 全局 2 个并发槽被天气/地图占用时修订 503；所有 POST 共用 IP 限流 | 模型（2）与辅助请求（4）槽位隔离；按 `X-Trip-Client`（缺省回退 IP）分接口限流；同源检查兼容同主机 HTTPS 反代 |
| 测试与文档 | 6 个校验函数单测，无端到端验证 | **18 个单测全部通过**；无头 Edge + mock DeepSeek 走通生成→修订预览→应用→撤销，页面脚本错误为 0；项目内 6 份文档同步更新 |

## 验证结果

- `python -m unittest discover -s tests -v`：**Ran 18 tests in 0.004s — OK**，原始输出见 [08_unittest原始输出.txt](docs/08_unittest原始输出.txt)。
- 补丁在干净基线 `992bf10` 上实测 `git am` 可应用，应用后 18 个测试通过。
- 浏览器端到端（mock DeepSeek）结果见 [09_浏览器端到端验证记录.json](docs/09_浏览器端到端验证记录.json)：生成后 5 个 passed + 1 个 unverified；修订预览只列“每日标题、景点与活动”两个变化字段，旧写死文案检测为 `false`；应用后第 1 天仍 09:00、第 2 天 10:30；撤销恢复 09:00；`pageErrors=[]`。

**诚实边界**：本机没有可用的 DeepSeek Key，未调用真实 DeepSeek API；端到端验证使用的是 mock 模型，验证的是服务端校验、重试路径与前端联动，不代表真实模型的生成质量/成功率/延迟。酒店、票务、铁路、实时 POI 仍未接入，`unverified` 是明确标注而非已完成核验。分享/导入/删除行程、手动编辑餐/住/交通等原需求缺口不在本次范围。

## 如何应用补丁

```bash
git clone https://github.com/Jolyndra/trip-agent.git
cd trip-agent
git checkout -b contribution/validation-hardening 992bf10
git am /path/to/02_TripAgent_改进补丁.patch

cd '01-AI旅行助手/06.源代码/trip-agent'
python -m unittest discover -s tests -v
python server.py          # 打开 http://127.0.0.1:8765/
```

- 基线：`992bf10`；贡献提交内容对应本地提交 `fd93cfc`；改动规模 **12 个文件，+486 / -72 行**。
- 补丁文件：[02_TripAgent_改进补丁.patch](02_TripAgent_改进补丁.patch)
- 真实使用 DeepSeek 时按原项目 README 在仓库外保存 Key，并用 `TRIP_AGENT_KEY_FILE=/abs/path/to/deepseek.key` 启动；本仓库不含任何密钥。
- 可选环境变量：`TRIP_AGENT_MODEL_TIMEOUT`（默认 45）、`TRIP_AGENT_MODEL_BUDGET`（默认 90）、`TRIP_AGENT_THINKING`（默认 `disabled`）。

## 文档与证据

| 文件 | 内容 |
| --- | --- |
| [docs/01_TripAgent_补充贡献说明.pdf](docs/01_TripAgent_补充贡献说明.pdf) | 贡献说明完整版（可直接转发给组员） |
| [docs/04_TripAgent_验证报告.md](docs/04_TripAgent_验证报告.md) | 修改前后反例对比、18 个单测清单、浏览器验证方法与局限 |
| [docs/05_TripAgent_调研勘误与口径统一建议.md](docs/05_TripAgent_调研勘误与口径统一建议.md) | 54.2% 标签误读、62.5% 表述误读、三份材料的人群/市场口径收束建议 |
| [docs/06_验证截图_生成后的系统核对.png](docs/06_验证截图_生成后的系统核对.png) | 工作台：预算拆分 + 结构化核对项（含 `unverified`） |
| [docs/07_验证截图_修改预览与字段差异.png](docs/07_验证截图_修改预览与字段差异.png) | 修订预览：真实检查项、字段差异与未核验提醒 |
| [docs/08_unittest原始输出.txt](docs/08_unittest原始输出.txt) | 18 个单测原始输出 |
| [docs/09_浏览器端到端验证记录.json](docs/09_浏览器端到端验证记录.json) | mock 模型下端到端 DOM/状态验证记录（已去除本地路径） |

原始项目与课程材料归 [Jolyndra/trip-agent](https://github.com/Jolyndra/trip-agent) 所有。本仓库的改动不修改原仓库、未 push 到原仓库，也没有改动任何原始调研 Word/PPT。
