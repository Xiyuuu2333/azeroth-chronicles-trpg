# 附录 C：面向未来 CRPG 的标准化数据结构 Schema（Rules-as-Code 规范）

> 本文件是《艾泽拉斯纪元：桌面角色扮演规则书》的**单一事实来源（Single Source of Truth）**。  
> 全书所有技能、天赋、状态标签、装备、独立宠物与 Boss DBM 机制卡均严格遵守下述字段规范，确保规则既能直接用于桌面跑团，也可在未来零歧义地解析为轻量化类《博德之门》回合制 CRPG 的 JSON/YAML 数据资产。

---

## 1. 全局枚举常量（Enums）

### 1.1 基础属性（Attributes）
| 键名 | 中文名 | 典型范围 | 主要衍生与检定 |
| :--- | :--- | :--- | :--- |
| `STR` | 力量 | 1~100+ | 近战物理命中/十位固定伤、负重/蛮力检定 |
| `DEX` | 敏捷 | 1~100+ | 远程与灵巧近战命中/十位固定伤、基础闪避%、静态先攻、潜行/开锁 |
| `CON` | 体质 | 1~100+ | 最大生命值、毒素/疾病/流血豁免、环境耐受 |
| `INT` | 智力 | 1~100+ | 奥术/火焰/冰霜/暗影·虚空法术命中与法强、逻辑谈判/诈唬/商业博弈、知识/调查 |
| `MEN` | 精神 | 1~100+ | 神圣/自然/元素法术命中与治疗加成、最大法力与回蓝、鼓舞领导/信仰感召/意志豁免 |
| `FOR` | 幸运 | 1~100+ | 基础【幸运点】（每 25 点 +1）、全系暴击微幅加成（每 25 点 +1%）、先攻平局裁决、意外/炸膛豁免 |

### 1.2 行动槽与施法形态（Action Slot & Cast Type）
* **行动槽 `action_slot`**：
  * `MAIN`：主动作（= 占用 GCD，每回合 1 次）
  * `BONUS`：附赠动作（= 非 GCD 主动爆发/保命/饰品/变形/图腾，每回合 1 次）
  * `REACTION`：反应（= 回合外打断/嘲讽拦截/急救，每轮 1 次，自己回合初刷新）
  * `FREE`：自由/被动（不耗槽位）
  * `CAMP`：营地行动（仅短休/长休执行）
* **施法/发动形态 `cast_type`**：
  * `INSTANT`：瞬发（立即结算）
  * `CAST`：读条（发动时声明目标/区域并挂【读条中】；到指定结算点生效，期间移动或被打断则作废且不退冷却）
  * `CHANNEL`：引导（发动时立即结算第 1 跳并挂【引导中】；后续结算点自动触发剩余跳数，移动或被打断则中止剩余跳数，已生效部分保留）

### 1.3 伤害与法术派系（Damage Schools）
* `PHYSICAL`（物理：受闪避/招架%与护甲减伤；基础暴击倍率 `2.0`）
* `ARCANE`（奥术） / `FIRE`（火焰） / `FROST`（冰霜） / `NATURE`（自然） / `SHADOW_VOID`（暗影·虚空）：受对应系抵抗%与抗性减伤；基础暴击倍率 `1.5`
* `HOLY`（神圣）：**默认不可被常规法术抵抗**（仅受特定免疫影响）；基础暴击倍率 `1.5`

### 1.4 护甲类型与装备槽位（Armor & Equipment Slots）
* **护甲类型 `armor_class_type`**：`CLOTH`（布甲）、`LEATHER`（皮甲）、`MAIL`（锁甲）、`PLATE`（板甲）、`SHIELD`（盾牌）
* **黄金 7 格 `equip_slot`**：
  * `WEAPON`（武器：含单手+副手/盾牌或双手组合）
  * `HEAD`（头盔 — 套装组件 1/3）
  * `SHOULDER`（护肩 — 套装组件 2/3）
  * `BODY`（护甲：整合胸/披风/腰/腕/腿/鞋 — 套装组件 3/3）
  * `NECK`（项链）
  * `RING`（戒指）
  * `TRINKET`（主动饰品：主要通过 `BONUS` 槽触发主动特效）

### 1.5 驱散分类（Dispel Categories）
* `MAGIC`（魔法） / `CURSE`（诅咒） / `POISON`（中毒） / `DISEASE`（疾病） / `BLEED`（流血，仅特殊手段如急救绷带、矮人石像形态或圣骑士 25 级【纯净之手】清除；常规【驱散魔法】【清洁术】不可驱散） / `NONE`（不可驱散）

---

## 2. 技能卡标准 Schema（Skill / Spell）

```yaml
id: "mage_pyroblast"
name: "炎爆术"
class: "MAGE"
spec: "FIRE"                   # CORE（通用）或具体专精名
unlock_level: 10
action_slot: "MAIN"            # MAIN | BONUS | REACTION | FREE
cast_type: "CAST"              # INSTANT | CAST | CHANNEL
cast_timing: "NEXT_TURN_START" # 读条结算点或引导跳数配置（如 3_TICKS）
resource_cost:
  type: "MANA"                 # RAGE | ENERGY | COMBO | FOCUS | SOUL_SHARD | INSANITY | HOLY_POWER | MAELSTROM | MANA | NONE
  amount: 2
cooldown_turns: 2              # 0=无冷却；第 R 轮发动（含读条起手与回合外 REACTION）跳过 N 轮至第 R+N+1 轮自己回合初恢复可用，被打断不退还（见第 12.6 节）
range_tiles: 8                 # 0=自身，1=近战，2+=格数
aoe_shape: "SINGLE"            # SINGLE | CIRCLE_R2 | CONE_L4 | LINE_L6 | SELF_AURA
check_attr: "INT"              # 用于命中与十位加值的属性
damage_school: "FIRE"
formula: "INT_TEN + 3d10"      # n + mdX 标准表达式
crit_trigger: "触发【灼烧】2回合；若本次因【炽热连击】瞬发，伤害额外 +1d10"
status_effects:
  - tag: "BURN"
    stacks: 1
    duration_turns: 2
    chance_pct: 100
interruptible: true            # 仅 CAST/CHANNEL 为 true 时可被打断
tags: ["DAMAGE", "CAST_HEAVY", "FIRE"]
```

---

## 3. 状态标签标准 Schema（Status Tag）

```yaml
id: "SUNDER_ARMOR"
name: "破甲"
polarity: "DEBUFF"             # BUFF | DEBUFF | CONTROL
dispel_type: "NONE"            # MAGIC | CURSE | POISON | DISEASE | BLEED | NONE
max_stacks: 5
tick_timing: "PASSIVE"         # PASSIVE | TURN_START | TURN_END | ON_HIT
effect_summary: "每层使目标护甲减伤值 -1（最低降至 0）"
duration_rule: "刷新至最新持续回合"
```

---

## 4. 装备与套装标准 Schema（Equipment & Set Bonus）

```yaml
id: "sm_herod_shoulder"
name: "赫洛德的护肩"
tier: "T0_ELITE"               # T0 | T0_ELITE | T1 | T2 | T3
rarity: "RARE"                 # UNCOMMON(绿) | RARE(蓝) | EPIC(紫) | LEGENDARY(橙)
slot: "SHOULDER"               # WEAPON | HEAD | SHOULDER | BODY | NECK | RING | TRINKET
armor_type: "MAIL"             # CLOTH | LEATHER | MAIL | PLATE | ANY
durability_max: 5              # 固定 5 格极简耐久
set_id: "set_scarlet_crusade"  # 关联 2/3 件套 ID（可空）
stats:
  STR: 8
  CON: 6
  armor_dr: 2
  crit_pct: 3
  crit_dmg_pct: 10
passive_effect: "当你使用近战范围技能（旋风斩/顺劈斩）时，伤害骰额外 +1d4。"
active_effect: null            # 饰品专属 BONUS 主动技能对象
```

---

## 5. Boss DBM 预告卡标准 Schema（Encounter & DBM Card）

```yaml
boss_id: "sm_02_herod"
name: "血色勇士赫洛德"
level: 18
hp_max: 380
crit_threshold: 6              # 默认 Boss 暴击阈值 6%（1~6 暴击）
expected_rounds: 7             # 预期击败回合数（用于超时暴走默认触发公式：⌈expected_rounds × 1.25⌉ + 1）
attributes: { STR: 90, DEX: 55, CON: 84, INT: 35, MEN: 52, FOR: 48 }
defenses:
  dodge_parry_pct: 12
  armor_dr: 5
  resist_pct: { ARCANE: 10, FIRE: 10, FROST: 10, NATURE: 10, SHADOW_VOID: 10 }
  resist_dr:  { ARCANE: 2,  FIRE: 2,  FROST: 2,  NATURE: 2,  SHADOW_VOID: 2 }
dbm_abilities:
  - id: "herod_whirlwind"
    name: "光明赋予我力量！（旋风斩）"
    action_slot: "MAIN"        # MAIN（替代当轮普攻）或 BONUS（额外触发不替代普攻）
    trigger: "每第 3 回合开始，或血量首次降至 <= 50%（<= 190）"
    telegraph_text: "赫洛德发出狂热战吼，脚下 2 格半径亮起红色警戒圈，进入【魔法免疫】状态准备旋转追击！"
    telegraph_tiles: "CIRCLE_R2_AROUND_BOSS"
    resolve_timing: "本回合末结算，并在下回合初消耗本人当回合移动与主动作直线追击 4 格后再次结算并停转"
    counterplay: "远程分散站位，近战立刻脱离 2 格红圈；坦克开启铁壁/盾墙或正义盾击牵引路径"
    effect: "范围内所有单位承受 72 + 4d10 物理伤害（必中，不可闪避；坦克铁壁与护甲正常生效）"
phase_buffs:                   # 独立于超时暴走的血量阶段微弱增幅（可与 overdrive 共存叠加）
  - id: "herod_phase_enrage"
    hp_threshold_pct: 30
    tag: "ENRAGE"
    event: "血量 <= 30%（<= 114）：永久获得【激怒】（物理伤害 +25%、暴击阈值 +5%），战败时触发血色新兵送装波次"
overdrive:                     # 独立超时暴走配置（非所有 Boss 强制，可置为 null 禁用；严禁与巨魔狂暴/战士狂怒/德鲁伊狂暴回复混名）
  id: "herod_overdrive_warlord"
  name: "血色战神（超时暴走）"
  tag: "BOSS_OVERDRIVE"
  mode: "HARD"                 # HARD（硬暴走：伤+200%/+1主动作/灭团技）| SOFT_ARENA（软狂暴：场地逐轮坍塌/毒气/烈焰覆盖，无安全格即团灭）
  trigger_rule: "ROUND_EXCEED_25PCT" # 默认超过 expected_rounds 的 25%，即第 ⌈7×1.25⌉+1 = 10 轮初触发；模组可自定义条件
  trigger_round: 10
  effects:
    damage_multiplier: 3.0     # 所有伤害 +200%
    custom_note: "永久魔法免疫与旋转状态；每回合初消耗当回合移动与主动作追击 4 格结算 ×3 旋风斩（不再顺劈），并立即在新落点维持半径 2 格红圈于轮末再次结算 ×3 旋风斩"
loot_table_ref: "loot_sm_armory_herod"
```

*(软狂暴 `mode: "SOFT_ARENA"` 扩展字段示例参见附录 A1 奥法师杜安：`arena_hazard_type: "FIRE" | "POISON" | "COLLAPSE" | "VOID"`、`shrink_rings_per_round: 1`、`hazard_tick_damage: 30`、`no_safe_tile_wipe: true`。)*

---

## 6. 模组元数据 Schema（Dungeon Module Header）

```yaml
module_id: "sm_02_armory"
title: "血色修道院 · 军械库"
recommended_level: "17-18"
recommended_tier: "T0_ELITE"
allowed_factions: ["ALLIANCE", "HORDE", "NEUTRAL_ARGENT"]
fate_token_name: "银色嘉奖令"
fate_token_cap: 3
plugins: []                    # 如 ["OLD_GOD_CORRUPTION", "FIRE_ENV_HEAT"]
catchup_budget_gold: 180       # 新人无存档加入时的军需蓝装采购预算
```
