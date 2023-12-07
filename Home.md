# **Egret UI Editor**
## 本篇主要内容
 1.  Egret UI Editor 使用说明，
 2.  Skin添加
##  简介
Egret UI Editor是一款开源式的2D游戏开发代码编辑软件，该软件可以帮助用户轻松完成2D游戏开发的各种工作，使游戏开发更加简单方便，软件界面简单，功能键清晰，满足用户对各种2D游戏开发功能的需求，有效提高游戏开发效率。

Egret UI Editor绿色版编辑器的主要功能是可视化地编辑Egret项目中的Exml皮肤文件。编辑方法包括但不限于拖放。
它用于在开发HTML5游戏时编辑网页。直观的操作可以让你更直观的看到网页修改的效果，更方便的调整。
这款网页编辑器免费版为用户提供了可视化界面编辑功能，用户可以在游戏中可视化编辑Exml皮肤，编辑代码并预览皮肤。支持可视化拖放操作，方便高效地管理游戏素材，灵活定制分组加载规则，快速完成资源配置文件。
![image](https://github.com/HalenW/egret-engine/assets/10172747/6e22aa3d-c540-43db-be2f-3e5c7ce5ce3c)

##  软件特色
###  1、可视化界面编辑
可以对游戏中的 Exml 皮肤进行可视化编辑、代码编辑和皮肤预览，集成三个功能于一体的混合编辑器
###  2、集成资源管理器
通过可视化的拖拽操作，轻松高效地管理游戏素材，灵活定制分组加载规则，快速完成资源配置文件
###  3、可视化动画编辑
通过设置关键帧，即可自动创建补间动画，实现各种酷炫的界面动画效果

##  功能介绍
### 1、资源管理器
![image](https://github.com/HalenW/egret-engine/assets/10172747/459578a4-34ca-47e6-b551-8c91aed74f32)

资源管理器面板可以用来浏览和管理项目中的 EXML 皮肤文件
打开、创建、删除文件或文件夹，或者重命名
通过拖动来移动文件或文件夹
可以使用右键菜单来查看所有的操作
注：您可以通过快捷键 Ctrl+P / ⌘+P 呼出打开文件的快捷面板。⌘

### 2、界面编辑器
![image](https://github.com/HalenW/egret-engine/assets/10172747/7b7601bb-b3c0-481d-873e-1e665d21b142)

可以编辑界面，制作动画，修改Exml源码，以及预览界面最终效果

### 3、图层
![image](https://github.com/HalenW/egret-engine/assets/10172747/486cb42f-6269-4272-955d-0830f46423aa)

图层面板可以通过拖拽来改变界面中元素图层的上下层级关系

### 4、资源库
![image](https://github.com/HalenW/egret-engine/assets/10172747/ac3f2081-869d-4d1d-bc4d-94a7c4b52ba9)

通过资源库面板 ，可以将资源素材拖拽到页面场景中去，通过下方的搜索资源框，输入文件名，可以快速查找资源

### 5、组件
![image](https://github.com/HalenW/egret-engine/assets/10172747/b04700fb-cc66-4f06-9912-514074001ea1)

通过组件面板，可以将默认的控件和自定义组件，拖拽到页面场景中去

### 6、属性控制
![image](https://github.com/HalenW/egret-engine/assets/10172747/7f701252-b717-4715-8fe5-3f0308f9e270)

属性控制面板，可以调节对应元素的各个属性

## 使用方法
### 1、EgretLauncher 创建网页项目
![image](https://github.com/HalenW/egret-engine/assets/10172747/ebdd2e42-cf67-43e8-8b87-affa14921421)

### 2、用该软件打开项目
![image](https://github.com/HalenW/egret-engine/assets/10172747/6672d82e-72ed-4cb1-943e-fad719305267)

### 3、创建场景
将场景创建在Resource/Eui_skins/目录下
创建场景Resource/Eui_skins/Myskins/StartSceneSkin.Exml
配置场景显示内容（场景、控件、约束、尺寸位置）
![image](https://github.com/HalenW/egret-engine/assets/10172747/60c20bb9-1b4e-42b1-b3a9-7664f2e5da8c)

### 4、命令运行项目 
Run -A
发现项目无法显示场景,需要在代码中引用场景
### 5、引用场景（皮肤）
两种方式的区别在于，组建的创建加载过程不同。
具体参照官方：[EUI customizeSkin](https://github.com/egret-labs/egret-docs/tree/master/extension/EUI/skin/customizeSkin)

1. 方法一 加载文件

创建引用场景类 Eui-Demo/Src/StartScene.Ts 具体代码
![image](https://github.com/HalenW/egret-engine/assets/10172747/39978153-153a-4b02-9488-7c4109268537)
`
class TestMySkin extends eui.Component implements eui.UIComponent{

    constructor(){
        super();
    }

    protected partAdded(partName: string, instance: any): void {
        super.partAdded(partName, instance);
    }

    protected childrenCreated(): void {
        super.childrenCreated();
    }
}
`
这个时候你可能急着去运行项目了，发现没什么Luan用，不报错也不展示
因为你没在Main.Ts引用使用这个场景
This.AddChild(New StartScene());

![image](https://github.com/HalenW/egret-engine/assets/10172747/314b1c4e-fcd7-4fe0-b112-0f54dffe5f8b)


2. 方法二 通过Theme主题管理使用

创建引用场景类 Demo/Src/StartScene.Ts 具体代码
![image](https://github.com/HalenW/egret-engine/assets/10172747/b7a2a461-1082-4061-b7b0-c882fd121fd9)

这个时候你可能急着去运行项目了，发现没什么Luan用，不报错也不展示
因为你没在Main.Ts引用使用这个场景
This.AddChild(New StartScene());
然后运行还是不显示，因为没有绑定场景
绑定方法为修改Resource/Default.Thm.Json 配置文件
![image](https://github.com/HalenW/egret-engine/assets/10172747/d43c5f65-2f17-4c5e-8797-2bd30008fd79)

`
class TestMySkin extends eui.Component implements eui.UIComponent{

    constructor(){
        super();

        this.skinName = "resource/eui_skins/Myskins.exml";
    }

    protected partAdded(partName: string, instance: any): void {
        super.partAdded(partName, instance);
    }

    protected childrenCreated(): void {
        super.childrenCreated();
    }
}
`


### 6、运行项目
命令：Egret Run -A
来吧，展示（可以用该软件工具进行调试）
![image](https://github.com/HalenW/egret-engine/assets/10172747/9566cd14-c50e-41b5-af5c-799ec93adad9)

### 7、可能问题
当创建场景时没有创建在Resource/Eui_skins/这个目录下，而是创建在了Resource/这个目录下，创建为Resource/My_skins/MySceneSkin.Exml，这个时候我们在Egret UI Editor软件中无法看到我们创建的场景
解决方法（配置 Properties.Json 文件）
![image](https://github.com/HalenW/egret-engine/assets/10172747/41cbeece-31b8-4757-9aef-4870fe4ccf83)

`
  "eui": {
     "exmlRoot": [
      "resource/eui_skins",
      "resource/my_skins"
    ]
  }
`

这个时候我们就能看见场景了
![image](https://github.com/HalenW/egret-engine/assets/10172747/bd9bb640-1fad-4241-b9c2-53a58685166d)

## 注意事项
UI Editor 用来处理 Lanucher 创建的EUI 项目； 

[详细使用参照官方](https://github.com/egret-labs/egret-docs/tree/master/extension/EUI/skin/)

如下：添加在 Resource  和  resource/eui_skins  区别
![image](https://github.com/HalenW/egret-engine/assets/10172747/307e9da8-7b1f-47d2-9582-19d338bd22ac)![image](https://github.com/HalenW/egret-engine/assets/10172747/49edbb3e-6133-4870-9ba3-3b07a625b1af)


