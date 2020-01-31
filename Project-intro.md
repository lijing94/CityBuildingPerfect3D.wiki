# Unity script API 常用

## Vector3
 
# 游戏文件用途

## SceneTown 主文件

Function:显示地面网格

实现:ground.gameObject 的网格渲染器 meshrender

Ground是个网格Cell,用来移动建筑的

绿色的草地叫Terrain

隐藏网格(亮度alpha 从0.3->0)

`BETween.alpha(ground.gameObject, 0.1f, 0.3f, 0.0f);`

显示网格(亮度alpha 从0->0.3)

`BETween.alpha(ground.gameObject, 0.1f, 0.0f, 0.3f);`

##  BETween 实现所有的补间动画,包括各种UI,建筑移动时地面网格grid,

动画时间(duration) 

## BEGround 实现建筑物的移动/判定/地面网格绘制




