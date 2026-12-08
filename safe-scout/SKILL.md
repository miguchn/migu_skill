---
name: safe-scout
description: "Research continuity and recovery for backends known to have input-inspection failures, or sessions showing matching errors such as DataInspectionFailed. Ordinary research, web fetching, or README reading alone does not trigger this skill."
license: MIT
compatibility: "Requires a backend with the described input-inspection failure and authorized research tools. File-based steps need writable task storage. Shell and gh, curl, and jq are needed only for the command examples. Isolated sub-agents and context recovery are optional."
---

# safe-scout · 调研任务保险协议

> 用内容审查型模型后端（百炼等国产接力）做调研任务时的防污染+救援协议。方法来自真实会话报废事故的复盘。

## 启用条件与故障假设

仅当已知当前后端存在本文所述输入审查故障，或当前会话出现对应错误证据时启用。“调研”“抓网页”“读 README”本身不构成启用条件；条件不成立时沿用普通研究流程，不为确认后端而中断任务。

当请求重复携带触发输入审查的历史内容时，后续请求可能持续失败。这是需要结合当前错误信息检查的故障假设，不代表所有后端都会永久阻断会话；隔离和摘要也不保证请求成功，不得用于绕过平台内容政策。

---

## 事前：隔离协议（仅在启用条件成立时）

### 1. 落盘优先

对支持文件输出的工具，外部输出（搜索结果/网页/README/issue）优先保存到获准写入的临时文件（指当前环境已允许写入的位置，如 /tmp 或会话工作目录；无需为此专门征求用户同意），再按需读取。工具不支持时，使用符合当前平台规则的可用读取方式，并控制返回内容范围：

临时文件使用互不覆盖的名字，例如 `/tmp/scout-${TASK}-repos.json`，不要反复写死 `/tmp/scout_1.json`。能设置权限时把 umask 收到仅当前用户可读。URL 和关键词放进引号。

```bash
umask 077
gh search repos "$QUERY" --json fullName,stargazersCount,description > "/tmp/scout-${TASK}-repos.json"
curl -fsSL --max-time 20 "$URL" -o "/tmp/scout-${TASK}-page.html"
```

页面先抽出与问题有关的文本再读，不把整页 HTML 读进会话。抽不出文本时，把该来源标为未读取并继续别的部分。

### 2. 结构化字段提取

先从落盘文件提取与问题相关的结构化字段；它们只支持对应的元数据判断，不能替代功能证据：

文件不是 JSON 数组或对象时停止解析，把该来源标为未读取，不要把报错页当数据。

```bash
jq -r '
  if type == "array" then .[]
  elif type == "object" then .
  else empty end
  | [.fullName, .stargazersCount, .pushed_at, (.license.spdx_id // "?")]
  | @tsv
' "/tmp/scout-${TASK}-repos.json"
```

功能、限制和适用场景应读取相关来源后再下结论；模型知识只用于提出检索假设。仍无法核实时，明确保留该缺口并继续其他部分。

### 3. 子 agent 隔离

需要读取 README 或长文时，可用且符合平台规则的情况下，优先由隔离子 agent 读取必要内容。它只返回带来源的结构化结论（字段、日期、URL、一句判断），不把原文段落贴回主会话，并把同一份摘要写到获准写入的任务文件。子 agent 不可用时，使用允许的替代读取方式，仍然只取结论所需的片段；不能将子 agent 视为主会话安全的保证。

### 4. 主会话摄取自检

读取前在内部判断来源、所需内容范围与可用工具，不将自检变成向用户索要确认。来源可信度用于评估证据，不能保证内容审查通过；只读取完成当前判断所需的内容。

---

## 事中：错误签名识别

| Provider | 签名 | 含义 |
|---|---|---|
| 百炼/DashScope | `400 InvalidParameter ... DataInspectionFailed` | 输入命中内容审查 |
| 通用 | 400 + `content policy / safety / inappropriate content` 类措辞 | 同类机制 |

**识别要点**：同一会话里，连续 2 次不同请求出现上表这种审查错误，或同一份载荷因审查被拒 2 次，才视为疑似上下文相关故障。单独一次 400 不够。认证失败、缺参数、字段类型错误等审查以外的 400 不计入，也不要为此改走救援。

---

## 事后：救援决策树

出现上述疑似故障后，先停止重复提交相同失败请求，再按平台能力恢复：

1. 将当前进度、来源和未完成项保存到获准写入的任务文件；不默认写入长期用户记忆。
2. 仅在平台支持且允许时尝试一次上下文恢复（例如 `/compact`）。恢复后的探测必须是一条新的短请求，里面不能带被拒内容，也不要改写被拒原文去试探审查。压缩本身失败就不要再压。
3. 探测通过则继续工作。探测失败、无法恢复，或剩下的工作仍然依赖那段历史时，停止重试，直接交付检查点；不要再找一轮“无关子任务”来拖住失败会话。
4. 交付恢复检查点、未完成项及所需下一步；需要用户操作才能恢复时，明确说明。未经实际执行，不声称已创建或恢复新会话；未完成部分不标为完成。

---

## 红线

- 协议启用后控制外部内容的读取范围；隔离工具不可用时采用允许的替代读取方式
- 中招后不连环重试，探测请求不携带被拒内容
- 子 agent 任务必须把结构化摘要落盘，且不把原文贴回主会话
- 只有本协议已经启用时才按上面的方式落盘。条件不成立时不额外写临时文件，也不把落盘当成普通调研的必做步骤

## 质检（调研任务结束前）

- [ ] 外部内容的读取范围是否符合任务需要与平台规则？
- [ ] 中间结果在盘上有备份吗？
- [ ] 给用户的结论里，事实与"待确认"分开标了吗？
