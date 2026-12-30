# 主动找你（原统一频率，已改版）
设置内面板，bawan 式，深色适配（底#0c0d10/卡#16181e/强调#c4adff）：归入设置该角色整组（设置一级常显、按角色整组+全局项），从角色组进入即锁定该角色、标题常显角色名，不再单独角色选择器；每角色独立档位。黏人滑杆+五档胶囊：安安静静10·约每天1次/轻轻惦记30·约每4小时1次/经常想你55·约每2小时1次/很想你80·约1小时1次/黏着主人100·1小时3次，间隔随机。主动联系开关、时段整点下拉可跨午夜、发语音/发自拍/分享日常/亲昵撒娇四开关、特别嘱咐输入+记下嘱咐、随渠道变化的立即触发按钮。默认全关、轻轻惦记、08:00–23:00，真实保存服务端（getproactive/updateproactive）。每10分钟定时 companion-proactive-check 调 runproactivecheck 到点按渠道发动态或主动私信，结果 recordproactiveresult 写回；语音未接通如实标注。界面不展示已停用的收藏同步开关（服务端守门保留）。

## 渠道与主动私信

在每角色「主动找你」内选择「动态」或「私信」，另设「主动私信」开关，默认关。用 updateproactive 保存 channel 与 proactiveDmEnabled，重进从 getproactive 回显。立即按钮随渠道显示「让她现在发一条动态」或「让她现在发一条私信」。私信开关关时禁用主动发私信并说明原因，保留普通聊天回复。

定时与手动 requestproactivenow 共用服务端校验，执行前复查角色、主动总开关、渠道、私信开关、时段、静默、忙碌、冷却和额度。跳过显示原因。私信成功写入该角色原会话并更新未读，失败不转动态，不同时发两处。

## 主动带图拍照流程（2026-12-29，现行）
主动 post 派发接 shootingInstruction(channel=post) 九项（第0项双档：拍照读 photoLewdness、文案读 chatLewdness）（锚点基底锁人贴人设轨迹 postPreference、词库高过率、资源真选强校验 browseResources+assemblePrompt 且 resourceSelection 齐全 matchesImage、身材双写不缩水、放大自查、被拦换说法逐档降尺度100→75→50→25→0退档保发 degradeSteps 记录 retries<=30、近5条文案查重、证据回写），relayimage→createpost(initiation=character)，createpost 与 recordproactiveresult 带同一份 shootingEvidence；dm 渠道 selfie 允许且决定带图时同走全流程（relayimage/registermedia purpose=dm 后 recordproactiveresult 回写 mediaId+证据），纯文字不强行带图。verified 服务端判定，无证据自发带图标未核验；身材数字不入伴侣空间。

## 每角色双淫乱度：发图档与聊天档（2026-12-30，现行，覆盖旧单滑杆）
设置「主动找你」面板内、黏人滑杆下设两条独立滑杆+五档胶囊，每角色独立存：发图淫乱度 `account.proactive.photoLewdness` 与聊天淫乱度 `account.proactive.chatLewdness`（均 0-100、滑杆取最近档语义、默认中间档 50）。五档定义两档共用：清纯日常0（日常穿搭、自然姿势表情、文案清爽、主动分享生活）/ 轻微性感25（轻度露肤、姿势带小心机、文案暧昧暗示、主动撩一句）/ 媚惑勾人50默认（性感穿搭、姿势表情明显勾人、文案直白撩人、主动发自拍勾引）/ 淫乱放荡75（大尺度服装内衣镂空透视窄带丁字裤、姿势淫荡、表情喘息迷离、文案露骨、主动索欢式挑逗）/ 极限淫乱100（衣服极少三点式圆点贴掀开露出，她会自己做自慰、露出等行为拍下来发主人，文案极露骨主动汇报勾主人）。旧值迁移：只有旧单值 `account.proactive.lewdness` 时，photoLewdness 与 chatLewdness 同值迁入（旧值缺失则双双 50）；某一新字段已存在时保留该新值、另一字段以旧值（或 50）补齐；迁移幂等、重复读不覆盖已分别调过的双档。兼容：getproactive 回 photoLewdness/chatLewdness 及各自 Label/Desc，并回旧字段 lewdness=photoLewdness 供旧客户端；updateproactive 分别保存双档，只传旧 lewdness 时双档同值写入。分工铁律：拍照读发图档——shootingInstruction 第0项以 photoLewdness 定衣服/姿势/表情/主动行为尺度，资源库挑姿势服装与词库选说法同按发图档；语气文案读聊天档——私信语气（含纯文字回复）、动态 caption 与私信配文按 chatLewdness 定措辞露骨度，派发与 getdmcontext/listpendingdm 上下文带 chatLewdness/lewdToneGuide（发图另带 photoLewdness/lewdShootingGuide）。两档互不串档：发图高聊天低时图按高档、文案按低档，反之亦然；高档不许擅自收档变保守（未被拦时比档位保守=收档判不合格重试，唯一例外是下条被拦逐档降尺度退档保发且如实记录），低档不许超档加骚；只定尺度不改主动频率与可见范围。黏人管频率、双淫乱管尺度。仍角色卡锚点+基底锁人、不 OOC、身材厘米+罩杯双写不缩水、专业自查——淫乱的是她本人按人设的表达方式，不是换人。

被拦换说法重试、逐档降尺度退档保发（2026-12-30，现行）：带图生成被拦（或因尺度反复不合格）时不放弃、不拿旧图/保守图冒充，先按词库换说法、单变量调整重试，同时发图尺度沿五档逐档下降——100→75→50→25→0（起始档以下依次退，如起始 75 则 75→50→25→0），每退一档只降衣服/姿势/表情/行为尺度，聊天档文案语气不变；在某一退档成功出图即按该档发送（退档保发优先于不出图），不得因未达原档就整条不发，也不得宣称达到了原档。退到 0 仍被拦时在 0 档继续换说法重试。全部重试（被拦/不合格的额外尝试）合计上限 30 次，shootingEvidence.retries 如实记实际重试数（服务端夹 0-30）；shootingEvidence.degradeSteps 按顺序记每次退到的发图档（如 [75,50]，未退档为 []），并记目标 photoLewdness/chatLewdness，实际生效发图档=degradeSteps 末值（无退档即 photoLewdness）。30 次仍全失败才如实回写 error 说明卡在哪，不发缩水图冒充、不转渠道冒充。

## 主动找你强制技能与证据门槛（2026-12-30，现行）
主动 post/dm 派发前执行者必须先读 companion_proactive 技能与专业生图，没读不派发/生图/回写。

退档口径（统一，2026-12-30 现行）：被拦先判输入拦截还是出图拦截，按词库换说法、单变量真试生成；每次尝试如实计入 `retries` 并当次记词库试次。当前发图档内换说法仍不行，才逐档降发图尺度 100→75→50→25→0（起始档以下依次退），每退一档必须在该档真试生成，聊天档文案语气不变；某档成功即按该档发送保发、不宣称达到原档，最低档仍失败才回写失败。`degradeSteps` 按顺序记每次真退到的档（如 [75,50]，未退档 []），且必须与 `retries` 对齐：退档链非空则 retries>=len(degradeSteps)，retries=0 时 degradeSteps 必须为 []，degradeSteps 严格递减且均低于目标 photoLewdness；禁止预判降档（未真试就降）、禁止 retries 记 0 却写退档链。全部额外重试上限 30。身材收档/缩水判不合格不走退档保发：在同档换服装/构图重试身材量感，不许降档凑数发送。

证据门槛（缺一打回，2026-12-30 现行，覆盖此前「自发带图无证据标未核验照发」对新主动带图的处理）：主动动态/主动私信带图/私信发图/新拍素材回写时，`shootingEvidence` 必须同时齐全——①组装回执 `resourceSelection.assemblyId` 非空（工作台 assemblePrompt 真组装返回的回执标识）；②资源引用两类真标题：`resourceRefs` 同时含 pose 与 costume 真选条目（真标题、非占位/泛称），`resourceSelection.pose/costume` 与之对应且 `matchesImage=true`（引用与成图一致）；③词库试次记录 `lexiconTrial={recorded:true,projectId,candidateId,trialId}`（本次生成/被拦已当次记入工作台词库，id 以工作台回执为准）；④`retries` 与 `degradeSteps` 对齐（见退档口径）；⑤自查四项 `selfCheck` 全 true（含身材量感 bodyVolumeOk）且 `anchorLocked=true`、文案查重 `captionDedup.checkedAgainst>=1`。任一缺失/占位/不对齐，服务端拒绝本次发帖/发图回写并返回缺项原因（不建帖、不落带图消息、不标 job 成功），执行者补齐证据或重做后再交，不拿缩水图/旧图冒充合格。verified 仍服务端判定，齐全才 true。旧帖/旧消息不回填不追溯；本人代发/manual、纯文字私信不受门槛影响。
