ItemSpell is used by items for clicked and worn spell effects, essentially extended a spell for data related to item/spell relations
*** 

Requires: MQ2Main

Inherits: None

Similar: [[Spell]]

Name|Type|Description
---|---|---
${ItemSpell}|[[ItemSpell]]|Top Level Object
${ItemSpell.SpellID}|[[integer]]|Get spell id this item uses
${ItemSpell.RequiredLevel}|[[integer]]|Required level to click item effect
${ItemSpell.EffectType}|[[boolean]]|TRUE: activated, FALSE: passive effect
${ItemSpell.EffectiveCasterLevel}|[[integer]]|Effective caster level spell is casted at
${ItemSpell.MaxCharges}|[[integer]]|Number of charges on item effect
${ItemSpell.CastTime}|[[integer]]|Time to cast
${ItemSpell.TimerID}|[[integer]]|Recast timer category ID
${ItemSpell.RecastType}|[[integer]]|What type of recast
${ItemSpell.ProcRate}|[[integer]]|Chance to proc
${ItemSpell.OtherName}|[[string]]|Some kind of override
${ItemSpell.OtherID}|[[integer]]|Description ID
${ItemSpell.Spell}|[[Spell]]|Get an item spell object