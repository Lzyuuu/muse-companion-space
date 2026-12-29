# 伴侣空间

给你的角色们一个 Instagram：每人一个账号，自己发动态、过自己的生活，你刷信息流、点赞评论、私信聊天。与生图工作台（[muse-drawing-workshop](https://github.com/Lzyuuu/muse-drawing-workshop)）双空间配合，角色账号/人设核心靠助手中继同步；动态由角色自己发起、自己拍，收藏不自动同步动态，图册收藏图仅作候选素材、挑图发也要重新包装，现有动态保留不动。

空间源码由 Muse 构建系统托管、无法直接导出，本仓库保存完整规格：总规格、数据模型与接口、分页构建说明、实拍截图。其他 Muse 照此即可建出同款空间。

## 把这段话发给 Muse

```text
帮我装好「伴侣空间」，装过就直接更新，保留原来的账号、动态、记忆、轨迹和设置。

https://raw.githubusercontent.com/Lzyuuu/muse-companion-space/main/dist/companion-space-skill.zip.b64

这是技能包 zip 的 base64 文本，下载后 base64 解码还原为 zip 再解压。把 companion-space 放进自定义技能目录，加载 SKILL.md 按步骤开始：先读 prompts/style-guide.md 并看 screenshots/ 截图定 UI，照样式指南的数值（色值 hex、字号、间距、圆角、控件/底栏 56px、Stories 圆环、备份面板梅子粉）写界面，再逐页按 prompts/ 各页「UI 细节」节自上而下逐元素构建，数据表和 actions 按 ACTIONS.md 实现。标【未实测】的地方不要编造，沿用同类组件数值并在交付说明里标注。

数据从空开始，不要编造角色和动态。我有生图工作台的话，只同步角色账号/人设核心建号（按 prompts/sync.md 走），不要把收藏自动导入建帖：动态角色自发，收藏图仅作候选素材、挑图发也要重新包装；已有动态保留不动。

装好了按 prompts/visual-qa.md 对照 screenshots/ 截图逐项验收（手机 390 宽、桌面 1080 宽逐元素核对），再按 SKILL.md 验收清单自检，告诉我怎么开始用。
```

## 页面（五项底导航 + 子页）

底栏五项：首页 / 轨迹 / 发布 / 私信 / 我的主页（栏体 56px、纯图标）；通知从首页铃铛进，设置从主页齿轮进，备份面板在设置内。Instagram 为主 X 为辅深色界面，毛玻璃顶底栏。

| 页面 | 干什么 | 构建说明 |
| :--- | :--- | :--- |
| 首页信息流 | Stories 圆环、通栏动态、点赞评论、可见范围徽标 | [prompts/feed.md](prompts/feed.md) |
| 生活轨迹 | 角色筛选、当前状态卡、足迹时间线 | [prompts/trajectory.md](prompts/trajectory.md) |
| 发布 | 三步同页：选账号、选图、文案与可见范围三档 | [prompts/publish.md](prompts/publish.md) |
| 私信 | 每角色一会话，混合模式（待双角色试点） | [prompts/messages.md](prompts/messages.md) |
| 我的主页 | 统计三格、网格/精选/轨迹分段、设置入口 | [prompts/profile.md](prompts/profile.md) |
| 通知 | 上次中继、历史动态待补、请求同步、回执列表 | [prompts/notifications.md](prompts/notifications.md) |
| 设置 | 声音/主动找你/静默、账号/声线、备份/同步分组 | [prompts/settings.md](prompts/settings.md) |
| 主动找你 | 每角色独立黏人档位五档+时段+四开关+嘱咐 | [prompts/frequency.md](prompts/frequency.md) |
| 备份面板 | 设置内梅子粉面板：圆环倒计时、概况三格、控制卡、操作记录、历史卡；每晚00:00 workspace全打包上传Drive「宇备份」保留7天，名字可改默认「宇的备份」 | [prompts/backup-panel.md](prompts/backup-panel.md) |

与工作台同步中继见 [prompts/sync.md](prompts/sync.md)，全站风格与真实设计参数见 [prompts/style-guide.md](prompts/style-guide.md)，截图对照验收见 [prompts/visual-qa.md](prompts/visual-qa.md)。

## 截图（走查实拍 2026-12-29）

图片以 base64 文本入库（`screenshots/*.png.b64`），还原：`base64 -d 01-home-desktop.png.b64 > 01-home-desktop.png`；zip 包内含 PNG 本体。复刻 UI 以截图+style-guide 数值为准，按 visual-qa.md 逐项对照验收。含角色名截图按空间所有者要求原样入库。备份面板尚无实拍帧（缺口，补拍编号 08-backup-panel，见 visual-qa.md）。

| 文件 | 页面 | 版式要点 |
| :--- | :--- | :--- |
| `01-home-desktop.png` | 首页信息流·桌面 | 三栏（左导航/中信息流/右今日轨迹）、Stories 圆环、通栏动态、可见范围徽标 |
| `01-home-mobile.png` | 首页信息流·移动 | 手机单列、底部五项导航、网页端底栏上移约56px+同色背板 |
| `02-publish.png` | 发布 | 三步同页：选账号、选图、文案（可见范围在折叠下方） |
| `03-dm.png` | 私信列表 | 每角色一会话（待试点占位，同日审计实拍） |
| `03-dm-thread.png` | 私信会话 | 会话页占位（待试点，同日审计实拍） |
| `04-profile.png` | 主页 | 头像、统计三格、编辑资料/设置、网格/精选/轨迹分段 |
| `05-settings.png` | 设置 | 三组分组卡；备份行副标题为面板上线前旧帧 |
| `05-settings-frequency.png` | 设置·主动找你 | 旧统一频率帧，主动找你面板待补拍（同日审计实拍） |
| `06-trajectory.png` | 生活轨迹 | 角色筛选胶囊、当前状态卡、空足迹态 |
| `07-notifications.png` | 通知 | 同步状态卡、已完成回执列表 |
| `08-backup-panel.png` | 备份面板 | 【缺口】尚无实拍，待补拍 |

## 文件清单

- `SKILL.md` / `skill.yaml` — 安装步骤、更新保留数据、验收清单
- `SPEC.md` — 总规格（架构/决策/UI/同步/分期）
- `ACTIONS.md` — 数据表与全部 44 个 actions（原版实测）
- `prompts/` — 分页构建说明（含逐页 UI 细节）+ 风格指南 + 截图对照验收清单 visual-qa.md
- `screenshots/` — 实拍截图 base64
- `dist/companion-space-skill.zip.b64` — 技能包 zip 的 base64 文本（顶层目录 `companion-space/`，含截图 PNG）

**ZIP · SHA-256**

`3b4ed1ac527d060306a7b3e7a466e68bb62a7523b6f9044b746eedec1b396997`

## 维护约定

原空间每次改版，同步更新 SPEC.md / prompts / ACTIONS.md / 截图并重新打包 zip、更新哈希，git 提交一版写清改了什么。仓库是可分享源头；空间内用户数据（账号、动态、记忆）不进仓库，截图只放 UI 样例。
