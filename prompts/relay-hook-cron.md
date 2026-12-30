# 中继 hook 与主动检查 cron 指令（复刻用）
## companion-relay-gate hook（每分钟）
查伴侣空间待办变化：私信队列、动态新拍请求、角色卡同步。没活静默零 token；有活派 Agent 按 companion_proactive 技能处理。铁律：不自动建帖（动态角色自发、收藏不自动同步动态），只同步人设核心/生活字段白名单；relayimage 串行；身材数字永不进聊天与同步。
## companion-proactive-check（每10分钟，空间固定动作🟢）
调 runproactivecheck：转盘到点才抽人（45-90分钟随机、20%抽2人、黏人度权重、08:00-23:00），池有匹配货服务端直接发零唤醒；池真空才派一个批量补货任务唤醒 Agent（单批≤6）。低库存/错配/夜间不派发。
## companion-night-life-plan（每日00:30，🔴）
先查服务端开关 runlifeplancheck，未开或未到点零唤醒；开则唤醒一次规划全部角色次日生活并备上午素材≤6条。
## companion-server-sync（每1分钟 tick，🟢）
调 runsync 按设置间隔门控（默认5分钟）拉 Drive 提交导入，手动立即同步不受门控。
