# 私信

每角色一个日常会话，按账号隔离消息、等待、错误、未读和草稿。旁聊可接续复杂任务，只交接获准摘要。故事草稿不建聊，开启才建，摘要确认才回写。旁聊和故事管理均留在聊天界面之外。

## UI 细节

手机和桌面均按文字构建。03-dm 与 03-dm-thread 是旧占位帧，新交互【未实测】。

1. 「私信」列表只列会话。圆头像约 52px、名字、轨迹状态、末条摘要、时间与真实未读数。零时隐藏角标。底栏和桌面侧栏私信项显示未读总数。
2. 点角色用干净的聊天对话框替换列表。顶部仅返回、头像、名字，中间仅可滚动的消息气泡（本人右、角色左）及必要状态，底部固定输入框和发送键，避让键盘与底栏。桌面中栏约 470px【约数】。不放说明段、试点占位、任务面板、故事、旁聊、设置或定妆照入口。
3. Enter 发送，Shift+Enter 换行，输入法组词中不提交。空白不发。提交失败保留文本，排队确认只清本次提交内容。失败气泡旁可重试。
4. 按 sync.md 增量合并。原本贴底才跟随新消息，向上读历史时保持锚点和未读提示，返回列表恢复位置。

## 排队、中继与未读

getorcreatethread → sendmessage（同次提交复用 requestId）→ 显示「排队中·未送达」→ 中继 listpending 领取 → recordmessageresult 写真实结果 → listmessages 取回完整回复。禁止本地模拟回复或按时间改送达。失败走 retrymessage，复用原消息。详见 ACTIONS.md。

listthreads 取摘要，只有角色入站消息计未读。当前会话前台可见且消息已展示才用 markthreadread 确认看到的序号。后台、切换角色、仅拉列表或读铃铛通知都不清未读。主动私信进入同一会话，沿用相同规则。

## 私信带图拍照流程（2026-12-29，现行）
回复带自拍/日常照必须走 shootingInstruction(channel=dm) 九项全流程（第0项双档：拍照读 photoLewdness 定衣服姿势表情尺度、配文语气读 chatLewdness）（锚点基底锁人、词库高过率、资源真选强校验 browseResources+assemblePrompt 且 resourceSelection 齐全 matchesImage 占位不算、身材厘米+罩杯双写、放大自查收档判不合格、被拦换说法逐档降发图尺度100→75→50→25→0退档保发 degradeSteps 记录 retries<=30、近5条她发出的消息文案查重、证据回写），recordmessageresult 带 mediaId+shootingEvidence 存 message.shootingEvidence；主动私信带图经 recordproactiveresult 可选 mediaId+证据落消息。纯文字回复不强行带图、不受影响。证据白名单清洗、verified 服务端判定；身材数字不入伴侣空间。
私信语气（含纯文字回复与带图配文）按她的聊天淫乱度 chatLewdness 五档（清纯日常/轻微性感/媚惑勾人默认/淫乱放荡/极限淫乱，见 frequency.md 双淫乱度节；旧单值 lewdness 同值迁移双档）：派发指令与 getdmcontext/listpendingdm 上下文带 chatLewdness/lewdToneGuide，带图另带 photoLewdness/lewdShootingGuide（拍照只读发图档、被拦退档保发不改聊天档语气），高档不擅自降档装清纯、低档不超档，仍她本人人设口吻不OOC。

## 主动找你强制技能与证据门槛（2026-12-30，现行）
私信发图/主动私信带图执行前必须先读 companion_proactive 技能与专业生图；纯文字不受影响。

退档口径（统一，2026-12-30 现行）：被拦先判输入拦截还是出图拦截，按词库换说法、单变量真试生成；每次尝试如实计入 `retries` 并当次记词库试次。当前发图档内换说法仍不行，才逐档降发图尺度 100→75→50→25→0（起始档以下依次退），每退一档必须在该档真试生成，聊天档文案语气不变；某档成功即按该档发送保发、不宣称达到原档，最低档仍失败才回写失败。`degradeSteps` 按顺序记每次真退到的档（如 [75,50]，未退档 []），且必须与 `retries` 对齐：退档链非空则 retries>=len(degradeSteps)，retries=0 时 degradeSteps 必须为 []，degradeSteps 严格递减且均低于目标 photoLewdness；禁止预判降档（未真试就降）、禁止 retries 记 0 却写退档链。全部额外重试上限 30。身材收档/缩水判不合格不走退档保发：在同档换服装/构图重试身材量感，不许降档凑数发送。

证据门槛（缺一打回，2026-12-30 现行，覆盖此前「自发带图无证据标未核验照发」对新主动带图的处理）：主动动态/主动私信带图/私信发图/新拍素材回写时，`shootingEvidence` 必须同时齐全——①组装回执 `resourceSelection.assemblyId` 非空（工作台 assemblePrompt 真组装返回的回执标识）；②资源引用两类真标题：`resourceRefs` 同时含 pose 与 costume 真选条目（真标题、非占位/泛称），`resourceSelection.pose/costume` 与之对应且 `matchesImage=true`（引用与成图一致）；③词库试次记录 `lexiconTrial={recorded:true,projectId,candidateId,trialId}`（本次生成/被拦已当次记入工作台词库，id 以工作台回执为准）；④`retries` 与 `degradeSteps` 对齐（见退档口径）；⑤自查四项 `selfCheck` 全 true（含身材量感 bodyVolumeOk）且 `anchorLocked=true`、文案查重 `captionDedup.checkedAgainst>=1`。任一缺失/占位/不对齐，服务端拒绝本次发帖/发图回写并返回缺项原因（不建帖、不落带图消息、不标 job 成功），执行者补齐证据或重做后再交，不拿缩水图/旧图冒充合格。verified 仍服务端判定，齐全才 true。旧帖/旧消息不回填不追溯；本人代发/manual、纯文字私信不受门槛影响。
