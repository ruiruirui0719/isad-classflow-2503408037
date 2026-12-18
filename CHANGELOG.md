# CHANGELOG · ClassFlow 阶段五实施

> 记录格式：改动文件 / 改动原因 / 验证命令与结果。  
> 选题：课堂数据仓 + 公平考核增强；实施项：A2、A3、A5（含 A4 统计增强要素）。

## [2026-12-18] feat: 教师身份改为不可逆摘要校验（A3 / FR-01）

- **改动文件**：`05-实施成果/classflow-cloud.js`、`05-实施成果/classflow.js`
- **改动原因**：v1.0 前端明文教师口令（此处脱敏，明文串不写入任何提交物）可被查看源码取得，属安全与公平风险（P1）。改为「盐 + SHA-256 摘要 + 恒定时间比较」，源码只存摘要；UI 标注演示级安全边界。
- **验证命令**：
  - `grep -nE "teacherCode|<旧明文口令>" 05-实施成果/classflow-cloud.js` → 0 命中（旧明文串全文脱敏，详见 README）
  - `node 05-实施成果/tests/test-A3-identity.js` → PASS 6 / FAIL 0
- **结果**：明文凭据零命中；自实现 SHA-256 与 Node crypto 在 5 组用例（含中文）完全一致；正确课堂码通过、错误码拒绝；一次性课堂码按课堂派生。

## [2026-12-18] fix: 云端互动可靠性——去重 / 降级 / 补拉 / 防叠加（A2 / FR-02/03/04/07）

- **改动文件**：`05-实施成果/classflow-cloud.js`（`poll`、`dedupeById`）、`05-实施成果/classflow.js`（`startLiveSync`）
- **改动原因**：原轮询静默失败、无去重、无重连、定时器叠加（P2）。
- **验证命令**：`node 05-实施成果/tests/test-A2-reliability.js` → PASS 6 / FAIL 0
- **结果**：按已见最大 id + seen 集合去重；连续失败 3 次触发降级并清定时器停止空转；可见性补拉监听注册且 stop 后清理；stop 幂等，无定时器叠加。

## [2026-12-18] feat: 过程数据入仓与公平增强（A5 / FR-05/08/10/11/13）

- **改动文件**：`05-实施成果/classflow-cloud.js`（`submitAnswer`、`checkAnswerDedupe`、`setAnonymousId`）、`05-实施成果/classflow.js`（`maskSid`、`buildArchive`、`pushArchive`、`computeStats`、`exportStatsCsv`、`showStats`、`enterLive`）
- **改动原因**：过程数据仅存 localStorage/临时云端表、可重复作答、统计维度单一、无脱敏入仓（P3/P5）。
- **验证命令**：`node 05-实施成果/tests/test-A5-datawarehouse.js` → PASS 11 / FAIL 0
- **结果**：防重复作答（占位 + 失败释放 + 服务端唯一键兜底）；统计含各选项人数/占比/正确率、CSV 导出、空状态；学号脱敏仅留后 4 位；归档正文无完整学号、无标准答案键；`pushArchive` 经 mock Contents API 提交到 `data/` 路径成功。

## [2026-12-18] test: 新增自动化测试脚本与运行证据

- **改动文件**：`05-实施成果/tests/*.js`、`05-实施成果/outputs/test-run.txt`
- **改动原因**：任务 A 要求「实测可运行并附运行输出」；4.6 加分项鼓励自动化测试脚本。
- **验证命令**：见 `05-实施成果/README.md` 运行方式。
- **结果**：`node --check` 双文件通过；三项测试合计 23 条全部 PASS；运行输出含时间戳与命令，存档于 `outputs/test-run.txt`。

---

## 验证总览

| 命令                                | 结果             |
| --------------------------------- | -------------- |
| `node --check classflow.js`       | 通过             |
| `node --check classflow-cloud.js` | 通过             |
| `grep` 明文口令扫描                     | 0 命中           |
| `test-A3-identity.js`             | 6/6 PASS       |
| `test-A2-reliability.js`          | 6/6 PASS       |
| `test-A5-datawarehouse.js`        | 11/11 PASS     |
| **合计**                            | **23/23 PASS** |

> 数据边界声明：全部验证使用本地 mock，未对线上云端生产数据或课程仓库执行写入/删除。
