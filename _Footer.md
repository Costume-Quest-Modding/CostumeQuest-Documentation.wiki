---------------------------------------
-- Constants script                  --
---------------------------------------
 
INITIAL_FREE_HIT_STRENGTH = 0.4     -- pail bash initial free-hit damage multiplier
 
HP_BONUS_WEAKITEM = 0.2             -- moving tombstone
HP_BONUS_STRONGITEM = 0.5           -- flying tombstone
 
DEFENSE_MULTIPLIER_QTE = 0.6        -- DEFENSIVE INVERSE CRIT! QTE
DEFENSE_MULTIPLIER_SHIELD = 0.05    -- knight shield    
 
DODGEMELEE_WEAKITEM = 0.5           -- black cat
DODGEMELEE_STRONGITEM = 0.75        -- albino black cat
 
ATTACK_BONUS_WEAKITEM = 0.2         -- fang of the wolf
ATTACK_BONUS_STRONGITEM = 0.5       -- jawbone of the wolf
ATTACK_BONUS_INSANEITEM = 1.0       -- DLC skeleton of the wolf
ATTACK_BONUS_MONSTERBUFF = 0.75      -- enemy wizard "attack buff"
 
ATTACK_BONUS_CRIT = 0.3             -- CRIT! QTE
ATTACK_BONUS_CRIT_WEAKITEM = 0.6    -- bloodshot eyeballs
ATTACK_BONUS_CRIT_STRONGITEM = 0.9  -- bowl of eyeballs
 
REGENERATE_WEAKITEM = 0.075         -- one eyed bat
REGENERATE_STRONGITEM = 0.15        -- no eyed bat
REGENERATE_INSANEITEM = 0.20        -- DLC headless vampire bat
REGENERATE_MULTI = 0.15             -- DLC multiwinged vampire bat
 
COUNTERATTACK_WEAKITEM = 0.2        -- disembodied hand
COUNTERATTACK_STRONGITEM = 0.5      -- disembodied 6 fingered hand
 
EGGDAMAGE_WEAKITEM = 0.5            -- egg
EGGDAMAGE_STRONGITEM = 0.75         -- rotten egg
EGGDAMAGE_DEVILED = 1.0             -- DLC Deviled Egg (Does standard damage, but also lights enemy on fire)
 
SCARECHANCE_WEAKITEM = 0.4          -- screaming spider
SCARECHANCE_STRONGITEM = 0.8        -- yodeling spider
SCARECHANCE_STREAK_LIMIT = 2
 
MUMMIFYTURNS_WEAKITEM = 2           -- toilet paper
MUMMIFYTURNS_STRONGITEM = 2         -- 2ply toilet paper
 
SPLASH_WEAKITEM = 0.3               -- pumpkin guts
SPLASH_STRONGITEM = 0.5             -- moldy pumpkin guts
SPLASH_INSANEITEM = 0.65            -- DLC Rotten Pumpkin Guts 
SPLASHPOISON_WEAKITEM = false       -- disabled, no poison
SPLASHPOISON_STRONGITEM = 0.2       -- poison DoT on splash damage (moldy pumpkin guts)
SPLASHPOISON_INSANEITEM = 0.3       -- DLC Rotten Pumpkin Guts
 
POISON_WEAKITEM = 0.3               -- witch's brew
POISON_STRONGITEM = 0.5             -- veggie witch's brew
 
RESURRECTHP_WEAKITEM = 0.2          -- banshee
RESURRECTHP_STRONGITEM = 1.0        -- headless banshee
 
DEFENSEITEM_WEAK = 0.8              -- DLC Mummy Gauze (multiplier on enemy attack)
DEFENSEITEM_STRONG = 0.6            -- DLC Galvanized Mummy Gauze (multiplier on enemy attack)
 
BLACKROSE_DAMAGE = 0.2              -- DLC Black Rose (% of attack power returned to enemy)
 
 
 
SPECIAL_CHANCE_CAT = 0.6
SPECIAL_CHANCE_FRIES = 0.5
 
SPECIAL_MULTIPLIER_ROBOT = 1.25
SPECIAL_SPLASH_ROBOT = 0.50         -- % of damage dealt to non-targeted enemies
SPECIAL_MULTIPLIER_PIRATE = 1.25
SPECIAL_SPLASH_PIRATE = 0.50         -- % of damage dealt to non-targeted enemies
SPECIAL_MULTIPLIER_SPACE = 2.0
SPECIAL_SPLASH_SPACE = 0.05
SPECIAL_MULTIPLIER_EYEBALL = 2.0
SPECIAL_SPLASH_EYEBALL = 0.05
SPECIAL_MULTIPLIER_VAMPIRE = 1.0
SPECIAL_SPLASH_VAMPIRE = 0.60
SPECIAL_MULTIPLIER_PUMPKIN = 1.5
SPECIAL_SPLASH_PUMPKIN = 0.75         -- % of damage dealt to non-targeted enemies
 
SPECIAL_BIGBONES_SCREAM = 0.50
 
ENEMYAI_HEAL_THRESHHOLD_MAJOR = 0.4 -- % of health considered "major damage", uses major heal chance
ENEMYAI_HEAL_THRESHHOLD_MINOR = 0.6 -- % of health considered "minor damage", uses minor heal chance
ENEMYAI_HEAL_CHANCE_MINOR_HURT = 0.2-- % chance they enemy will heal an ally if they are minorly hurt
ENEMYAI_HEAL_CHANCE_MAJOR_HURT = 1.0-- % chance that enemy will heal an ally if they are majorly hurt
ENEMYAI_HEAL_COOLDOWN = 3           -- turns before monster can heal again 
ENEMYAI_HEAL_CHANCE_SHIELD = 0.35   -- % chance of casting shield if not healing
ENEMYAI_HEAL_COOLDOWN_SHIELD = 2    -- sheild coodown in turns 
 
ENEMYAI_WIZARD_CHANCE_POWERBUFF = 0.4
ENEMYAI_WIZARD_COOLDOWN_POWERBUFF = 1
ENEMYAI_WIZARD_DURATION_POWERBUFF = 3
-- see ATTACK_BONUS_MONSTERBUFF for strength of buff
 
 
---------------------------------------
-- Scare script                      --
---------------------------------------
 
 
-- "item_scare" action: chance to drive off one enemy
 
function onActionBegin()
    local attackerIdx = GetCurrentActor()
    ActivateItem(attackerIdx)
    PlayAnim(attackerIdx, kBATTLEANIM_Magic)
    if actors[attackerIdx].item == "BattleItem_ScreamingSpider" then
        PlayEffect(attackerIdx, RESOURCE("Particles/Effects/Combat/BattleItems/ScreamingSpider/ScreamingSpider.Effect"))
    else
        PlayEffect(attackerIdx, RESOURCE("Particles/Effects/Combat/BattleItems/BlackWidow/BlackWidow.Effect"))
    end
end
 
function onActionTrigger()
    local attackerIdx,targetIdx = GetCurrentActor(),GetCurrentTarget()
 
    local nothinghappened = false
    local chance = -1
    local effect = false
    if actors[attackerIdx].item == "BattleItem_ScreamingSpider" then
        chance = SCARECHANCE_WEAKITEM
        --effect = RESOURCE(...)
    else    
        chance = SCARECHANCE_STRONGITEM
        --effect = RESOURCE(...)
    end
    
    -- guarantee that we never hit the bad-streak limit
    local badStreak = actors[attackerIdx].scaresFailedInARow or 0
    if badStreak >= SCARECHANCE_STREAK_LIMIT then
        chance = 1
    end
    
    -- check to see if the target can accept the "scare" status flag
    if ApplyStatus(targetIdx, "scare", true) then
        actors[targetIdx].scare = nil
 
        if effect then PlayEffect(chosenIdx, effect) end
        if Random() <= chance then
            actors[attackerIdx].scaresFailedInARow = 0
            ChangeCamera('EnemyPartyAttacked')
            PlayAnimWait(targetIdx, kBATTLEANIM_Flee)
            KillEnemy(targetIdx, false)
        else 
            actors[attackerIdx].scaresFailedInARow = badStreak + 1
            nothinghappened = true
        end
 
        WaitForAnim(attackerIdx)
        if nothinghappened then StatusTextWait("*HUDD050TEXT", 1.5) end -- "NO EFFECT!"
        Sleep(1)
    end
end
 
function onActionEnd()
end