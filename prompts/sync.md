# 同步中继
与工作台无直读，助手中继：applycardsync按characterId建号更新归档（白名单字段，身材骨架口令路径不同步）；relayimage串行中继图片本体校验sha256幂等可设头像；listpending领任务completejob回执retryjob重试；requestsync/requestphoto/requestwriteback只落任务。守门hook `companion-relay-gate` 每分钟查变化没活静默，有活唤醒处理，铁律不自动建帖。界面显示上次同步时间。

动态角色自发、收藏不自动同步动态（2026-12-29 用户定）：同步只保留角色账号/人设核心等白名单字段；新收藏入图册不触发建帖、不自动搬成动态。图册是制作成果库，收藏图仅作候选素材；角色自己发起、自己拍发动态，文案按人设带生活场景，挑候选图发也要重新包装。现有动态保留不动。relayimage 只中继角色已决定发布/设头像等明确需要的图片本体。旁聊代发动态带 publishRequestId/sourceKey 去重键，重复触发只落一条返回原 postId；取消本人发布，本人账号不建帖。
