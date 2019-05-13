Buff represent's a spawn's buffs. ${Me.Buff} can be used to get current character's buffs. You can also get a Target's buffs, but there's a delay before the information populates
*** 

Requires: MQ2Main

Inherits: None

Similar: [[TargetBuff]]

Name|Type|Description
---|---|---
${Me.Buff}|[[Buff]]|Top Level Object
${Me.Buff[*any*]}|[[Buff]]|Search for buff matching string name or integer id
${Buff.Address}|
${Buff.ID}|[[int]]|Buff index
${Buff.Level}|
${Buff.Spell}|[[Spell]]|Buff's spell object
${Buff.Mod}|
${Buff.Duration}|
${Buff.Dar}|[[int]]|Buff's damage (and spell) absorption rate
${Buff.TotalCounters}|
${Buff.HitCount}|
${Buff.CountersDisease}|
${Buff.CountersPoison}|
${Buff.CountersCurse}|
${Buff.CountersCorruption}|
${Buff.Remove()}|[[method]]|Attempt to remove buff