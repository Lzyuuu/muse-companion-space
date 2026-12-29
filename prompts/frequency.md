# 主动找你（原统一频率，已改版）
设置内面板，bawan 式，深色适配（底#0c0d10/卡#16181e/强调#c4adff）：归入设置该角色整组（设置一级常显、按角色整组+全局项），从角色组进入即锁定该角色、标题常显角色名，不再单独角色选择器；每角色独立档位。黏人滑杆+五档胶囊：安安静静10·约每天1次/轻轻惦记30·约每4小时1次/经常想你55·约每2小时1次/很想你80·约1小时1次/黏着主人100·1小时3次，间隔随机。主动联系开关、时段整点下拉可跨午夜、发语音/发自拍/分享日常/亲昵撒娇四开关、特别嘱咐输入+记下嘱咐、随渠道变化的立即触发按钮。默认全关、轻轻惦记、08:00–23:00，真实保存服务端（getproactive/updateproactive）。每10分钟定时 companion-proactive-check 调 runproactivecheck 到点按渠道发动态或主动私信，结果 recordproactiveresult 写回；语音未接通如实标注。界面不展示已停用的收藏同步开关（服务端守门保留）。

## 渠道与主动私信

在每角色「主动找你」内选择「动态」或「私信」，另设「主动私信」开关，默认关。用 updateproactive 保存 channel 与 proactiveDmEnabled，重进从 getproactive 回显。立即按钮随渠道显示「让她现在发一条动态」或「让她现在发一条私信」。私信开关关时禁用主动发私信并说明原因，保留普通聊天回复。

定时与手动 requestproactivenow 共用服务端校验，执行前复查角色、主动总开关、渠道、私信开关、时段、静默、忙碌、冷却和额度。跳过显示原因。私信成功写入该角色原会话并更新未读，失败不转动态，不同时发两处。

## 主动带图拍照流程（2026-12-29，现行）
主动 post 派发接 shootingInstruction(channel=post) 九项（第0项淫乱度档位）（锚点基底锁人贴人设轨迹 postPreference、词库高过率、资源库引用、身材双写不缩水、放大自查、重试<=3、近5条文案查重、证据回写），relayimage→createpost(initiation=character)，createpost 与 recordproactiveresult 带同一份 shootingEvidence；dm 渠道 selfie 允许且决定带图时同走全流程（relayimage/registermedia purpose=dm 后 recordproactiveresult 回写 mediaId+证据），纯文字不强行带图。verified 服务端判定，无证据自发带图标未核验；身材数字不入伴侣空间。

## 每角色淫乱度（2026-12-29，现行）
设置「主动找你」面板内、黏人滑杆下加淫乱度滑杆+五档胶囊，每角色独立存 account.proactive.lewdness（0-100，滑杆取最近档语义，默认中间档）：清纯日常0（日常穿搭、自然姿势表情、文案清爽、主动分享生活）/ 轻微性感25（轻度露肤、姿势带小心机、文案暧昧暗示、主动撩一句）/ 媚惑勾人50默认（性感穿搭、姿势表情明显勾人、文案直白撩人、主动发自拍勾引）/ 淫乱放荡75（大尺度服装内衣镂空透视窄带丁字裤、姿势淫荡、表情喘息迷离、文案露骨、主动索欢式挑逗）/ 极限淫乱100（衣服极少三点式圆点贴掀开露出，她会自己做自慰、露出等行为拍下来发主人，文案极露骨主动汇报勾主人）。黏人管频率、淫乱管尺度：主动动态、私信发图、私信语气（含纯文字回复）都读档位——shootingInstruction 第0项注入档位定义（衣服/姿势/表情/文案/主动行为尺度，资源库挑姿势服装与词库选说法同按档位），私信派发与 getdmcontext/listpendingdm 上下文带 lewdToneGuide/lewdShootingGuide。高档不许擅自收档变保守（比档位保守=收档判不合格重试，极限档被拦换说法/单变量退一档组合重试不拿保守图冒充），低档不许超档加骚；只定尺度不改主动频率与可见范围。仍角色卡锚点+基底锁人、不OOC、身材厘米+罩杯双写不缩水、专业自查——淫乱的是她本人按人设的表达方式，不是换人。updateproactive 保存 lewdness，getproactive 回 lewdness/lewdnessLabel/lewdnessDesc。
