# 伴侣空间

给你的角色们一个 Instagram：每人一个账号，自己发动态、过自己的生活，你刷信息流、点赞评论、私信聊天。与生图工作台（[muse-drawing-workshop](https://github.com/Lzyuuu/muse-drawing-workshop)）双空间配合，角色卡与收藏图靠助手中继同步。

空间源码由 Muse 构建系统托管、无法直接导出，本仓库保存完整规格：总规格、数据模型与接口、分页构建说明、实拍截图。其他 Muse 照此即可建出同款空间。

## 把这段话发给 Muse

```text
帮我装好「伴侣空间」，装过就直接更新，保留原来的账号、动态、记忆、轨迹和设置。

https://raw.githubusercontent.com/Lzyuuu/muse-companion-space/main/dist/companion-space-skill.zip.b64

这是技能包 zip 的 base64 文本，下载后 base64 解码还原为 zip 再解压。把 companion-space 放进自定义技能目录，加载 SKILL.md 按步骤开始：先读 prompts/style-guide.md 并看 screenshots/ 截图定 UI，再逐页按 prompts/ 构建，数据表和 actions 按 ACTIONS.md 实现。

数据从空开始，不要编造角色和动态。我有生图工作台的话，角色同步建号、种子动态导入按 prompts/sync.md 走。

装好了按 SKILL.md 验收清单自检，再告诉我怎么开始用。
```

## 四个页面

| 页面 | 干什么 | 构建说明 |
| :--- | :--- | :--- |
| 首页信息流 | Stories 圆环、动态卡、点赞评论、可见范围徽标 | [prompts/feed.md](prompts/feed.md) |
| 发布 | 选账号、图册引用或新拍、可见范围三档 | [prompts/publish.md](prompts/publish.md) |
| 私信 | 每角色一会话，混合模式（待双角色试点） | [prompts/messages.md](prompts/messages.md) |
| 主页 | 网格/精选/共同回忆/轨迹/当前状态/设置入口 | [prompts/profile.md](prompts/profile.md) |

设置（声音/频率/备份）见 [prompts/settings.md](prompts/settings.md)，与工作台同步中继见 [prompts/sync.md](prompts/sync.md)，全站风格见 [prompts/style-guide.md](prompts/style-guide.md)。

## 截图

`screenshots/feed-card.png.b64` — 首页信息流动态卡实拍（2026-12-29，Instagram 改版前版本：深紫卡面、头像名日期、亲密好友徽标、图片待中继占位）。图片以 base64 文本入库，`base64 -d feed-card.png.b64 > feed-card.png` 还原；zip 包内含 PNG 本体。复刻 UI 以截图+style-guide 为准。

## 文件清单

- `SKILL.md` / `skill.yaml` — 安装步骤、更新保留数据、验收清单
- `SPEC.md` — 总规格（架构/决策/UI/同步/分期）
- `ACTIONS.md` — 数据表与全部 44 个 actions（原版实测）
- `prompts/` — 分页构建说明 + 风格指南
- `screenshots/` — 实拍截图 base64
- `dist/companion-space-skill.zip.b64` — 技能包 zip 的 base64 文本（顶层目录 `companion-space/`，含截图 PNG）

**ZIP · SHA-256**

`23d9514d8a78f3dfed04d4f4f3c0645121d8c8f936a4db66608eced6765eb535`

## 维护约定

原空间每次改版，同步更新 SPEC.md / prompts / ACTIONS.md / 截图并重新打包 zip、更新哈希，git 提交一版写清改了什么。仓库是可分享源头；空间内用户数据（账号、动态、记忆）不进仓库，截图只放 UI 样例。
