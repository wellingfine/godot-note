# Shader 基本语法

[https://godotshaders.com/](https://godotshaders.com/)

![[Pasted image 20261018155518.png]]

首行指定shader类型：

 shader_type canvas_item/spatial/particles;

2d游戏/3D游戏/粒子

常用数据类型

float 需要指定 float x=1.0; 不会自动转类型

int bool vec2 vec3 vec4

sampler2D 2d纹理

varying vec2  xxx; // 定义shader内部的通道，即可以在3个函数 vertex/fragment/light 使用的变量，但注意它是顺序用的，不能由fragment传到vertex

vec4 sprite = texture(TEXTURE, UV); // 采样原图颜色

discard // 弃置当前像素，不进行渲染（直接变成完全透明/被挖空）

如果要外层控制，使用 uniform

uniform float xxname: source_color=vec4(1.0,0.0,0.0,1.0)

source_color 在IDE打开一个颜色选择器

hint_range(0.0,1.0) IDE限制范围

核心函数

void vertex(){ //顶点计算，用于改变形状、位置、大小

...

VERTEX=vec4() ;//最终输出到VERTEX 这个顶点

}

void fragment(){ //片元计算

用于改变颜色、纹理、材质本身外观

...

COLOR=vec4(); // 输出

}

void light(){

// 计算光照，每个像素作用执行一次

改变物体对光线的反应、阴影，明暗过渡

}

内置变量：

UV vec2  当前的UV 0,0 到 1,1

TIME float 游戏运行总时间s，

TEXTURE 当前节点自带图片纹理

内置函数

sin mix smmothstep length  和UE差不多了

使用这里visual shader 可以选3种模式

![[Pasted image 20261018155538.png]]

C# 设置参数：

var a = GetNode<Sprite2D>("Sprite2D");

        var b = (ShaderMaterial)a.Material;

        // 4维用Color,3维用Vector3

        b.SetShaderParameter("AColor", new Color(1f, 0f, 0f, 1f)); // RGBA格式

        b.SetShaderParameter("AColor", new Vector3(0, 1, 0)); // 都可以

将写好的工具函数保存为 xxx.gdshaderinc ，就能在shader 文件中导入复用

 #include "res://shader_lib.gdshaderinc"

fragment 内不能写return ;就是没有提前退出，必须要全部逻辑都跑完？要不就用discard

但discard 是直接丢掉当前的值，相当于返回一个透明色 COLOR.a=0

或者用if 搞个长长的分支