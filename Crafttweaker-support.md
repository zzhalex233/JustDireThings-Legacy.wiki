## 导入

```zenscript
import mods.justdirethings.Goo;
import mods.justdirethings.UpgradeStation;
```
## 凝胶扩散配方
### 普通扩散配方：

```zenscript
Goo.addSpread("recipeName", <inputBlock>, <outputBlock>, 凝胶等级(最低), tick);
Goo.addSpread("recipeName", <inputBlock>, <outputBlock>, 指定凝胶方块, tick);
```
### 指定凝胶级别：
#### 列：黑曜石被被4级及以上凝胶感染为煤炭块
```zenscript
Goo.addSpread(
    "obsidian_to_coal_block_tier4", // 配方名
    <minecraft:obsidian>, // 输入
    <minecraft:coal_block>, // 输出
    4, // 最低等级，未注册新凝胶时默认1-4
    2400 // 时间/tick
);
```
### 指定特定凝胶方块：
```zenscript
Goo.addSpread(
    "bedrock_goo_obsidian_to_coal_block",
    <minecraft:obsidian>,
    <minecraft:coal_block>,
    <minecraft:bedrock>, //指定基岩作为方块，需提前注册为凝胶
    2400
);
```
### 矿词扩散配方
用于批量匹配一类方块，例如原木，矿石等：
```zenscript
Goo.addSpreadTag("recipeName", "OreDic", <outputBlock>, 凝胶等级(最低), tick);
Goo.addSpread("recipeName", "OreDic", <outputBlock>, 指定凝胶方块, tick);
```
#### 例：任意原木被1级及以上凝胶感染为湿润耕地：
```zenscript
Goo.addSpreadTag(
    "logs_to_moist_farmland", // 配方名
    "logWood", // 矿词
    <blockstate:minecraft:farmland:moisture=7>, // 输出湿润耕地
    1,
    2400
);
```
### 自定义凝胶
注册一个自定义凝胶方块：
```zenscript
Goo.registerGoo(<gooBlock>, level, <food>);
Goo.registerGoo(<gooBlock>, level, [<food1>, <food2>]);
```
要求：
凝胶方块必须是有效的非流体方块;
等级必须大于等于 1;
必须至少提供一个食物。
#### 例：把基岩注册成99级凝胶：
```zenscript
Goo.registerGoo(
    <minecraft:bedrock>,
    99,
    [<minecraft:sugar>, <minecraft:rotten_flesh>] // 食物
);
```

## 流体配方
物品丢进源流体后，把该流体变成另一个方块/流体：
```zenscript
Goo.addFluidDrop("recipeName", <inputLiquid>, <outputBlock>, <catalyst>);
```

例：鸡蛋丢进水，水变成钻石块：
```zenscript
Goo.addFluidDrop(
    "egg_water_to_lava",
    <liquid:water>,
    <minecraft:diamond_block>,
    // <liquid:lava> 也支持流体输出
    <minecraft:egg>
);
```
## 升级台配方
### 无模板配方(双物品合成)：
```zenscript
UpgradeStation.addRecipe("recipeName", <inputItem1>, <inputItem2>, <outputItem>);
```
### 带模板配方(三物品合成)：
```zenscript
UpgradeStation.addRecipe("recipeName", <inputItem1>, <inputItem2>, <inputItem3>, <outputItem>);
```
例：铁剑+铁剑+钻石，合成锋利I木棍：
```zenscript
UpgradeStation.addRecipe(
    "iron_swords_diamond_to_sharpness_stick",
    <minecraft:iron_sword>,
    <minecraft:iron_sword>,
    <minecraft:diamond>,
    <minecraft:stick>.withTag({ench: [{id: 16 as short, lvl: 1 as short}]})
);
```
## 移除配方
```zenscript
Goo.removeSpread("recipeName");
// Goo.removeSpread("raw_blazegold_ore-goospread"); 删除金块→粗烈焰金矿簇
Goo.removeSpread(<minecraft:obsidian>);
Goo.removeSpreadTag("logWood");

Goo.removeFluidDrop("recipeName"));
// Goo.removeFluidDrop("egg_water_to_lava"); 删除刚事例中注册的配方
Goo.removeFluidDrop(<liquid:water>, <minecraft:egg>);

UpgradeStation.removeRecipe("recipeName"));
// UpgradeStation.removeRecipe("tier_blazegold_sword")); 删除烈焰金剑升级工作台配方
UpgradeStation.removeByOutput(<minecraft:stick>);
```