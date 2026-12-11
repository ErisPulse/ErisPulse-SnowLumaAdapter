# 更新日志

所有版本更新遵循 [语义化版本控制](https://semver.org/lang/zh-CN/) 规范。同一版本内多次修改更新既有条目为最终形态，不追加过程记录。

> 本项目已暂时归档（见 README 公告），以下为此前发布历史。

---

## [0.3.6] - 2026/12/11

### 变更

- 明确标准文件动作信号口径：`upload_file` 原生映射 OB11 `upload_group_file` / `upload_private_file`；`get_file` 与分片传输动作按 OB11 后端能力透传，后端不支持时原样返回其后端错误码，适配器不代答 `10002`。`get_file` 资源查询语义与消息 file 附件段区分。
- 校正动作覆盖声明：200 为适配器封装数（192 公开 + 8 兼容别名），完整覆盖官方动作目录（SnowLumaDocs catalog @84f4cde 共 193 项）并含上游运行时新增动作；上游后续新增动作经 `Api.call` 透传。platform-features 补充官方文档引用，文档版本标记同步 0.3.6。

### 修复

- 文件上传不再固定 `base64://`：OB11 实现对该形态支持不一（go-cqhttp 的 `upload_group_file`/`upload_private_file` 仅接受本地路径，NapCat/SnowLuma 支持 base64）。`Api.upload_file`、`Send.File` 与 `Send.UploadGroupFile` 发送前按来源选择形态——本地路径直传（失败回退 base64），bytes/URL 先 base64、后端拒绝时写临时文件以本地路径重试并记忆账户能力（临时文件用后即删）；两次均失败透传最后一次后端响应。`Send.File` 改经 `upload_group_file`/`upload_private_file` 发送（原 `send_msg` file 段仅部分实现支持）。

## [0.3.5] - 2026/11/10

### 修复

- 请求审批账户归属校验与上下文持久化。

## [0.3.4] - 2026/11/10

### 变更

- 基线协议标准化对齐。

## [0.3.2] - 2026/11/08

### 优化

- 连接中间态日志。

## [0.3.1] - 2026/11/07

### 修复

- 事件注入账户身份，bot_id 未回填也能精确路由。

## [0.3.0] - 2026/11/07

### 变更

- 官方 API 全量对齐（200/200 动作）。

> 更早历史见 git 提交记录与 GitHub Releases。
