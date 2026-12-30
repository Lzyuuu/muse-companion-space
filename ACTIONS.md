# 数据模型与 Actions

基础 Actions 来自原版空间实测清单（2026-12-29 artifact.list_actions），名称小写无空格。复刻时同名实现。

## 数据表（逻辑）
accounts（账号/资料/状态/开关/亲密好友；本人单个我的定妆照/相册头像）、posts（动态/可见范围 visibility 原权限字段保留、展示合并去分档标签/来源/精选/墓碑；取消本人发布、旁聊代发 publishRequestId/sourceKey 去重）、likes、comments、conversations（私信会话，每角色一会话；消息含排队/送达真实状态）、memories（私有/共享/候选/墓碑）、schedules（周模板/日期覆盖）、footprints（足迹）、statuses（当前状态）、voices（声线档案/绑定）、settings（只在「我的」里进入、一级常显、按角色整组+全局项：主动找你/声线/账号开关/规则偏好/静默/声音/备份/同步）、jobs（中继任务/去重键/回执）、images（workId+sha256 图片本体）、sync_log（卡同步映射/上次中继）。

## 基础 Actions（原清单）
| action | 语义 |
|---|---|
| getstate | 空间摘要：账号导航、当前状态、设置摘要、能力状态、上次中继时间 |
| listaccounts / getaccount | 账号列表（按状态过滤）/ 单账号主页资料、可见计数、轨迹状态 |
| updateprofile | 编辑显示名/用户名/简介/头像引用/亲密好友名单（「编辑资料」二级菜单内选相册头像，本人只设单个我的定妆照） |
| setaccountstatus | 账号状态、启用与分项开关（动态/轨迹/互动/主动） |
| listfeed / getpost | 信息流合并展示全部动态按日期倒排（不按可见范围分档/筛选、展示不打分档标签，visibility 字段保留判权限）或账号网格筛精选 / 单条动态与互动摘要 |
| createpost | 发布动态：只代角色/角色自发，取消本人发布（本人账号拒绝建帖）；可见范围三档字段保留（展示去标签）；旁聊代发带 publishRequestId/sourceKey 去重、重复/重试只落一条返回原 postId；角色动态须角色自发（自己发起自己拍，或挑图册候选素材按人设/生活场景重新包装），新收藏不得自动调用建帖 |
| updatepost / deletepost | 编辑文案地点心情可见范围（字段保留）精选 / 删除写墓碑，图册原作不受影响 |
| likepost / listlikes | 点赞取消（本人身份幂等）/ 点赞账号列表 |
| commentpost / listcomments | 评论（评角色动态生成必回待办不伪造回复）/ 评论时间正序 |
| collectpost | 收藏动态回图册（落中继任务） |
| importseeds | 历史动态迁移专用（仅补录/迁移现有动态，dryRun 校验、缺日期待补、墓碑不复活）；禁止用于新收藏自动建帖/搬运，收藏不自动同步动态 |
| listconversations | 私信会话列表（每角色一会话，点开进聊天对话界面） |
| listfootprints / updatestatus | 轨迹足迹时间线 / 手动记录当前状态 |
| getschedule / saveschedule | 生效日程（日期覆盖优先）/ 保存模板或覆盖校验不重叠 |
| advancetrajectory | 按日程推进轨迹（自动受统一开关约束） |
| rewriteaday | 邀约改写今天后续日程，生成共同回忆候选 |
| runcompanioncheck | 手动检查：按开关推进轨迹生成待办，不派私信 |
| listmemories / addmemory | 记忆列表（私有/共享/候选）/ 新增记忆或候选 |
| reviewmemory / updatememory / deletememory | 确认拒绝候选 / 修订回待确认 / 删除写墓碑 |
| getvoicestate / addvoice | 声线档案与绑定 / 新增声线档案只记不合成 |
| updatevoice / deletevoice / setcurrentvoice | 更新元数据 / 停用解绑 / 绑定当前声线（只能选自己的） |
| getsettings / savesettings | 读设置 / 保存：设置只在「我的」里进入、一级常显、按角色整组（主动找你/声线/账号开关/规则偏好）+全局项（声音/静默默认/备份/同步），未接通项不能冒充启用 |
| exportdata / importdata | 导出备份 JSON（不含密钥母卡原文）/ 导入先预检墓碑优先恢复后自动开关全关 |
| getpanel | 备份面板只读：设置/备份记录/操作记录 |
| runbackupnow / syncnow | 立即备份/同步核对：落任务由助手执行，不伪造结果 |
| setautobackup / updateschedule | 开关每晚自动备份 / 改时间保留天数，改后读回实际状态核对 |
| addmanualrecord / updatebackupnote / deleterecord / trashbackup | 补录记录 / 改备注 / 删记录（不删文件）/ 清理这份（删除前问用户） |
| renamebackup / recordrenameresult | 备份改名：面板标题与 Drive 文件夹一起改，派活按文件夹 id 改名；回调写回真实结果，失败标红不假装，同名保存不派活 |
| recordbackupresult / recordsyncresult / recordcontrolresult / recordtrashresult | agent 回调写回备份/同步/控制/清理真实结果，更新同一轮 pending |
| seedinitialdata | 首次写入已核实备份现状，已有数据不动 |
| applycardsync | 中继写入卡同步：建号/更新/归档按 characterId 映射 |
| relayimage | 中继图片本体 workId+sha256+base64，校验哈希幂等，可选设头像，须串行 |
| listpending / completejob / retryjob | 待处理中继任务 / 回执完成 / 失败重试原去重键排队 |
| requestsync | 请求中继同步角色卡（只落任务） |
| requestphoto / recordphotoresult | 请求新拍落任务不发空动态 / 回填新拍结果或错误 |
| requestwriteback | 请求成长记忆回写母卡（确认后才写） |

## 中继约定
跨空间无直读：助手读工作台→调 applycardsync 同步角色账号/人设核心、按明确需要调 relayimage 写伴侣空间；反向任务经 listpending 领取、completejob 回执。relayimage 必须串行，哈希不符拒绝。守门 hook `companion-relay-gate` 每分钟查变化，没活静默，有活唤醒处理，铁律不自动建帖：动态角色自发、收藏不自动同步动态，图册是制作成果库、收藏图仅作候选素材、挑图发也要重新包装，现有动态保留不动。

主动找你 actions：getproactive（读单/全部角色黏人档位/双淫乱度 photoLewdness 发图档与 chatLewdness 聊天档五档及各自 Label/Desc、旧 lewdness=photoLewdness 兼容回值与 due；旧单值 lewdness 首次读时同值迁移双档、缺失双双50、迁移幂等不覆盖已分调双档）、updateproactive（保存黏人档位/双淫乱度 photoLewdness+chatLewdness 各 0-100 五档默认50、只传旧 lewdness 时双档同值写入/开关/时段/四开关/嘱咐）、requestproactivenow（手动或定时触发一次）、recordproactiveresult（执行结果回调）、runproactivecheck（定时检查到点触发）。

## C1-C13 新增 actions（2026-12-29，含既有共 122 个）
| 范围 | actions |
|---|---|
| C1 衣橱 | listoutfits / saveoutfit / archiveoutfit / markpraised / togglefavoriteoutfit / setcurrentoutfit |
| C2 场景 | listscenes / findscene / savesceneversion / archivescene |
| C3 事件 | commitlifeevent / geteventsnapshot |
| C4 回忆媒体 | savememory2 / listmemories2 / removememory / registermedia / listmedia / removemedia（createpost publishRequestId/sourceKey 去重含旁聊代发、取消本人发布、敏感默认仅你、visibility 字段保留展示去标签、未中继图拒绝、私信禁转） |
| C5 私信 | getorcreatethread / listthreads / listmessages / sendmessage / recordmessageresult / retrymessage / opensidechat / pilotstats（对话界面底部固定输入框回车发送走 sendmessage 排队，气泡状态如实标「排队中·未送达」，recordmessageresult 回写后才更新状态，不冒充送达） |
| C6 故事 | liststories / savestory / launchstory / pausestory / resumestory / endstory / confirmstorysummary / deletestory |
| C7 规则 | listrules / previewrules / applyrules / togglerule / undorule |
| C8 偏好 | geteffectivepreferences / savepreferences / resetpreferenceoverride |
| C9 声线 | previewvoice / bindvoice / playmessagevoice / recordvoiceaudio |
| C10 主动 | 沿用 getproactive/updateproactive/requestproactivenow/recordproactiveresult/runproactivecheck，增 channel/busyUntil/冷却/日额度校验 |
| C11 回执 | upsertreceipt / listreceipts / markreceiptread |
| C12 同步 | getsyncmaintenance / recordsyncmaintenance（applycardsync 剥禁传字段、旧版本跳过） |
| C13 备份 | getbackupmanifest / restorerehearsal / getlifedata（exportdata/importdata 覆盖生活层） |

## 私信与状态增量契约

以下新增字段和 markthreadread 为复刻约定，未计入原版实测清单。

- sendmessage(threadId, requestId, text) 校验归属，按用户、会话与 requestId 幂等，事务写入用户消息和中继任务，返回 messageId、queued。listpending 按会话顺序独占领取，绑定角色、threadId、messageId 与尝试号。
- recordmessageresult 校验任务绑定和尝试号。成功须有完整回复，同一事务把原消息改为 delivered、追加唯一 replyTo=messageId 的角色消息、更新摘要和未读。失败写 failed 与原因，retrymessage 沿用原 messageId 并递增尝试号。重复成功返回原回复，迟到失败不覆盖成功。completejob 仅确认任务，不能代替消息回写。
- listthreads / listconversations 返回 threadId、末条摘要、时间、unreadCount。listmessages(threadId, afterSeq) 按会话序号增量取新消息，另按 messageId 合并旧消息状态变化（可重取受影响页）。markthreadread(threadId, throughSeq) 校验归属和序号，已读游标只前进，返回该线程与全局未读数。仅统计游标后的角色消息，清读不表示对方已读。
- getproactive / updateproactive 按角色读写 channel（post 或 dm）和 proactiveDmEnabled（默认 false）。runproactivecheck 与 requestproactivenow 按 prompts/frequency.md 校验。按角色、事件、日期去重，dm 只追加角色消息，不触发自动回复。recordproactiveresult 校验实际落库凭据，dm 用 threadId/messageId，post 用 postId。无凭据不记成功。

### getstate 七切片

轻量轮询返回 versions 和私信未读总数。每个切片用单调版本号，按用户权限隔离。业务提交时只推进实际变化的版本，覆盖编辑、删除、回调与导入。轮询时间、空检查、重复回执和相同值保存不推进版本。

| 键 | 数据与失效范围 |
|---|---|
| accounts | 账号、头像、资料与归档 |
| feed | 动态、赞评、精选及主页动态网格 |
| trajectory | 日程、足迹、当前状态与今日轨迹 |
| messages | 会话摘要、消息状态、回复和私信未读 |
| memories | 回忆、候选、故事与关联媒体 |
| settings | 角色与全局设置、渠道、声线、规则和偏好 |
| notifications | 铃铛通知、任务回执、同步与备份面板 |

共享视图订阅各自依赖。私信已读只改 messages，改头像只改 accounts，发动态且生成通知才同时改 feed 和 notifications。关联媒体更新也推进实际引用内容发生变化的切片。客户端流程见 prompts/sync.md。

## 伴侣拍照证据与派发契约（2026-12-29，现行）

共用拼装 `shootingInstruction(...)`（入参 displayName/characterId/channel=post|dm|photo/jobId/intent/postPreference/轨迹摘要/selfie 开关/photoLewdness 发图淫乱度/chatLewdness 聊天淫乱度/回写 action 与必传参数）供 triggerProactive、requestphoto、spawnDmReply 三派发点共用。指令九项：⓪双档定尺度（拍照读 photoLewdness 定衣服姿势表情主动行为尺度、资源与词库选型同按发图档；语气文案读 chatLewdness；五档清纯日常0/轻微性感25/媚惑勾人50默认/淫乱放荡75/极限淫乱100含自慰露出类行为拍摄；旧单值 lewdness 同值迁移双档；高档未被拦不收档、低档不超档，只定尺度不改频率可见范围）；①读工作台角色卡锚点+她自己的当前基底锁人、不 OOC、贴人设/轨迹/postPreference；②searchCandidates 查高过率说法（样本>=3 优先，pending 待测不下结论，生成/被拦记账词库）；③资源真选强校验：真调 browseResources/listResources 挑姿势服装、真调 assemblePrompt（mode=character-card、ownCharacterId 注入锚点基底，pose/costume 槽带 externalKey/resourceId），记 resourceRefs 与 resourceSelection{browsed,assembled,pose,costume,matchesImage}，两槽真选且与 resourceRefs 对应、出图核对所选姿势服装确实体现才 matchesImage=true，占位（空/null/"..."/placeholder/待选/未选/TBD 或未真调两工具）不算齐全；④身材厘米数字+罩杯字母双写不缩水，数值以工作台锚点为准，身材数字不入伴侣空间任何字段/回写；⑤放大自查手脚关节透视/脸发锁人/身材量感/所选资源对图，收档缩水或资源对不上判不合格；⑥被拦换说法重试、发图尺度逐档降 100→75→50→25→0 退档保发（起始档以下依次退、0 档继续换说法，成功即按退档发送、文案仍按聊天档，degradeSteps 顺序记退到的档，全部额外重试上限 30 次，30 次全失败才回写 error 不冒充原档）；⑦近 5 条动态（私信近 5 条她发出的消息）文案查重去模板化、撞了重写；⑧回写 shootingEvidence，anchorLocked 如实填。

| action | 拍照增量契约 |
|---|---|
| requestphoto | 真派发：落 job 后 spawn agent（expectsAction=recordphotoresult，dedupeKey=`photo/<jobId>`，指令 shootingInstruction channel=photo），不再只落待办；保留 selfieDisabled/archived 校验与 intent/snapshot/purpose，payload 增 characterId；spawn 失败 job 标 failed 并返回错误 |
| recordphotoresult | 接受并清洗 shootingEvidence，存 job.payload.shootingEvidence 并在返回带出；失败回写 error；createpost 引用该图时原样转交同一份证据 |
| createpost | 接受 shootingEvidence 清洗后存 post.shootingEvidence；角色自发带图无证据/verified=false 存未核验标记 `{verified:false, unverifiedReason}`，本人代发/manual 无证据存 null；eventSnapshot 非空（事件 snapshot+lifeSnapshot 合并补缺，无事件现场组装，仍全空写 capturedAt/source/mood/activity/place 兜底，永不 null 永不全空）；服务端文案查重兜底（近 5 条 caption 归一化 bigram Jaccard>=0.6 记 similarToPostId 覆盖传入值，只标记不拒绝） |
| recordmessageresult | 带 mediaId 时接受清洗 shootingEvidence 存 message.shootingEvidence；无图纯文字忽略该字段 |
| recordproactiveresult | dm 新增可选 mediaId+shootingEvidence 落消息（不传 mediaId 仍 null、纯文字兼容）；post 接受 shootingEvidence 存 job.payload 作回执凭据，须与 createpost 同一份 |
| requestproactivenow / runproactivecheck | post 接 shootingInstruction(channel=post) 后 relayimage→createpost(initiation=character)；dm 带图（selfie 允许时）同走全流程 relayimage/registermedia(purpose=dm) 回写，纯文字不强行带图 |

shootingEvidence 白名单结构（sanitizeShootingEvidence：先 stripForbidden+MEDIA_FORBIDDEN_KEYS，再白名单重建，未知键丢弃、字符串截断、retries 夹 0-30、degradeSteps 只收 0/25/50/75/100 递减档值最多4步、photoLewdness/chatLewdness 夹 0-100、resourceRefs<=8、resourceSelection 白名单重建且占位清洗为不齐全）：
```json
{"anchorLocked":true,"anchorRef":{"characterId":3,"masterVersion":12,"baseWorkId":60},"photoLewdness":100,"chatLewdness":50,"degradeSteps":[75,50],"resourceRefs":[{"kind":"pose","externalKey":"pose-real-key","resourceId":null,"title":"真选姿势名"},{"kind":"costume","externalKey":"costume-real-key","resourceId":123,"title":"真选服装名"}],"resourceSelection":{"browsed":true,"assembled":true,"pose":{"externalKey":"pose-real-key","resourceId":null,"title":"真选姿势名"},"costume":{"externalKey":"costume-real-key","resourceId":123,"title":"真选服装名"},"matchesImage":true},"selfCheck":{"handsFeetOk":true,"perspectiveOk":true,"identityOk":true,"bodyVolumeOk":true,"note":"一句话自查结论"},"retries":2,"captionDedup":{"checkedAgainst":5,"similarToPostId":null,"rewritten":true},"verified":true}
```
只存布尔/引用 id/计数/短注；anchorRef 只许 characterId/masterVersion/baseWorkId；身材数字/骨架/口令/路径/提示词原文一律剥离不入伴侣空间。verified 服务端判定不信任传入：anchorLocked=true 且 selfCheck 四项全 true 且 resourceRefs 非空且 captionDedup.checkedAgainst>=1 且 resourceSelection 齐全（browsed/assembled 均 true、pose/costume 两槽真选并与 resourceRefs 对应、占位不算）且 matchesImage=true 才 true；缺失/占位/未对图 verified=false 并注明原因，退档保发本身不判未核验（degradeSteps 如实保留）。实际生效发图档=degradeSteps 末值或 photoLewdness。旧帖/旧消息缺字段不补造 verified。相关 action description 同步写明全流程派发、证据结构、verified 判定、未核验标记、身材数字不入伴侣空间；不新增不改名不删 action。
