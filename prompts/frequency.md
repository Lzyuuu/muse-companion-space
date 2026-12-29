# 主动找你（原统一频率，已改版）
设置内面板，bawan 式，深色适配（底#0c0d10/卡#16181e/强调#c4adff）：归入设置该角色整组（设置一级常显、按角色整组+全局项），从角色组进入即锁定该角色、标题常显角色名，不再单独角色选择器；每角色独立档位。黏人滑杆+五档胶囊：安安静静10·约每天1次/轻轻惦记30·约每4小时1次/经常想你55·约每2小时1次/很想你80·约1小时1次/黏着主人100·1小时3次，间隔随机。主动联系开关、时段整点下拉可跨午夜、发语音/发自拍/分享日常/亲昵撒娇四开关、特别嘱咐输入+记下嘱咐、随渠道变化的立即触发按钮。默认全关、轻轻惦记、08:00–23:00，真实保存服务端（getproactive/updateproactive）。每10分钟定时 companion-proactive-check 调 runproactivecheck 到点按渠道发动态或主动私信，结果 recordproactiveresult 写回；语音未接通如实标注。界面不展示已停用的收藏同步开关（服务端守门保留）。

## 渠道与主动私信

在每角色「主动找你」内选择「动态」或「私信」，另设「主动私信」开关，默认关。用 updateproactive 保存 channel 与 proactiveDmEnabled，重进从 getproactive 回显。立即按钮随渠道显示「让她现在发一条动态」或「让她现在发一条私信」。私信开关关时禁用主动发私信并说明原因，保留普通聊天回复。

定时与手动 requestproactivenow 共用服务端校验，执行前复查角色、主动总开关、渠道、私信开关、时段、静默、忙碌、冷却和额度。跳过显示原因。私信成功写入该角色原会话并更新未读，失败不转动态，不同时发两处。

## 主动带图拍照流程（2026-12-29，现行）
主动 post 派发接 shootingInstruction(channel=post) 八项（锚点基底锁人贴人设轨迹 postPreference、词库高过率、资源库引用、身材双写不缩水、放大自查、重试<=3、近5条文案查重、证据回写），relayimage→createpost(initiation=character)，createpost 与 recordproactiveresult 带同一份 shootingEvidence；dm 渠道 selfie 允许且决定带图时同走全流程（relayimage/registermedia purpose=dm 后 recordproactiveresult 回写 mediaId+证据），纯文字不强行带图。verified 服务端判定，无证据自发带图标未核验；身材数字不入伴侣空间。
