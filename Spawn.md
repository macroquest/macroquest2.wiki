Spawn represents entities found inside Everquest, such as mobs and player characters
*** 

Requires: MQ2Main

Inherits: None

|Name|Type|Description|
|---|---|---|
|${Spawn}|[[Spawn]]|Top Level Object|
|${Spawn[*integer*]|[[Spawn]]|Search for spawn id|
|${Spawn[ [[Spawn Search Filter]] *any*]|[[Spawn]]|Search for spawn matching [[Spawn Search Filter]]|
|${Spawn.ID}|[[integer]]|Get spawn unique ID for zone|
|${Spawn.Name}|[[string]]|Get spawn name (use ${Spawn.CleanName} for displayed version)|
|${Spawn.Level}|[[integer]]|Get spawn level|
|${Spawn.X}|[[float]]|Get spawn's location X coordinate|
|${Spawn.Y}|[[float]]|Get spawn's location Y coordinate|
|${Spawn.Z}|[[float]]|Get spawn's location Z coordinate|
|${Spawn.DistanceX}|[[integer]]|Get spawn's X distance from you|
|${Spawn.DistanceY}|[[integer]]|Get spawn's Y distance from you|
|${Spawn.DistanceZ}|[[integer]]|Get spawn's Z distance from you|
|${Spawn.Distance}|[[integer]]|Get spawn's distance from you|
${Spawn.Distance3D}|[[integer]]|Get spawn's 3d distance from you
${Spawn.DistancePredict}|[[integer]]|Get spawn's distance from you including a delta prediction
${Spawn.Next}|[[Spawn]]|Iterate next spawn
${Spawn.Prev}|[[Spawn]]|Iterate previous spawn
${Spawn.Heading}|[[float]]|Spawn's current looking direction
${Spawn.Speed}|[[float]]|Spawn's velocity
${Spawn.Levitating}|[[boolean]]|Is spawn levitating?
${Spawn.Sneaking}|[[boolean]]|Is spawn using the sneaking ability?
${Spawn.HeadingTo}|[[
${Spawn.Light}	
${Spawn.Body}	
${Spawn.State}	
${Spawn.CurrentHPs}	
${Spawn.MaxHPs}	
${Spawn.PctHPs}	
${Spawn.Deity}	
${Spawn.Type}	
${Spawn.CleanName}	
${Spawn.Surname}	
${Spawn.Guild}	
${Spawn.GuildStatus}	
${Spawn.Master}	
${Spawn.Pet}	
${Spawn.Race}	
${Spawn.Class}	
${Spawn.Gender}	
${Spawn.GM}	
${Spawn.Height}	
${Spawn.MaxRange}	
${Spawn.AARank}	
${Spawn.Casting}	
${Spawn.Mount}	
${Spawn.FeetWet}	
${Spawn.Underwater}	
${Spawn.Animation}	
${Spawn.Holding}	
${Spawn.Look}	
${Spawn.N}	
${Spawn.W}	
${Spawn.U}	
${Spawn.S}	
${Spawn.E}	
${Spawn.D}	
${Spawn.DistanceN}	
${Spawn.DistanceW}	
${Spawn.DistanceU}	
${Spawn.Invis}	
${Spawn.Linkdead}	
${Spawn.LFG}	
${Spawn.Trader}	
${Spawn.AFK}	
${Spawn.ConColor}	
${Spawn.Standing}	
${Spawn.Sitting}	
${Spawn.Ducking}	
${Spawn.Feigning}	
${Spawn.Binding}	
${Spawn.Invited}	
${Spawn.NearestSpawn}	
${Spawn.MaxRangeTo}	
${Spawn.DisplayName}	
${Spawn.AATitle}	
${Spawn.GroupLeader}	
${Spawn.Assist}	
${Spawn.Mark}	
${Spawn.Anonymous}	
${Spawn.Roleplaying}	
${Spawn.LineOfSight}	
${Spawn.HeadingToLoc}	
${Spawn.Title}	
${Spawn.Suffix}	
${Spawn.Fleeing}	
${Spawn.Named}	
${Spawn.Buyer}	
${Spawn.Moving}	
${Spawn.StandState}	
${Spawn.Dead}	
${Spawn.Stunned}	
${Spawn.Hovering}	
${Spawn.CurrentMana}	
${Spawn.MaxMana}	
${Spawn.CurrentEndurance}	
${Spawn.PctEndurance}	
${Spawn.MaxEndurance}	
${Spawn.Loc}	
${Spawn.LocYX}	
${Spawn.LocYXZ}	
${Spawn.Owner}	
${Spawn.Following}	
${Spawn.Address}	
${Spawn.Inviter}	
${Spawn.MercID}	
${Spawn.ContractorID}	
${Spawn.PctMana}	
${Spawn.Primary}	
${Spawn.Secondary}	
${Spawn.Equipment}	
${Spawn.Targetable}	
${Spawn.PlayerState}	
${Spawn.Stuck}	
${Spawn.Aggressive}	
${Spawn.CanSplashLand}	
${Spawn.IsBerserk}	
${Spawn.pTouchingSwitch}	
${Spawn.bShowHelm}	
${Spawn.CorpseDragCount}	
${Spawn.bBetaBuffed}	
${Spawn.CombatSkillTicks}	
${Spawn.FD}	
${Spawn.InPvPArea}	
${Spawn.bAlwaysShowAura}	
${Spawn.GMRank}	
${Spawn.WarCry}	
${Spawn.IsPassenger}	
${Spawn.LastCastTime}	
${Spawn.DragNames}	
${Spawn.DraggingPlayer}	
${Spawn.bStationary}	
${Spawn.BearingToTarget}	
${Spawn.bTempPet}	
${Spawn.HoldingAnimation}	
${Spawn.Blind}	
${Spawn.LastCastNum}	
${Spawn.CollisionCounter}	
${Spawn.CeilingHeightAtCurrLocation}	
${Spawn.AssistName}	
${Spawn.SeeInvis}	
${Spawn.SpawnStatus}	
${Spawn.bWaitingForPort}	
${Spawn.EQLoc}	
${Spawn.MQLoc}	
${Spawn.TimeBeenDead}	
${Spawn.FloorZ}	
${Spawn.IsSummoned}	
${Spawn.TargetOfTarget}	
${Spawn.ActorDef}	
${Spawn.DoTarget}|[[method]] -> [[Spawn]]|target spawn, can chain as if spawn	
${Spawn.DoFace}|[[method]] -> [[Spawn]]|request to face spawn, can chain as if spawn
${Spawn.DoAssist}|[[method]] -> [[Spawn]]|request to assist spawn, can chain as if spawn
${Spawn.Target}|[[method]]|request to target spawn (you should limit based on ${Spawn.Distance})	
${Spawn.Face}|[[method]]|request to face spawn	
${Spawn.LeftClick}|[[method]]|request to left click spawn	
${Spawn.RightClick}|[[method]]|request to right click spawn