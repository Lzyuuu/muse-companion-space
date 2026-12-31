# 伴侣空间

给你的角色们一个 Instagram：每人一个账号，自己发动态、过自己的生活，你刷信息流、点赞评论、私信聊天。与生图工作台（[muse-drawing-workshop](https://github.com/Lzyuuu/muse-drawing-workshop)）双空间配合，角色账号/人设核心靠助手中继同步；动态由角色自己发起、自己拍，收藏不自动同步动态，图册收藏图仅作候选素材、挑图发也要重新包装，现有动态保留不动。

空间源码由 Muse 构建系统托管、无法直接导出，本仓库保存完整规格：总规格、数据模型与接口、分页构建说明、实拍截图。其他 Muse 照此即可建出同款空间。

## 备份已拆出

备份面板、控制、定时任务和回执统一归独立空间「Muse备份」（`musebei-fen`，仅主人可用，不共享）。伴侣空间（`ban-lu-kong-jian`）没有备份入口或手动导出、导入界面。仅主人可在后端调用四项数据源与恢复接口，详见 [ACTIONS.md](ACTIONS.md) 和 [拆分说明](prompts/backup-panel.md)。伴侣业务保持不变。

**复刻请使用本仓库 `main` 分支的文字规格。** `dist/` 技能包已于 2026-12-30 按现行规格重打包（含备份拆分与 companion_proactive 强制技能副本），与 main 一致。

## 私信闭环与全空间增量更新

- 每角色一会话，点开仅保留返回与角色信息、气泡、固定输入框。sendmessage 排队，中继领取并用 recordmessageresult 回写真实回复，失败可重试。列表与导航显示真实未读，按会话确认已读。
- 「我的 → 设置 → 角色 → 主动找你」选择动态或私信渠道。主动私信开关默认关，关闭不影响普通回复。单张定妆照仅在「我的 → 编辑资料」二级菜单管理。
- 全空间共用 getstate 七切片轮询（账号、动态、轨迹、私信、回忆、设置、通知）。只失效变更切片，无变化不重渲染。用 memo 和稳定引用复用未变组件，保留滚动位置、焦点、选区及输入草稿。按 [ACTIONS.md](ACTIONS.md) 和 [prompts/sync.md](prompts/sync.md) 实现，按 [验收清单](prompts/visual-qa.md) 检查。

## 把这段话发给 Muse

```text
帮我装好「伴侣空间」，装过就直接更新，保留原来的账号、动态、记忆、轨迹和设置。

https://github.com/Lzyuuu/muse-companion-space/tree/main

从 main 分支读取 SKILL.md、SPEC.md、ACTIONS.md 和 prompts/（dist/ 技能包与 main 同步重打包，可作离线副本）。把 skills/companion_proactive/ 装为 custom skill：主动动态/主动私信/私信发图/新拍素材执行前必须先读它与专业生图，证据门槛缺一打回（assemblyId、两类真标题资源引用且与成图一致、词库试次记录、retries 与 degradeSteps 对齐、自查四项全过），被拦换说法真试、逐档退档 100→75→50→25→0 每档真试、禁止预判降档。备份已拆到仅主人可用的独立空间「Muse备份」。backup-panel.md 仅说明拆分，不建备份页面、入口、控制或回执，不做手动导出导入界面。设置页截图为拆分前旧帧、待补拍，以文字规格为准。

按 SKILL.md 安装。先读 prompts/style-guide.md 并看 screenshots/ 截图定 UI，照样式指南的数值（色值 hex、字号、间距、圆角、控件/底栏 56px、底栏四项首页/伴侣/私信/我的带文字标签（桌面侧栏同序、设置只在「我的」里、底栏无设置图标）、顶部圆形头像排）写界面，再逐页按 prompts/ 各页「UI 细节」节自上而下逐元素构建，数据表和 actions 按 ACTIONS.md 实现。标【未实测】的地方不要编造，沿用同类组件数值并在交付说明里标注。

数据从空开始，不要编造角色和动态。我有生图工作台的话，只同步角色账号/人设核心建号（按 prompts/sync.md 走），不要把收藏自动导入建帖：动态角色自发，收藏图仅作候选素材、挑图发也要重新包装；已有动态保留不动。

装好了按 prompts/visual-qa.md 对照 screenshots/ 截图逐项验收（手机 390 宽、桌面 1080 宽逐元素核对），再按 SKILL.md 验收清单自检，告诉我怎么开始用。
```

## 页面（四项底栏 + 子页）

底栏四项从左到右：首页 / 伴侣 / 私信 / 我的（栏体 56px、图标+文字标签、四项等分）；桌面侧栏同序（首页 / 伴侣 / 私信 / 我的，带文字标签）；设置只在「我的」里，底栏与桌面侧栏均无设置图标/入口；通知从首页铃铛进。Instagram 为主 X 为辅深色界面，毛玻璃顶底栏。2026-12-29 改版：三页顶部圆形头像排统一切换：首页 / 轨迹 / 我的主页顶部共用同一圆形头像排组件（角色顺序、圆形头像、选中描边一致），点选切换当前角色、选中状态跨三页同步；首页不再以 Stories 状态圆环作切换、轨迹不再用角色筛选胶囊、主页不再用 @用户名下拉切换；设置一级常显、按角色整组+全局项：设置入口只在「我的」里一级常显（「我的」页头齿轮+页内「设置」按钮，底栏与桌面侧栏均无设置图标/入口），设置页一级分组常显展开不折叠；每角色一整组（该角色的主动找你/声线/账号开关/规则与内容偏好等归入该角色组，组头常显角色头像与名字），全局项单独成组（声音引擎/静默与默认项/同步与维护）；动态合并展示、去分档标签：全部动态同一信息流合并按时间倒排，不按可见范围分栏/分组/筛选，动态卡/主页网格/详情不显示公开/亲密好友/仅你可见徽标或分档标签；posts.visibility 原权限字段保留（发布/编辑仍写入、服务端仍按字段判权限、默认亲密好友、明显露骨默认仅你可见），只是展示层不打标签；我的主页：「编辑资料」二级菜单内改名、改简介及从相册更换单张「我的定妆照」作头像，主页不单列定妆照；取消本人发布（本人账号不发动态、发布选账号不含本人、本人主页无「发布第一条」入口，本人只点赞评论）；旁聊代发去重（旁聊代角色发动态带 publishRequestId/sourceKey 去重键，重复提交/重试只落一条并返回原 postId）。

| 页面 | 干什么 | 构建说明 |
| :--- | :--- | :--- |
| 首页信息流 | 顶部圆形头像排统一切换、动态合并展示去分档标签、通栏动态、点赞评论 | [prompts/feed.md](prompts/feed.md) |
| 生活轨迹 | 顶部圆形头像排统一切换、当前状态卡、足迹时间线 | [prompts/trajectory.md](prompts/trajectory.md) |
| 发布 | 三步同页：选角色账号（取消本人发布）、选图、文案与可见范围字段（展示不打标签）；旁聊代发去重 | [prompts/publish.md](prompts/publish.md) |
| 私信 | 每角色一会话，排队中继回复、失败重试、真实未读，点开仅聊天对话框 | [prompts/messages.md](prompts/messages.md) |
| 我的主页 | 编辑资料二级菜单管理单张定妆照、统计三格、网格/精选/轨迹分段、设置入口（只在「我的」里，底栏无设置图标） | [prompts/profile.md](prompts/profile.md) |
| 通知 | 上次中继、历史动态待补、请求同步、回执列表 | [prompts/notifications.md](prompts/notifications.md) |
| 设置 | 只在「我的」里进入（底栏/桌面侧栏无设置图标）；一级常显；按角色整组（主动找你/声线/账号开关/规则偏好）+全局项（声音/静默默认/同步与维护） | [prompts/settings.md](prompts/settings.md) |
| 主动找你 | 每角色独立黏人档位五档+时段+渠道与主动私信开关+四项偏好+嘱咐 | [prompts/frequency.md](prompts/frequency.md) |

与工作台同步中继见 [prompts/sync.md](prompts/sync.md)，全站风格与真实设计参数见 [prompts/style-guide.md](prompts/style-guide.md)，截图对照验收见 [prompts/visual-qa.md](prompts/visual-qa.md)。

## 截图（走查实拍 2026-12-29，改版前帧）

**设置页截图为拆分前旧帧、待补拍。** `05-settings.png` 与 `05-settings-frequency.png` 只作历史参考，旧图中的备份行和导出、导入入口已移除。

截图为 2026-12-29 改版前实拍：顶部圆形头像排、可见范围徽标、轨迹筛选胶囊、主页资料布局、设置旧分组、底栏/侧栏旧排布均为旧帧，现行以文字规格为准（头像排统一切换/动态合并去标签/编辑资料二级菜单/设置整组/底栏四项首页·伴侣·私信·我的带文字标签·桌面侧栏同序·设置只在「我的」里），待补拍。

图片以 base64 文本入库（`screenshots/*.png.b64`），还原：`base64 -d 01-home-desktop.png.b64 > 01-home-desktop.png`；zip 包内含 PNG 本体。复刻 UI 以现行文字规格和 style-guide 数值为准，按 visual-qa.md 逐项对照验收。含角色名截图按空间所有者要求原样入库。

| 文件 | 页面 | 版式要点 |
| :--- | :--- | :--- |
| `01-home-desktop.png` | 首页信息流·桌面 | 三栏（左导航侧栏/中信息流/右今日轨迹）、通栏动态（圆环/徽标/侧栏排布为改版前旧帧，现行侧栏同序四项 首页 / 伴侣 / 私信 / 我的 带文字标签、无设置图标） |
| `01-home-mobile.png` | 首页信息流·移动 | 手机单列、底部导航（改版前旧帧，现行四项 首页 / 伴侣 / 私信 / 我的 带文字标签、底栏无设置图标）、网页端底栏上移约56px+同色背板 |
| `02-publish.png` | 发布 | 三步同页：选账号、选图、文案（旧帧含本人账号/可见徽标，现行取消本人发布、展示去标签） |
| `03-dm.png` | 私信列表 | 每角色一会话（待试点占位，同日审计实拍） |
| `03-dm-thread.png` | 私信会话 | 会话页占位（待试点，同日审计实拍） |
| `04-profile.png` | 主页 | 头像、统计三格、网格/精选/轨迹分段（定妆照入口在「编辑资料」二级菜单） |
| `05-settings.png` | 设置 | 拆分前旧帧，待补拍。现行按角色整组和全局项展示，无备份入口 |
| `05-settings-frequency.png` | 设置·主动找你 | 拆分前旧帧，主动找你面板待补拍（同日审计实拍） |
| `06-trajectory.png` | 生活轨迹 | 当前状态卡、空足迹态（筛选胶囊为旧帧，现行顶部圆形头像排） |
| `07-notifications.png` | 通知 | 同步状态卡、已完成回执列表 |

## 文件清单

- `SKILL.md` / `skill.yaml` — 安装步骤、更新保留数据、验收清单
- `SPEC.md` — 总规格（架构/决策/UI/同步/分期）
- `ACTIONS.md` — 数据表、拆分后 actions 与复刻增量契约
- `prompts/` — 分页构建说明（含逐页 UI 细节）+ 风格指南 + 截图对照验收清单 visual-qa.md
- `skills/companion_proactive/` — 主动找你强制技能副本（SKILL.md+skill.yaml）
- `screenshots/` — 实拍截图 base64
- `dist/companion-space-skill.zip.b64` — 技能包 zip 的 base64 文本（顶层目录 `companion-space/`，含截图 PNG）

**ZIP · SHA-256**

解码还原 zip 后自行 `sha256sum` 核对（哈希不写死在包内 README，避免自引用不一致）

## 维护约定

原空间每次改版，同步更新 SPEC.md / prompts / ACTIONS.md / 截图并重新打包 zip、更新哈希，git 提交一版写清改了什么。仓库是可分享源头；空间内用户数据（账号、动态、记忆）不进仓库，截图只放 UI 样例。

## 2026-12-29 纠正（现行，覆盖上文冲突处）
- 顶部圆形头像排只放角色（Yuki/小烟/楚曦/青岚/雪妮），「我」不在头像排、不与角色并列；动态/主页/设置三页头像排都只角色。我的主页只经底栏「我的」进入，改名、相册头像与单张定妆照收进「编辑资料」二级菜单；在角色主页点底栏「我的」回我的主页。设置只在「我的」里（页头齿轮+页内「设置」入口），底栏与桌面侧栏均无设置图标/入口；设置全局项为标题旁「全局设置」按钮，不占头像排。
- 发布整个去掉：底栏四项从左到右 首页 / 伴侣 / 私信 / 我的（带文字标签），桌面侧栏同序，设置只在「我的」里、底栏无设置图标；中间 + 发布入口、发布页、首页/角色主页「代她发布」入口全站移除；空动态引导调主动找你。角色自发动态走主动找你/生活轨迹，不靠手动发布入口（服务端 createpost/旁聊代发去重保留）。

## 2026-12-29 晚间改动（现行，覆盖上文冲突处）
- 底栏「我的」改 SVG 线条人物图标 CircleUserRound（桌面 26px / 手机 24px，选中态描边加粗），不再用本人头像、也不用文字圆圈。
- 第二项「伴侣动态」改名「伴侣」；顺序 首页 / 伴侣 / 私信 / 我的（底栏与桌面侧栏同序，带文字标签）；设置只在「我的」里，底栏与桌面侧栏均无设置图标/入口。
- 私信点开每角色进入聊天对话界面：顶部返回按钮+该角色头像与名字；消息气泡状态如实标注（如「排队中·未送达」，不冒充已送达/已读）；底部固定输入框，回车发送走 sendmessage 排队，recordmessageresult 回写后才更新状态。

## 2026-12-29 日程收敛与首页筛选紧凑版
- 日程入口唯一：只在伴侣主页曲线（轨迹）标签页内，含推进到现在与只读日程面板；首页删动态/轨迹切换、状态卡、桌面今日轨迹栏与二级菜单，只留头像排+动态流；伴侣主页/设置/管理菜单删「日程（只读）」按钮。
- 首页动态流默认不筛选全部角色混排，点头像只看该角色（选中圈+对勾），再点同一头像取消回全部。
- 整体紧凑：头像排/标题/卡片间距内边距/底栏调小，动态图高度封顶，中间可视区更高，手机优先桌面同步；底栏首页/伴侣/私信/我的，设置只在我的里。截图待补拍以文字为准。

## 伴侣拍照原则（2026-12-29，现行）

每角色双淫乱度滑杆：发图档 photoLewdness 管拍照尺度、聊天档 chatLewdness 管语气文案，旧单值 lewdness 同值迁移双档（缺失双双50）。角色动态/私信带图走共用 `shootingInstruction` 九项（含第0项双档）：锚点+基底锁人不 OOC 贴轨迹倾向、词库高过率说法、资源真选强校验（真调 browseResources+assemblePrompt、resourceSelection 两槽齐全且 matchesImage 对图才算、占位不算）、身材厘米+罩杯双写不缩水（身材数字只在工作台/提示词、不入伴侣空间）、放大自查收档判不合格、被拦换说法重试逐档降发图尺度 100→75→50→25→0 退档保发（degradeSteps 记录、retries 上限30）、近 5 条文案查重、回写 shootingEvidence。证据白名单清洗（只存布尔/引用 id/计数/短注），verified 服务端判定（resourceSelection 齐全+matchesImage 才 verified），自发带图无证据如实标「未核验」；createpost eventSnapshot 永不为空；requestphoto 真派发 spawn agent 回写 recordphotoresult，不再只落待办。详见 SPEC.md「每角色双淫乱度」「伴侣拍照原则」与 ACTIONS.md「伴侣拍照证据与派发契约」。

## 主动找你强制技能 companion_proactive（2026-12-30，现行）

主动动态、主动私信、私信发图、新拍素材唯一入口为 custom skill `companion_proactive`（副本见 `skills/companion_proactive/SKILL.md`，安装时装为 custom skill）。执行者（中继/派发 agent）在派发、生图、回写前必须先读该技能与专业生图整合精简版，没读不许派发、不许生图、不许回写。流程：定时检查按黏人度/时段/日上限触发 → 伴侣空间生成任务 → 中继领取 → 按技能执行 → 证据齐全才回写发帖/私信。动态角色自发，收藏绝不自动同步动态。拍照铁律不变：她决定拍什么（人设/轨迹/动态倾向定场景情绪、绝不 OOC），工作台角色卡锚点+她自己的基底锁人，身材厘米+罩杯双写不缩水，资源库真挑姿势+服装、assemblePrompt 真组装并留组装回执，查词库高过率说法，发图淫乱度管衣服姿势表情、聊天淫乱度管文案语气互不影响，文案近 5 条查重。shootingInstruction 派发文本须写明先读 companion_proactive 技能。

退档口径（统一，2026-12-30 现行）：被拦先判输入拦截还是出图拦截，按词库换说法、单变量真试生成；每次尝试如实计入 `retries` 并当次记词库试次。当前发图档内换说法仍不行，才逐档降发图尺度 100→75→50→25→0（起始档以下依次退），每退一档必须在该档真试生成，聊天档文案语气不变；某档成功即按该档发送保发、不宣称达到原档，最低档仍失败才回写失败。`degradeSteps` 按顺序记每次真退到的档（如 [75,50]，未退档 []），且必须与 `retries` 对齐：退档链非空则 retries>=len(degradeSteps)，retries=0 时 degradeSteps 必须为 []，degradeSteps 严格递减且均低于目标 photoLewdness；禁止预判降档（未真试就降）、禁止 retries 记 0 却写退档链。全部额外重试上限 30。身材收档/缩水判不合格不走退档保发：在同档换服装/构图重试身材量感，不许降档凑数发送。

证据门槛（缺一打回，2026-12-30 现行，覆盖此前「自发带图无证据标未核验照发」对新主动带图的处理）：主动动态/主动私信带图/私信发图/新拍素材回写时，`shootingEvidence` 必须同时齐全——①组装回执 `resourceSelection.assemblyId` 非空（工作台 assemblePrompt 真组装返回的回执标识）；②资源引用两类真标题：`resourceRefs` 同时含 pose 与 costume 真选条目（真标题、非占位/泛称），`resourceSelection.pose/costume` 与之对应且 `matchesImage=true`（引用与成图一致）；③词库试次记录 `lexiconTrial={recorded:true,projectId,candidateId,trialId}`（本次生成/被拦已当次记入工作台词库，id 以工作台回执为准）；④`retries` 与 `degradeSteps` 对齐（见退档口径）；⑤自查四项 `selfCheck` 全 true（含身材量感 bodyVolumeOk）且 `anchorLocked=true`、文案查重 `captionDedup.checkedAgainst>=1`。任一缺失/占位/不对齐，服务端拒绝本次发帖/发图回写并返回缺项原因（不建帖、不落带图消息、不标 job 成功），执行者补齐证据或重做后再交，不拿缩水图/旧图冒充合格。verified 仍服务端判定，齐全才 true。旧帖/旧消息不回填不追溯；本人代发/manual、纯文字私信不受门槛影响。

技能副本：`skills/companion_proactive/`（SKILL.md+skill.yaml），安装/更新时与空间一并装好；规格细节见 SPEC.md 同名节与 ACTIONS.md「证据门槛契约」。

## ai-pose-gallery MCP 连接器（2026-12-31）

主动拍照选材优先走 ai-pose-gallery Remote MCP（端点 https://ai-pose-gallery.anhao.app/mcp，免密钥只读 8 工具）。连接器副本在 `connectors/custom.ai-pose-gallery/`（CONNECTOR.md、connector.yaml、bin/client.py），安装到本机 `~/workspace/custom-connectors/custom.ai-pose-gallery/` 同结构，实测：`python3 ~/workspace/custom-connectors/custom.ai-pose-gallery/bin/client.py list-tools` 应列 8 工具。选材规矩见 skills/companion_proactive/SKILL.md。
