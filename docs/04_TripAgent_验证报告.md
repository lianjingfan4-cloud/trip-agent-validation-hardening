# Trip Agent 补充贡献验证报告

- 验证日期：2026-12-23
- 基线：`992bf10`（main，原仓库）
- 贡献提交：`fd93cfc`（`contribution/validation-hardening`）
- 环境：Windows / Python 3.x + Node v24.20.0 / Microsoft Edge 159（无头）
- 说明：**无真实 DeepSeek API Key**；浏览器端到端验证通过临时 mock 注入 `server.deepseek`，实际验证的是服务端规则、重试分类与前端联动，不是模型生成质量评测。

## 1. 单元测试

执行：

```bash
cd '01-AI旅行助手/06.源代码/trip-agent'
python -m unittest discover -s tests -v
```

结果：**Ran 18 tests in 0.004s — OK**（`08_unittest原始输出.txt`）。原 6 个用例全部保留通过；新增 12 个：

1. `test_meal_overlaps_activity_is_rejected`：活动 09:00–10:00 与 09:30 午餐冲突拒绝。
2. `test_overlapping_meals_are_rejected`：午餐与晚餐时间重叠拒绝。
3. `test_activity_crossing_midnight_is_rejected`：23:30 + 90 分钟跨午夜拒绝。
4. `test_zero_total_cost_is_rejected`：所有费用置 0 拒绝。
5. `test_wrong_travel_leg_direction_is_retried_then_rejected`：去程 北京→广州（实际 上海→成都）被拒，并重试一次。
6. `test_return_leg_in_wrong_day_is_rejected`：第 2 天出现去程拒绝。
7. `test_generate_returns_structured_checks_and_unverified_notice`：生成返回结构化核对项与 `unverified` 提示。
8. `test_malformed_json_error_is_retried`：首次 JSON 无法解析后重试成功。
9. `test_model_fatal_error_is_not_retried`：401/402/403 类错误不重试。
10. 扩展 `test_protected_day_in_natural_language`：覆盖“保持原样”“别动”“其他天不变”“其余天不变”。
11. `test_keep_cost_phrases`：覆盖“预算不变”“费用不增加”“花费不能增加”“总费用不变”。
12. `test_revise_reports_only_actually_changed_days_and_fields` 与 `test_ten_day_complete_revise_payload_fits_body_limit`：只报告实际改变日期/字段；10 天完整修订载荷大于 24,000 字节且不超过 `MAX_BODY=200,000`。

## 2. 评审反例 → 修改后结果

| 反例 / 检查点 | 修改前实测 | 修改后实测 / 自动化断言 |
| --- | --- | --- |
| 活动 12:00–13:30，午餐 12:00 | `clean_day(complete=True)` 接受 | 拒绝：`活动…与午餐时间冲突` |
| 两餐时间重叠 | 接受 | 拒绝：`用餐时间冲突` |
| 23:30 开始 90 分钟活动 | 接受 | 拒绝：`活动跨越午夜` |
| 活动 09:00–10:00，午餐 09:30 | 接受 | 拒绝：`活动…与午餐时间冲突` |
| 上海→成都计划，去程 `from=北京,to=广州` | mock `generate()` 接受 | 拒绝：`去程起终点应为 上海→成都`；重试一次仍错则 `RuntimeError` |
| 中间日安排去程 / 返程 | 只检查首尾日“存在”对应 phase | 拒绝：`第 N 天不应安排去程/返程` |
| 全部费用为 0 | 接受，`estimated_cost=0, within_budget=true` | 拒绝：`全部费用估算为 0，缺少可用的预算估算` |
| 首次 DeepSeek 响应 JSON 无法解析 | 只调用一次，直接报错 | mock 第一次 `ModelRetryable`，第二次成功；`call_count=2` |
| 401/402/403 类错误 | 直接报错 | `ModelFatal` 不重试；`call_count=1` |
| “第一天保持原样，第二天晚点出发” | `protected_days_in == set()` | `protected_days_in == {1}` |
| “第一天别动，第二天晚点出发” | `set()` | `{1}` |
| “第二天晚点出发，其他天不变” | `set()`，targets 含所有引用日 | `{1,3}`（第 2 天可改） |
| “保留第一天，第二天晚点出发，其余天不变” | 只保护第 1 天 | `{1,3}` |
| “预算不变” / “总费用不变” | `keep_cost` 不触发 | `wants_keep_cost == True` |
| 10 天完整修订请求字节数 | 实测范围约 24.9–31.5 KB；超过旧 `MAX_BODY=24,000` 会 413 | 新上限 `200,000`，测试载荷 >24,000 且通过 |
| 预览“✓ 检查通过” | 前端写死字符串 | 浏览器实测显示服务端返回的 6 个核对项（5 passed + 1 unverified），旧写死文案为 `false` |
| 修改预览 | 展示整日全部条目，不改也算 changed | 只显示服务端 `changes` 中的字段（每日标题、景点与活动） |
| 天气/地图并发时提交修订 | 全局 2 槽位被占，修订返回 503（本次 QA 复现） | 模型槽位 2 + 辅助槽位 4 隔离；同流程修订 200 成功 |

## 3. 浏览器端到端（mock DeepSeek）

方法：临时 mock 服务替换 `server.deepseek`（对生成按请求中 `共N天` 返回 N 天完整计划；对修订返回第二天 09:00→10:30 的单日更新），其余 HTTP 校验、校验器、前端页面、静态资源、天气都走真实服务。用 Edge remote debugging + CDP 自动操作并采集截图/DOM/状态。

流程与结果：

1. 打开 `http://127.0.0.1:8770/`，填上海→成都、2 人、5000 元，提交 3 天行程。
2. 生成后主界面 `.trust-checks` 显示：结构与食宿交通完整、活动与用餐时间不重叠且不跨午夜、往返交通方向与日期正确、总费用未超预算（均 `check-pass`）；“实时票价、房价与开放时间核验”为 `check-warn`。
3. 输入“第一天保持原样，第二天晚点出发，费用不增加”，提交修订。
4. 预览出现：6 个核对徽章 + 费用不变徽章；检查项标题含“受保护：第 1 天；实际变更：第 2 天”；字段只显示“每日标题”“景点与活动”；旧/新文本正确（09:00 → 10:30）。
5. 点击“应用修改”：localStorage 第 2 天首项为 10:30，第 1 天仍为 09:00，存在 `previous`，对话 2 条，`checks` 已保存。
6. 点击“撤销”：第 2 天恢复 09:00。
7. `pageErrors=[]`；CDP 日志只有缺失的可选 `/ae.gif` 404 与扩展 `runtime.lastError`，无脚本异常。

完整记录：`09_浏览器端到端验证记录.json`。两张截图：`06_验证截图_生成后的系统核对.png`、`07_验证截图_修改预览与字段差异.png`。截图中健康状态显示“DeepSeek AI 已连接”是因为 mock 设置了可读密钥文件路径，不代表实际调用过真实 DeepSeek API。

## 4. 代码与静态检查

- `python -m py_compile server.py`：通过。
- `node --check`：`local-store.js`、`demo-trip.js`、`ai-integration.js`、`route-map.js` 均通过。
- `git diff --check`：无空白错误。
- 补丁：`git am` 可应用；zip 由 `git archive HEAD` 生成，不含 `.git`，无密钥、缓存、日志。

## 5. 未验证 / 不应声称

- 未设置 `TRIP_AGENT_KEY_FILE`，没有真实 DeepSeek 网络调用；真实模型的首次 JSON 成功率、生成耗时、约束修复率、并发限额与成本均未知。
- 未验证真实 OSRM/Open-Meteo 在评测窗口内的每次可用性；此前本机探测显示天气接口返回多日预报、OSRM foot 返回 200。
- 实时票价、房价、库存、开放时间没有接入；`unverified` 是诚实标注，不是完成验证。
- 手动编辑活动仍未走服务端校验（仅清空旧 checks 并提示），属于剩余可改进项。
- 浏览器 QA 使用 mock，不能替代 PPT 第 20 页要求的真实用户实验（首轮可用率 ≥60%、人工核验耗时下降 ≥30%、真实采用 ≥40% 等）。

## 6. 复现命令

```bash
cd '01-AI旅行助手/06.源代码/trip-agent'
python -m unittest discover -s tests -v
node --check web/ai-integration.js
```

完整浏览器 QA 需要替换模型或提供可用密钥；本次未将临时 mock 注入仓库，保持正式源码只走真实 DeepSeek 接口与明确错误处理。
