# 凌晨 3 点 ETL 挂了：我用 dolphin-mcp-pilot 让 AI 智能体完成了一次故障救火

> 一次真实的 DolphinScheduler 故障排查演练：夜间 ETL 工作流失败，全程通过 MCP 工具用自然语言驱动 AI 智能体完成诊断、修复与重跑，没有打开 DS 网页控制台。

## 背景

[dolphin-mcp-pilot](https://github.com/iflytek/dolphin-mcp-pilot) 是科大讯飞开源的一个 MCP server，把 Apache DolphinScheduler 的运维能力封装成 58 个 MCP 工具，让 AI 智能体（Claude Code、Cursor、OpenClaw 等）可以用自然语言直接操作调度系统——查实例、读日志、改工作流、重跑失败任务。

恰好官方在办 [HER Hack-Astron #3 真实使用案例挑战赛](https://github.com/iflytek/dolphin-mcp-pilot/issues/25)，我搭了一个本地环境，演练了一个最常见的运维场景：**夜间 ETL 工作流失败，远程救火**。

## 环境

| 组件 | 版本 |
|---|---|
| DolphinScheduler | 3.4.2 standalone（本地 Docker） |
| dolphin-mcp-pilot | 0.3.0（commit d33f072，本地 Docker） |
| MCP 宿主 | Claude Code |
| 工作流 | `daily_user_etl`：extract_data → transform_data → load_data |

工作流是一个典型的三节点 ETL：抽取用户数据 → 转换 → 加载。我故意在 transform 节点埋了一个故障：脚本引用了一个不存在的外部文件 `/opt/etl/transform.py`。

## 故障现场

凌晨的定时调度触发后，工作流实例列表里出现了失败记录：

![工作流实例列表：#2 失败，#3 重跑成功](images/workflow-instances.png)

注意这里有个细节：**实例 #1 是"成功"的，但数据其实是坏的**——因为第一个版本的 shell 脚本没写 `set -e`，`python3` 命令报错后脚本继续执行，整体退出码仍然是 0。DolphinScheduler 忠实地报告了 SUCCESS，但转换步骤实际上什么都没做。这是真实运维里非常常见的"假成功"陷阱。

加上 `set -e` 后，实例 #2 立刻暴露了真实问题：`transform_data` 节点 FAILURE。

## 诊断：让智能体去查

传统做法是打开 DS 控制台，一层层点进项目 → 工作流实例 → 任务实例 → 日志。这次我直接让智能体通过 MCP 工具去查。

第一步，列出失败实例（`ds_raw_get` 走原始 API 透传）：

```
>>> 检查 nightly-etl 项目的失败实例
$ python3 mcp_client.py ds_raw_get '{"path":"/projects/.../workflow-instances?pageNo=1&pageSize=5"}'

{
  "code": 0,
  "data": {
    "totalList": [
      { "id": 2, "state": "FAILURE", "name": "daily_user_etl-20260819212718000", ... },
      { "id": 1, "state": "SUCCESS", "name": "daily_user_etl-20260819212447274", ... }
    ]
  }
}
```

第二步，直接拉失败任务的日志：

```
>>> 获取失败任务的日志
$ python3 mcp_client.py ds_raw_get '{"path":"/log/detail?taskInstanceId=6&limit=500"}'

{
  "code": 0,
  "data": {
    "message": "...
    -> python3: can't open file '/opt/etl/transform.py': [Errno 2] No such file or directory
    -> process has exited. exitStatusCode:2
    ..."
  }
}
```

根因一目了然：transform 节点引用的外部脚本在 worker 上不存在。

![MCP 交互全过程](images/mcp-interaction.png)

## 修复：不碰控制台，直接改工作流定义

修复方案：把对外部脚本的依赖换成内联 Python（转换逻辑很简单，用标准库 csv 就够了），然后通过 MCP 工具更新工作流定义。

这里有个**关键坑**：dolphin-mcp-pilot 0.3.0 的高级工作流工具（如 `ds_create_dag_workflow`）走的是旧版 `process-definition` API 路径，而 DolphinScheduler 3.4.x 已经改名为 `workflow-definition`，直接调会返回 405 Method Not Allowed。

官方仓库的 e2e 测试里也注明了这一点：

> `Workflow tests removed: standalone DS API returns HTTP 405 for workflow endpoints`

解决办法是用 dolphin-mcp-pilot 提供的 **raw API 透传工具**（`ds_raw_get/post/put/delete`）作为"安全阀"——它把请求原样转发给 DS，不受封装工具的版本假设限制。修复流程：

1. `ds_raw_post` 下线工作流（ONLINE 状态不允许编辑）
2. `ds_raw_get` 拉取当前工作流定义（任务 JSON + 依赖关系）
3. 修改 `transform_data` 的 `rawScript`，换成内联 Python：

```python
python3 << 'PYEOF'
import csv
with open('/tmp/users.csv', 'r') as f:
    rows = list(csv.DictReader(f))
with open('/tmp/users_transformed.csv', 'w', newline='') as f:
    writer = csv.DictWriter(f, fieldnames=['user_id', 'username', 'created_at', 'processed_at'])
    writer.writeheader()
    for row in rows:
        row['processed_at'] = '2026-08-19'
        writer.writerow(row)
PYEOF
```

4. `ds_raw_put` 提交更新（工作流升到 v3）
5. `ds_raw_post` 重新上线
6. `ds_raw_post` 触发重跑

## 验证

重跑后实例 #3 全绿：

```
✅ 实例 #3: SUCCESS
  ✅ extract_data   | SUCCESS
  ✅ transform_data | SUCCESS  (修复后)
  ✅ load_data      | SUCCESS
```

回到 DS 控制台确认（唯一一次打开控制台，为了截图取证）：实例 #3 SUCCESS，三个节点全部通过。

## 踩坑记录

1. **DS 3.4.x 的 API 路径改名**：`process-definition` → `workflow-definition`，`process-instances` → `workflow-instances`，`start-process-instance` → `start-workflow-instance`。封装工具跟不上时，raw 透传是救命的。
2. **MCP pilot 的 DS 会话缓存**：服务端缓存了 30 分钟的 DS 会话，DS 重启后缓存失效会导致 401。`docker restart dolphin-mcp-pilot` 即可。
3. **shell 任务记得加 `set -e`**：否则任务失败了工作流还报成功，监控完全失明。这次实例 #1 的"假成功"比实例 #2 的失败更值得警惕。
4. **ONLINE 状态的工作流不能编辑**：必须先下线再改再上线，顺序不能乱。

## 总结

整个救火过程——定位失败实例、读日志、改工作流定义、重跑、验证——全部通过 MCP 工具完成，没有在 DS 控制台里点过一下。对运维场景来说，这意味着：

- **可对话化**：排查过程本身就是一串结构化的工具调用，天然可记录、可复盘
- **可自动化**：智能体可以把"查失败 → 读日志 → 按预案修复 → 重跑"串成自动值班流程
- **版本兼容有兜底**：封装工具覆盖不到的地方，raw API 透传保证了任何 DS 版本都能操作

项目地址：https://github.com/iflytek/dolphin-mcp-pilot ，案例画廊在 `cases/` 目录，欢迎也去分享你的使用故事。
