# game_common

## 经济与成长配置基准（2026-11-18）

配置入口仍为 `vis_conf`，正式源表为 `tsv/`。本轮在兵力调整基础上修复成长和资源投放，前后端导出同时更新。

| 项目 | 当前规则 |
|---|---|
| 开局资源 | 粮 3000、木 3000、铁 1000、石 1500、点将符 5；不开局发武将（`Global.Id=1` 初始奖励无 `reward_type=3`）；`Global.Id=2` 为初始头像；预备兵沿用下方兵力基准 |
| 首个登录主线 | 粮 500、木 500、点将符 1；开局加此奖励能覆盖主城 3 级教学消耗，不能仅靠这些赠送升到 5 级 |
| 主线资源奖励 | 除首个登录任务外，四资源降为原配置的 20%；招募券按进度发 1/1/2/2/3 张 |
| 日常资源奖励 | 完成全部日常共粮 2400、木 2400、铁 1000、石 800；囤粮、囤木目标均为 6000 |
| 周常资源奖励 | 完成全部周常共粮 11000、木 11000、铁 6400、石 6600；囤粮、囤木目标各 30000，囤石 20000 |
| 重复招募任务 | 日常抽 3 次返 1 券；周常抽 10 次返 2 券；任务仍按原周期结算 |
| 资源地首占 | 本地块主资源为该等级 2 小时采集量，附带资源按原比例缩放、四舍五入到 10；同类型同等级仅首次发放 |
| 打怪资源奖励 | 普通流寇为原值 20%，山寨 25%，每日首领 50%；相关奖励中的令牌减半并取整 |
| 攻城资源奖励 | 前三名四资源各为原值 20%，令牌减半；名次、队数、城防和特殊道具奖励保留 |
| 建筑等级 | 与当前完整升级数据一致：主城等 12 类建筑最高 10 级，城墙 10 级，商行 1 级 |
| 仓库 | 新角色自带 1 级，主城 1 级即可免费建造；1–10 级容量依次为 5000/8000/12000/16000/24000/36000/50000/70000/100000/120000 |

主线资源囤积任务 1007/1008/1014 的目标调整为石 12000、铁 10000、粮 60000，适配降低后的投放及所在阶段仓库容量。主线、日常、周常、首占奖励中的令牌减半；没有修改抽卡池概率、技能倍率、升级经验、建筑消耗或采集速度。

普通怪组 3/4/6/7/9 补充第三个兵位，复用已有怪物单位，确保 1–10 级怪组的总兵力和配置战力严格递增。此项只证明配置指标递增，不代替服务端实战验证。

`ResLand` 的旧导出字段 `Reward`、`OutputItem`、`Icon` 已按源表移除；首占奖励统一来自 `ResLandFirst`，产出类型来自 `ResLandType`。本轮不新增打地等级门槛；现存 `OpenCond` 值保持不变，服务端实际使用方式需另行核对。

运行 `python tools/check_balance.py` 可只读检查建筑等级完整性、包含仓库容量的升级可达性、开局预算、任务链、首占奖励上限、普通怪组递增及 17 张相关表的 34 份前后端导出一致性。

这些是本地正式配置修改，未发布服务器，也未修改已有账号存档。降低建筑上限前应核对线上是否已有超过 10 级的建筑；新建角色的初始仓库配置不会自动补到旧角色。战斗胜率、资源实际入账和活动执行逻辑尚未运行验证。

## 兵力配置基准（2026-11-18）

本次调整写入 `tsv/` 正式源表，并由 `vis_conf` 同步导出到 `client/res/` 和 `server/res/`，不使用工具内的示例表。

| 项目 | 调整前 | 调整后 |
|---|---:|---:|
| 2/3/4/5 星武将 1 级基础带兵 | 600/800/1000/1200 | 300/400/500/600 |
| 武将每级带兵增量 | 100 | 50 |
| 5 星武将 50 级个人带兵上限 | 6100 | 3050 |
| 校场 1–10 级整队上限 | 1000–5500，每级 +500 | 500–2750，每级 +250 |
| 兵营 1–10 级单次训练上限 | （三座兵营各 500–2300 容量） | 250–1150，每级 +100 |
| 基础训练速度（Global 22） | 无 | 每兵 8 秒 |
| 医馆 1–10 级效果容量 | 300–1650，每级 +150 | 150–825，每级 +75 |
| 开局预备兵奖励（Global 1，奖励类型 4） | 8000 | 1200 |
| 城中预备兵上限（Global 8） | 20000 | 6000 |

地图怪物和城池守军共用 `Monster.Soldier`，兵力同步减半；`Monster.Power` 按新兵力和既有公式重新计算。武将、校场和守军的兵力比例保留，实际战斗结果仍须由服务端战斗验证，不能据此断言胜率或战斗回合不变。校场限制整队兵力，武将个人上限不等于整队可出征兵力。

开局预备兵 1200 按两份 5 星 1 级基础带兵量预留；储备上限 6000 可容纳两支满级校场部队（2750 × 2）并留出 500 补兵余量。开局不发武将，首个武将来自主线任务奖励（`1003` 领奖固定给武将）。首轮兵力调整没有改动资源奖励，后续投放调整以上方经济与成长配置基准为准。

预备兵一次练一批，数量不能超过兵营当前等级的单次上限（`EffectType=4`，1–10 级 250–1150，每级 +100），练完进入预备兵，库存达到 `Global.Id=8` 后不能再练。基础训练速度是 `Global.Id=22` 的每兵 8 秒，这是基础耗时，没有建筑加成。一次训练耗时 = 本次数量 × 8 秒：1 级满批 250 人约 33 分钟，10 级满批 1150 人约 2 小时 33 分。兵营主城 3 级可建。主城 6 级需要兵营 3 级，主城 9 级需要兵营 7 级，主城 10 级需要兵营 8 级。骑兵营、弓兵营已删除，存档里这两座建筑没有对应配置。训练加速读 `Global.Id=25`：`value1=3600` 为每次扣除的秒数，`value2.item_id=101` 为消耗道具。`c2s_speedup_soldier` 只传加速次数。练兵单兵资源消耗仍未配置。治疗基础速度是 `Global.Id=23` 的每兵 3 秒，约为练兵的 2.7 倍：1 级医馆满容 250 人（初始 100 + 效果 150）约 12.5 分钟，10 级满容 925 人约 46 分钟。`Global.Id=24` 每兵消耗粮 2、木 2。治疗加速读 `Global.Id=26`：`value1=3600`，`value2.item_id=102`，`c2s_speedup_heal` 只传加速次数。自动治疗是 `SystemOpen.AUTO_HEAL`，主城 4 级后由玩家打开；打开后回城伤兵在队列空闲时按付得起的数量自动开治。治疗到点后用 `c2s_claim_heal` 领取。`c2s_claim_soldier` 领取兵营训练里已经完成的部分，未完成的留在队列里继续。

更新导出文件不等于发布服务器配置。开局奖励只影响新建角色，已有账号的部队、预备兵和伤兵属于存档数据；发布前须核对服务端容量校验及超限存量的处理方案，不应直接清空或截断玩家已获得的兵力。

游戏配置表仓库。`tsv/` 是源表，由 [星图](https://github.com/literwave/vis_conf) 导出为客户端 JSON 和服务端 Lua。

## 目录

| 路径 | 内容 |
|---|---|
| `tsv/` | 配置源表，UTF-8 TSV |
| `client/res/` | 前端导出，JSON |
| `server/res/` | 后端导出，Lua |
| `vis_conf/` | 星图导表工具，submodule，跟踪 `main` |

## 克隆

```powershell
git clone --recurse-submodules git@github.com:literwave/game_common.git
```

如果已经克隆过、`vis_conf/` 是空的：

```powershell
git submodule update --init --recursive
```

## 改表并导出

在 `vis_conf/` 里启动星图，把配置文件目录设为仓库的 `tsv/`。前端导出到 `client/res/`（JSON），后端导出到 `server/res/`（Lua）。工具的安装、编辑和导表规则见 [vis_conf/README.md](vis_conf/README.md)。用 Cursor 改表前，先按 [配置 Cursor](vis_conf/README.md#配置-cursor) 安装 CLI 并在星图里选 Agent 模式。星图仍提示找不到 CLI，或要重装命令行时，按 [重装 CLI](vis_conf/README.md#重装-cli) 只删除 `%LOCALAPPDATA%\cursor-agent` 再装。不要删除 Cursor 编辑器或 `%USERPROFILE%\.cursor`。

图标在表格里显示为缩略图。打开「导出设置」，把「UI 配置目录」设为客户端的 UI 资源目录，例如 `D:\code\game_demo_client\assets\resources\ui`。单元格写成下面这种路径时，会到该目录下找图片：

```json
{
  "Id": 3,
  "Name": "加速令",
  "Icon": "ui/item_icons/speed_up"
}
```

`Icon` 对应 `D:\code\game_demo_client\assets\resources\ui\item_icons\speed_up.png`。扩展名可以不写，末尾的 `/spriteFrame` 也会去掉。

改完后一起提交这三处：`tsv/`、`client/res/`、`server/res/`。不要只提交导出结果。

每个 TSV 前四行是元数据：字段名、数据类型、导出端、字段注释，第 5 行起是数据。导出端为 `both` 的字段会同时出现在前后端；`frontend` 只进 JSON，`backend` 只进 Lua。

## 配置表

| 表 | 说明 |
|---|---|
| `BuildType` | 建筑 id 枚举，与 `BuildingDetail.Id` 一一对应：1主城 `MAIN_HALL` / 2校场 `DRILL_GROUND` / 3聚贤府 `HERO_HALL` / 4兵营 `BARRACKS` / 7医馆 `HOSPITAL` / 8太学 `ACADEMY` / 9城墙 `WALL` / 10农场 `FARM` / 11伐木场 `LUMBER_MILL` / 12铁矿 `IRON_MINE` / 13仓库 `WAREHOUSE` / 14点将台 `RECRUIT` / 15商行 `MARKET` / 16采石场 `QUARRY`；`Enum` 导出为 `BuildTypeEnum` |
| `BuildingDetail` | 建筑；`Type` 1主城/2军事/3资源/4功能/5防御；资源建筑含农场/伐木/铁矿/采石场（`Id=16`，`OutputItem=4` 石料）；`EffectType` 0 为无，其余指向 `EffectType.Id`；兵营 `Id=4` 的 `Effect` 为单次训练上限；主城、太学、点将台、商行为 0；`Icon` 只导出到前端；`Id` 1 为主城（任务 `bid` 对齐） |
| `EffectType` | 建筑效果类型枚举；只收录会读取 `BuildingLv.Effect` 的类型：2出征带兵/3上阵武将/4单次训练/5伤兵收容/7资源产量/8仓库容量/9城防；`Enum` 导出为 `EffectTypeEnum` |
| `BuildingLv` | 建筑等级；粮/木/铁/石消耗、前置与效果值（建造/升级即时完成，无时间）；`BuildingType` 指向 `BuildingDetail.Id`；协议见 `proto/build.proto` |
| `Global` | 全局常量；`Id=1` 初始奖励列表（`value2`，`reward_type`：1道具/3武将/4兵力；当前不含武将），`Id=2` 初始头像（`value1`→`HeadIcon.Id`，创角写入 `_head_icon`），`Id=8` 城内预备/最大兵力（`value1=6000`，含多部队补兵余量），`Id=9` 单频道最大聊天记录条数（`value1`）；联盟相关：`Id=10` 创建消耗令牌数（道具 Id=100），`Id=11` 名称最大长度，`Id=12` 公告最大长度，`Id=13` 宣言最大长度，`Id=14` 申请列表上限；邮件：`Id=15` 单类型最大邮件条数，`Id=16` 默认邮件保留天数（`Mail.ExpireDay=0` 时用）；地图标记：`Id=18` 标记点上限（`value1`，协议见 `world.proto`）；资源地：`Id=19` 占领倒计时秒数（`value1`，击败守卫后起算，到期才完成占领；只有首占在此时发放 `ResLandFirst`，非首占无奖励），`Id=20` 个人占领资源地上限（`value1=30`，已占领数达上限后须放弃再占）；练兵：`Id=22` 基础训练速度（`value1=8`，每兵秒数，不是加成；一次耗时 = 本次数量 × 该值）；治疗：`Id=23` 基础治疗速度（`value1=3`，每兵秒数，一次耗时 = 本次数量 × 该值），`Id=24` 每兵治疗消耗（`value2` 为 `{ item_id, count }`，粮 2、木 2）；加速：`Id=25` 训练加速、`Id=26` 治疗加速（`value1` 为每次扣除秒数，`value2.item_id` 为消耗道具）；伤兵：`Id=21` 伤兵收容初始值（`value1=100`）；实际上限 = `Global.Id=21` + 已建医馆 `BuildingLv.Effect`（未建医馆则仅初始值，超额阵亡）；医馆（`BuildingDetail.Id=7`，`EffectType=5`）负责扩容与治疗，等级扩容 150–825（满级合计 925）；治疗加速见 `Global.Id=26`；行军速度见 `TargetType.Speed`；创建开启条件见 `SystemOpen.CREATE_ALLIANCE`；人数上限见 `AllianceLv` |
| `ChatChannel` | 聊天频道枚举；对齐 `chat.proto` 的 `channel`：1世界/2联盟/3私聊；协议见 `proto/chat.proto` |
| `MailKind` | 邮件类型枚举；对齐 `mail.proto` 的 `mailKind`：1系统/2联盟/3公告 |
| `Mail` | 邮件模板；`Kind`→`MailKind`；协议 `mailId`→`Mail.Id`，实例唯一 id 为 `mailUid`；`Title`/`Content` 中 `%s` 由详情 `detailList` 替换；不配奖励，有奖时发信填协议 `rewardList`；`Icon`/`Sender` 只导出到前端；协议见 `proto/mail.proto` |
| `AlliancePos` | 联盟职位枚举；对齐 `alliance.proto` 的 `pos`：1盟主/2官员/3成员；协议见 `proto/alliance.proto` |
| `AllianceJoinType` | 联盟加入方式枚举；对齐 `alliance.proto` 的 `joinType`：1自由加入/2需审批/3禁止加入 |
| `AllianceLv` | 联盟等级；`MemberMax` 人数上限、`OfficerMax` 官员上限（不含盟主）、`Exp` 升到下一级所需贡献（满级为 0）；`memberMax` 协议字段取当前等级的 `MemberMax` |
| `HeadIcon` | 头像；`HeroId`→`Hero.Id`，获得该武将后解锁此头像；`Global.Id=2` 是创角默认头像，不要求已拥有对应武将；更换见 `user.proto` 的 `c2s_change_head_icon`，只能换成已解锁头像或这枚默认头像 |
| `Hero` | 武将 50 人（2★2 / 3★11 / 4★16 / 5★21，星级按历史地位：五虎与诸葛、郭嘉、荀彧、庞统为 5★，五子良将里张辽 5★、张郃与乐进 4★，潘凤、张让为 2★）；`Resources` / `Icon` / `name` 只导出到前端；`Quality` 与 `Star` 相同；`Camp` 为魏/蜀/吴/群，本版没有 SP，5★只有原有核心；战斗五维：`Attack` 武力、`Hp` 谋略、`Defense` 防御、`Speed` 速度、`Crit` 破坏（与客户端展示一致，非生命/暴击‰）；按职业分化（战士高武、法师高谋、坦克高防、刺客高速/破坏），同星同职业一档，5★武力最高是吕布；`SkillId` 指向自带技 `Skill.Id`（与武将 Id 对齐）；可学战法装在协议 `skillList`（`k`=技能 Id，`v`=等级）；`Soldier` 为 1 级基础带兵（按星级：2★=300 / 3★=400 / 4★=500 / 5★=600）；`Convert` 为已有武将重复获得时转奖励（同任务 `Reward`：`reward_type`/`item_id`/`item_count`，碎片 `item_id=10000+Hero.Id`）；升级经验与等级带兵见 `HeroLv`；装备/卸下/升级技能见 `hero.proto` |
| `HeroLv` | 武将升级；全武将共用；`Exp` 为升到下一级所需经验，满级为 0；`Soldier` 为等级带兵加成（`(Lv-1)*50`，Lv1=0）；单将带兵上限 = `Hero.Soldier + HeroLv.Soldier`（校场 `BuildingLv` Effect 仍约束整支出征上限） |
| `Skill` | 技能/战法；`Icon` 只导出到前端；武将自带技 `Hero.SkillId`→`Skill.Id`（`1001–1050`）；可学战法 `2001–2040`（经技能书投放）；`Trigger` 1主动/2被动/3追击/4指挥；`Limit` 同时装备上限；协议见 `proto/skill.proto`（`skillId`+`skillLv`，无数量；`skillLv=0` 删除），装备/卸下/升级见 `proto/hero.proto` |
| `Item` | 道具；`Id` 1–4 四资源（粮/木/铁/石），`5–99` 预留资源扩展，`100` 令牌（建盟/兑换），`101` 训练加速、`102` 治疗加速（秒数和消耗道具读 `Global.Id=25/26`，协议只传加速次数），`103` 点将符（招募），`1001` 迁城令，`2001–2040` 技能书（`Kind=10`，`useParams.skill_id`→`Skill.Id`，使用后习得该技能并带等级），`11001+` 武将碎片（`Id=10000+Hero.Id`，`useParams.hero_id`）；`Kind` 1粮草/2木材/3铁矿/4石料/5加速/6特殊/7令牌/8武将碎片/9点将符/10技能书；`Quality` 品质（只导出到前端；碎片对齐武将 `Star`）；`Icon`/`Desc`/`Quality`/`GetWay` 只导出到前端，tips 用 `Name`、`Icon`、`Quality`、`Desc`，`GetWay` 为获取途径（多项用顿号分隔，没有投放则留空）；建筑无耗时，无建造加速；协议见 `proto/item.proto`（`req_all_item_data` 拉取快照，`sync_item_data` 单条同步） |
| `Lottery` | 抽卡；`Id=1` 单抽 / `Id=10` 十连；`CostList` 消耗点将符（`item_id=103`）；`CommonPools`/`HeroPools` 为带 `weight` 的奖励列表（同 `reward_type`：1道具/3武将）；抽奖先按两池 `weight` 总和选池，再在池内加权；约 85% 普通（资源/令牌/加速/碎片/技能书）+ 15% 武将（池内约 3★43% / 4★30% / 2★14% / 5★12%，同星权重相同）；`CommonPools` 含部分可学战法书（`2001+`）；`RateList` 只导出前端，供「卡池概率」弹窗展示（`name`/`star`/`rate`，`rate` 为相对单次抽奖的万分比，合计 10000；`star=0` 表示普通奖励） |
| `ReportInfo` | 后台域名和端口 |
| `ServerGroup` | 服务器群组与后台 ID |
| `SystemOpen` | 系统开启；`Cond.level` 为主城等级。1 级：`HEAD_ICON` 更换头像、`BAG` 背包、`MAIL` 邮件、`CHAT` 聊天、`ACTIVITY` 活动、`RECRUIT` 点将、`HERO` 武将、`MARCH` 出征、`WAR_REPORT` 战报（主线在升到 2 级的引导里就要用，不延后）。3 级：`TRAIN` 练兵（兵营）、`SKILL` 战法、`MAP_MARK` 地图标记。4 级：`HEAL` 治疗、`AUTO_HEAL` 自动治疗（与医馆可建等级相同；打开后回城伤兵按付得起的数量自动开治，协议 `c2s_set_auto_heal`）、`JOIN_ALLIANCE` 加入联盟。5 级：`CREATE_ALLIANCE` 创建联盟、`ATTACK_CITY` 攻城、`RANK` 排行榜。8 级：`MARKET` 商行 |
| `Errcode` | 错误码枚举；后端下发 `Id`，前端用 `Msg` 提示；`Name`/`Msg` 只导出到前端 |
| `EntityType` | AOI 实体类型枚举；对齐 `world.proto` 的 `entityType`：1主城/2行军部队/3怪物组/4资源地/5联盟城池；主城实体带 `name`（玩家名/城名）、`level`（主城建筑等级 `BuildingDetail.Id=1`，非角色等级），改名/升级走 `s2c_aoi_update`；联盟城池 `ownerId=0`，`allianceId` 为占领联盟（0 中立），`cfgId=cityType*100+level`，城防和队数走 `proto/city.proto` |
| `TargetType` | 行军目标类型枚举；对齐 `world.proto` / 战报 `targetType`：1回城/2打怪/3占领资源地/4移动/5攻打城池/6调动；`Speed` 为该类型行军速度（每秒移动格数，`number`，用于按路径长度算 `endTime`；回城 1.0，调动 1.2，其余 0.6）；调动是普通行军的 2 倍，对齐三战调动速度 +100%，只开到本盟已占领的城，`targetId` 为城池实体 id，不战斗，到达后行军保留且停在该城，不进入守军；占领资源地击败守卫后进入倒计时（`Global.Id=19`），到期完成占领；首占奖励也在此时发放；攻打城池须已入盟，`targetId` 为城池实体 id，多个联盟可同时打同一座城；打开行军界面用 `World.c2s_req_march_route` 预览路线和耗时，不出发 |
| `TroopState` | 部队状态枚举：0在城/1行军/2停留/3采集/4攻城中 |
| `ReportType` | 战报类型枚举；对齐 `report.proto` / `battle.proto` 的 `reportType`：1打怪/2攻打玩家/3防守/4占领资源地/5攻城 |
| `RankType` | 排行榜类型枚举；对齐 `rank.proto` 的 `rankType`：1战力/2主城等级/3歼敌/4联盟战力；协议见 `proto/rank.proto`（打开时拉取，无实时推送） |
| `Rank` | 排行榜配置；`Id` 与 `RankType.Id` 相同；`RankMax` 为该榜上榜人数上限 |
| `MainTask` | 主线任务；`NextId` 衔接下一任务，铺到主城 10 级；目标按城建消耗排布，奖励只补下一档的一部分；`Cond` 为 `{ type, ...参数 }`；`Icon`/`Desc`/`Jump` 只导出到前端；协议见 `proto/task.proto`（`taskType=1`） |
| `DailyTask` | 日常任务；每日重置；资源目标按开服库存量级；字段同主线但无 `NextId`；协议 `taskType=2` |
| `WeekTask` | 周常任务；每周重置；登录、招募、出征和四资源囤积都高于单日日常；字段同日常；协议 `taskType=3` |
| `Activity` | 大活动；`OpenList` 为 `{ kind, sub_id, time }`，`kind`→`ActivityKind.Id`，`sub_id` 是该种类子活动表的 `Id`，`time` 为这条子活动的开启时间；一个大活动可配多条，同一类也可开多个；子活动表不回写大活动 id；协议见 `proto/activity.proto`（列表只带开关和时间；本服交互用 `c2s_req_activity_interact`，请求和回包都是一条 `p_activity_interact`） |
| `ActivityKind` | 活动玩法模板枚举：1签到/2冲榜/3招募/4增产/5充值/6在线/7兑换；签到的内容表是 `SevenDaySign`；`Enum` 导出为 `ActivityKindEnum` |
| `SevenDaySign` | 七日签到子活动；一行一个子活动，`Id` 为子活动 id，由 `Activity.OpenList` 在 `kind=1` 时用 `sub_id` 引用，表内不存大活动 id；`Rewards` 为 `{ day, reward }`，`reward` 同任务奖励 |
| `Monster` | 怪物单位；战斗五维对齐武将（武力/谋略/防御/速度/破坏）；`Soldier` 兵力、`Power` 战力（`Soldier*(Attack+Defense)/100`，四舍五入到 10）；1 级怪兵力与开服 5★满编同级，需数个回合，10 级与首领明显更高；`Id` 21–28/31–38/41–48 是 1–8 级城池守军（刀盾/弓手/校尉），校尉兵力对齐同级地图贼寇单兵，刀盾、弓手略低，只被 `City.Team` 引用，不进地图刷新；`SkillId` 可选；`Icon`/`Desc` 只导出到前端 |
| `MonsterGroup` | 怪物组（地图贼寇/山寨/首领）；`Type` 1贼寇/2山寨/3首领；`Monsters` 为 `{ mid, pos }` 阵容（`mid`→`Monster.Id`）；`Reward` 同任务奖励格式；`Refresh` 刷新秒数；`OpenCond` 如 `{ level = 1 }`；打怪战报/回放见 `proto/report.proto`，战斗流程见 `proto/battle.proto` |
| `CityType` | 城池类型枚举：1县城/2郡城/3关隘/4州府；同级共用一套守军模板，队数随类型增加，关隘同级比郡城队数更多 |
| `City` | 城池；key 为 `Type` + `Level`（1–8 级，`Type`→`CityType`）；归属是联盟，玩家个人不占领；`Durability` 为城防；`Team` 是一支守军（刀盾/校尉/弓手，`{ mid, pos }`，`mid`→`Monster`），强度约等于同级一只贼寇组；`TeamCount` 是这支模板要打多少队（界面按单队 × 队数；1 级县城 2 队，8 级州府 12 队）；`RankReward` 一列配前 3 名，每项为 `{ rank, reward }`，`reward` 同任务奖励，第 4 名及以后没有，城破时按本次攻城对守军的伤害排名发奖，所有打过的人排在一起；打掉最后一队的玩家所属联盟获得归属；前三名资源按各城类型与等级配置独立预算，保留约 50%/30%/20% 的名次分配，本轮四资源奖励整体收紧为原值 20%，与资源地首占奖励不再固定相等；没有开启条件，也没有首占奖励；`Desc` 只导出到前端；协议见 `proto/city.proto`（行军走 `TargetType.ATTACK_CITY`）；`p_city_info.deployCount` 是已调动到达并停在该城的部队数，城池界面用它显示调动人数，守军不计在内 |
| `ResLandType` | 资源地类型枚举；对齐 `ResLand.Type`：1粮田/2林场/3铁矿/4石场（产出对应 Item 1/2/3/4） |
| `ResLand` | 资源地；`Id=Type*100+Level`；产出道具由 `Type`→`ResLandType` 决定；`Capacity`/`GatherSpeed` 为占领后采集；`MonsterGroups` 占领时等权随机守卫（低级地不抽高一级怪组，如 3 级地仅 `2/3`）；击败守卫后进入占领倒计时（`Global.Id=19` 秒），到期才完成占领；个人同时占领上限见 `Global.Id=20`；没有每次占领奖励；`OpenCond` 如 `{ level = 1 }`；行军 `TargetType=OCCUPY_RES_LAND`；`Desc` 只导出到前端 |
| `ResLandFirst` | 资源地首占奖励；key 为 `Type` + `Level`（`Type`→`ResLandType`）；只在占领倒计时结束时发放，同类型同等级仅首次，非首占无奖励 |
