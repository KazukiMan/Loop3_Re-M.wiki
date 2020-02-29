这里记录了对于config的全部修改，以提供后期维护的便利

#### twilightforest.cfg
>     B:adminOnlyPortals=true

将false改为了true，只有管理员能够打开进入暮色的入口

#### leveluphp.cfg
>     I:deathXpPenaltyBase=10

将=20改为了=10，初始生命值为10点5颗心

>     I:hpPerLevel=1
将=2改为了=1，每特殊等级仅提升1点血

>     I:maximumLevel=70
将最高等级从=15改为了=70，即总共可以提升70点血35颗心，角色最高血量为80点40颗心

#### ice_and_fire.cfg
>     S:"No-Drop Blocks from Dragon Block Breaking" <
>     minecraft:stone
>     minecraft:dirt
>     minecraft:grass
>     minecraft:sand
>     minecraft:gravel
>     minecraft:sandstone
追加: minecraft:sand, minecraft:gravel, minecraft:sandstone 龙破坏后不会掉落沙子/沙砾和砂石

#### Building Gadgets.cfg
>     B:"Powered by Forge Energy"=False

将小帮手使用能量=True改为了使用耐久=False，毕竟在我服的设定而言已经没有科技了
#### Blocked items
>     erebus:portal_activator

盖亚权杖已经被ban，以控制玩家无法前往混沌之地

>     candymod:teleporter

魔法糖果已经被ban，以控制玩家无法前往糖果世界


