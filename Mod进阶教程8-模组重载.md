# 模组重载/热更新

为了更快的开发, NML提供了简单的模组部分重载功能, 你可以在游戏运行时修改模组代码, 并且使得立即生效.

## 限制范围

- 修改函数, 不可修改函数的定义, 只能修改函数内部的代码
- 添加函数, 实验性功能, 可能添加失败

## 使用方法

1. 为你的Mod主类实现[`IReloadable`](https://github.com/WorldBoxOpenMods/ModLoader/blob/master/api/IReloadable.cs)接口
2. 运行游戏
3. 在`IReloadable::Reload`方法中实现你的重载逻辑
4. 为你需要热更新/添加的函数添加[`Hotfixable`](https://github.com/WorldBoxOpenMods/ModLoader/blob/master/api/attributes/HotfixableAttribute.cs)特性(`IReloadable::Reload`也可以是`Hotfixable`的函数)
5. 打开模组列表, 点击你的模组的重载按钮

## 注意

- 保证你的Reload方法不会重复添加键值对(特指`Dictionary::Add`), 尽量保证覆写而非添加, `AssetLibrary<T>::Add`是安全的.
- 你可以在运行时给函数添加/删除`Hotfixable`特性