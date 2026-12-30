# 同步中继
与工作台无直读，助手中继：applycardsync按characterId建号更新归档（白名单字段，身材骨架口令路径不同步）；relayimage串行中继图片本体校验sha256幂等可设头像；listpending领任务completejob回执retryjob重试；requestsync/requestphoto/requestwriteback只落任务。守门hook `companion-relay-gate` 每分钟查变化没活静默，有活唤醒处理，铁律不自动建帖。界面显示上次同步时间。

动态角色自发、收藏不自动同步动态（2026-12-29 用户定）：同步只保留角色账号/人设核心等白名单字段；新收藏入图册不触发建帖、不自动搬成动态。图册是制作成果库，收藏图仅作候选素材；角色自己发起、自己拍发动态，文案按人设带生活场景，挑候选图发也要重新包装。现有动态保留不动。relayimage 只中继角色已决定发布/设头像等明确需要的图片本体。旁聊代发动态带 publishRequestId/sourceKey 去重键，重复触发只落一条返回原 postId；取消本人发布，本人账号不建帖。

## 私信中继

守门检查覆盖排队消息，页面关闭也可处理。listpending 领取后仅用该角色的人设、最近对话、私有记忆和轨迹生成回复。同会话串行，跨会话限并发。先 recordmessageresult 持久化，再 completejob。回写超时按原任务核对并幂等重放，禁止另发一条。失败如实返回，禁止私信转动态。

## 全空间增量更新

1. 所有页面共用一个 getstate 轮询器，首屏建立七切片版本基线并按需读数据。前台定期检查，后台暂停，恢复可见立即补查。请求不重叠，失败保留旧数据并退避重试。
2. 按 ACTIONS.md 比较 accounts、feed、trajectory、messages、memories、settings、notifications。无变化直接返回，不写状态、不失效、不拉详情、不重渲染。只失效变更切片，活跃查询局部拉取，隐藏页标脏待进入再取。写操作也只更新受影响缓存。刷新成功才确认对应版本，失败保留脏标记，丢弃过期响应。
3. 按账号、会话和实体 ID 分缓存。私信变化先核对摘要及会话版本，仅更新受影响的打开线程，包含旧气泡状态。相同内容复用对象引用，稳定 key、回调和选择器，列表行、动态卡、头像、气泡用 memo。禁止给页面挂时间戳 key 或全局 invalidate。
4. 不卸载页面。保留当前角色、分段、滚动锚点、焦点、光标选区、输入法组合、评论与私信草稿及未保存表单。列表头插入按首个可见 ID 和像素偏移补偿，聊天贴底规则见 messages.md。

## 拍照中继与证据（2026-12-29，现行）
requestphoto 真派发：落 job 后 spawn agent（expectsAction=recordphotoresult、dedupeKey=`photo/<jobId>`），指令为共用 shootingInstruction(channel=photo) 九项（第0项双档拍照读 photoLewdness/文案读 chatLewdness、锚点基底锁人、词库高过率、资源真选 browseResources+assemblePrompt 且 resourceSelection 齐全 matchesImage 占位不算、身材厘米+罩杯双写、放大自查、被拦换说法逐档降尺度100→75→50→25→0退档保发 degradeSteps 记录 retries<=30、近5条文案查重、证据回写），不再只落待办；spawn 失败 job 标 failed 如实返回。主动 post/dm 带图同走 shootingInstruction，relayimage 后 createpost/recordproactiveresult 带同一份 shootingEvidence。证据白名单清洗、verified 服务端判定、自发带图无证据标未核验；身材数字只在工作台/提示词，绝不经中继写入伴侣空间任何字段（同步白名单与证据清洗双剥离）。
