# dot-wecom-bridge

[English](README.en.md)

把本人企业微信私聊接到原来的 ChatGPT dot。通过企业微信**智能机器人长连接模式**接收消息，再由官方 Secure MCP Tunnel 交给 dot，最终回复回到原私聊。

本仓库负责企业微信收发，共享运行和存储能力由 `dot-bridge-core` 提供。需要同时使用多个聊天应用时，从 [DotBridge 总仓库](https://github.com/Arcueid77/dot-bridge)安装和管理。

需要企业管理员在管理后台创建支持长连接的智能机器人，取得 Bot ID 和长连接 Secret。运行配对命令后，在本人和机器人的私聊里发送临时口令，就能保存本人绑定。这里接入的是智能机器人，不适用于仅能发消息的群机器人 Webhook，也没有提供自建应用 XML 回调模式。

支持本人私聊文字、图片和文件。图片与文件可以下载、解密后交给 dot；收到语音时，企业微信提供的是转写文字，没有原始音频。dot 可以回复文字、图片、已有 AMR 语音或文件。视频目前只显示类型提示。

单个附件最多 5 MiB；发送语音需为 AMR、最多 2 MiB。每条原消息对应一个最终回复，可以选文字或一个附件；附件不附带说明文字。文字回答最多 20,000 字符，超过原生单条限额时，完整内容作为一份 `answer.txt` 回复。[具体格式与限制](docs/media.md)。

同一个机器人只运行一套消费者。如果收到“另一连接已接管”的通知，这套桥会断开并停止抢连；处理重复实例后再由运维重启。安装和原 dot 订阅步骤见[配置与使用](docs/configuration.md)。

可以让 dot 把收到的图片或文件直接发回原私聊，桥会按附件编号读取，不需要来回传递很长的编码文本。企业微信提供的语音转写仍是文字，不能据此回发原始录音。

TXT、Markdown、JSON、CSV 等文本附件会提供可读的文字摘录，支持 UTF-8 和带标记的 UTF-16；过长时明确标记为截断，原文件仍可读取。PDF／Office 摘录复用受保护的 Linux 处理环境，原件继续保留。

长附件可用 `get_wecom_attachment` 续读。文本按 `text_offset` 读取，PDF 按页、Office 按 XML 部件读取。企微入站语音使用平台提供的识别文字。保留原 `message_id` 和 `attachment_index`，将返回的 `next` 中的全部字段传给下一次调用。遇到授权过期或没有 `next` 时停止。

运行主机可使用持续开机的 Linux 或 Windows 电脑，Linux 支持 systemd。macOS 尚未验证，欢迎试用并反馈。

## 定时消息

新增主动文字和固定提醒：目标只允许已绑定的本人私聊，主动发送默认关闭。管理员批准后可设置 `DOT_BRIDGE_OUTBOUND=owner-text`；原 dot 通过发送、保存提醒、查询、修改和取消工具管理，不需要重建事件订阅。每条最多 2,000 字符，重复提醒需有结束日期。

详见[定时消息使用指南](https://github.com/Arcueid77/dot-bridge/blob/main/docs/scheduled-messages.md)。

## 选项、文件和提醒管理

支持用编号文字回复一组选项，直接回复编号即可继续对话。生成的图片、音频或文件可由具备程序文件读取能力的原 dot 分块上传，经大小与 SHA-256 校验后作为原消息的最终回复。单文件上限 5 MiB，仍需满足本渠道支持的媒体类型与格式。

固定文字提醒支持工作日、固定间隔、暂停、恢复和发送历史。先核对 `check_wecom_outbound` 的开关，再按提醒编号与当前版本操作。暂停期间的旧时间点在恢复时跳过。


## 长任务、连续消息与语音

长任务开始时，dot 可调用任务工具取得编号、被动回复截止时间及剩余秒数，再保存完整结果。本人在原私聊发送 `/tasks` 查看编号，用 `/result 编号` 读取已保存的文字。结果按原消息保留期清除。发送结果不明时保留 uncertain，已完成的回复沿用原记录。

受保护交互配置支持 `queue`，例如 `{"mode":"batch","window_ms":750,"max_messages":5}`。`mode` 可选 `independent`、`serial`、`batch`，默认 independent。合并保留每条来源，并以最后一条为回复锚点。附件、引用、已开始处理的来源各自处理，会话与成员范围沿用原隔离规则。

Linux 管理员可安装本地 eSpeak NG 和受保护音频环境，配置 `DOT_BRIDGE_SPEECH_SYNTHESIS=local-espeak`、`DOT_BRIDGE_SPEECH_VOICE=zh`。原 dot 使用 `check_wecom_speech` 和 `reply_wecom_speech`，单次最多 2000 字符、120 秒。完整文字同时保存在任务记录里。

平台明确拒绝的一次性主动发送，可在本人确认后通过 `retry_wecom_outbound` 重试同一编号和当前版本。主动发送开关继续按渠道配置，重复提醒保持原来的编辑和恢复流程。原 dot 任务的停止、重置和审批通过原平台管理。

## 群规则与原生回复流

`DOT_BRIDGE_INTERACTION_POLICY_FILE` 可配置指定群的成员和触发规则，字段与共享渠道一致。智能机器人长连接仅处理平台实际投递的群消息，群内接收范围由企业微信配置决定。需要原 dot 的唯一 `conversation=configured` 订阅。会话和成员上下文按规则隔离。

开始处理时可显示原生回复流提示，真实生成内容继续更新同一条流，完成或取消时结束。媒体回复会先结束处理提示，再回一个最终附件。语音合成结果作为 WAV 文件交付。
