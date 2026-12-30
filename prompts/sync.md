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

## 主动找你强制技能与证据门槛（2026-12-30，现行）
中继领取主动任务后先读 companion_proactive 技能再执行；证据不齐回写被拒、零写入，补齐或重做后再交。

退档口径（统一，2026-12-30 现行）：被拦先判输入拦截还是出图拦截，按词库换说法、单变量真试生成；每次尝试如实计入 `retries` 并当次记词库试次。当前发图档内换说法仍不行，才逐档降发图尺度 100→75→50→25→0（起始档以下依次退），每退一档必须在该档真试生成，聊天档文案语气不变；某档成功即按该档发送保发、不宣称达到原档，最低档仍失败才回写失败。`degradeSteps` 按顺序记每次真退到的档（如 [75,50]，未退档 []），且必须与 `retries` 对齐：退档链非空则 retries>=len(degradeSteps)，retries=0 时 degradeSteps 必须为 []，degradeSteps 严格递减且均低于目标 photoLewdness；禁止预判降档（未真试就降）、禁止 retries 记 0 却写退档链。全部额外重试上限 30。身材收档/缩水判不合格不走退档保发：在同档换服装/构图重试身材量感，不许降档凑数发送。

证据门槛（缺一打回，2026-12-30 现行，覆盖此前「自发带图无证据标未核验照发」对新主动带图的处理）：主动动态/主动私信带图/私信发图/新拍素材回写时，`shootingEvidence` 必须同时齐全——①组装回执 `resourceSelection.assemblyId` 非空（工作台 assemblePrompt 真组装返回的回执标识）；②资源引用两类真标题：`resourceRefs` 同时含 pose 与 costume 真选条目（真标题、非占位/泛称），`resourceSelection.pose/costume` 与之对应且 `matchesImage=true`（引用与成图一致）；③词库试次记录 `lexiconTrial={recorded:true,projectId,candidateId,trialId}`（本次生成/被拦已当次记入工作台词库，id 以工作台回执为准）；④`retries` 与 `degradeSteps` 对齐（见退档口径）；⑤自查四项 `selfCheck` 全 true（含身材量感 bodyVolumeOk）且 `anchorLocked=true`、文案查重 `captionDedup.checkedAgainst>=1`。任一缺失/占位/不对齐，服务端拒绝本次发帖/发图回写并返回缺项原因（不建帖、不落带图消息、不标 job 成功），执行者补齐证据或重做后再交，不拿缩水图/旧图冒充合格。verified 仍服务端判定，齐全才 true。旧帖/旧消息不回填不追溯；本人代发/manual、纯文字私信不受门槛影响。
