# 装备? 物品和效果!

在这一节, 将会介绍Maxim写出来的非常神奇(乱且恶心人)的一类——`ItemAsset`及其衍伸. 看这一节的长度就知道了.

单看`ItemAsset`, 与其他的`Asset`没什么区别, 但考虑其同时应用于
`ItemAccessoryMaterialLibrary`, `ItemArmorMaterialLibrary`, `ItemLibrary`, `ItemModifierLibrary`, `ItemWeaponMaterialLibrary`. 

具有多重含义, 将各种材料, 装备, 装备修饰符统一视为`ItemAsset`, 看似巧妙, 实际上导致了大量的语义不一致和字段冗余.

这一节将会逐个解释各个`Item.*Library`中的`ItemAsset`

## 概览

正如前面所说的, 各种材料, 装备, 装备修饰符被统一视为`ItemAsset`. 这里将会介绍其共同点.


## 作为饰品材料

## 作为防具材料

## 作为武器材料

## 作为装备修饰符

## 作为物品