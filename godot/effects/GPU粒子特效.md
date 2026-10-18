# GPU 粒子特效（GPUParticles3D）

特效的种类与设计原则，以及 GPUParticles3D 从材质到显示的完整配置。

## 特效种类

texture 纹理特效、particle 粒子、mesh 网格、flipbook（本质是逐帧）、shader 着色器、hybrid 混合。

## 设计原则

- gameplay：服务于玩法
- timing 时机：预备动作蓄力 → 高潮 → 消散
- shape 造型、contrast 对比度、color 色彩

## GPUParticles3D 关键配置

- ParticleFlags：打开即可沿 Y 轴对齐（AlignY）、Y 轴旋转、禁用 Z 轴
- Process Material：用普通 shader 就没有动态效果了；用 ParticleProcessMaterial 可以设置粒子生成的各种步骤、Accelerations 加速等
- Display 决定怎么显示，可按速度方向缩放
- DrawPasses > Pass1：加上 mesh 才开始生成，一般用 QuadMesh
- DrawPass 中指定的 mesh 如果带了材质，GeometryInstance3D > material_override 会覆盖它，优先使用这里的材质

## 材质与混合

- StandardMaterial3D：引擎做好的成品 PBR 材质，不需要写代码。发射物本身的材质要透明就需要混合模式（Transparency）；Shading Mode 设为 Unshaded 让物体不受光照影响
- ShaderMaterial：空白壳子，绑定一段自定义 shader 代码，完全自己控制渲染逻辑，同样可设 Unshaded
- blendMode：Mix 透明边缘会有点黑；Add 模式就比较自然
- WorldEnvironment 需要设置全局辉光

## 随寿命变化

- scale Curve：X 轴固定比较小，就在横向压缩；Y 从大到小，纵向先大后消失；X+Y 合起来变成竖条，配合 ParticleFlags > AlignY 就会像箭一样指向运动方向。AlignY 意思是将物体的 Y 轴指向速度方向，想象坐标轴被粒子带着动（scale Curve 的 Z 轴好像没什么用）
- ColorRamp：渐变从左到右，使粒子随寿命变化改变颜色
- 开启 Vertex Color Use As Albedo：粒子输出这个渐变颜色，传给渲染材质当固有色

## 位置与坐标

- 粒子相对世界的位置：默认放出来之后就固定世界坐标，如果要跟随，用 Drawing > LocalCoords
- Node 节点做父节点会断开坐标链条，使它的子节点变成原点

## Blender 建模做特效的注意

- 导出之前需要把 UV 调整好，没调整的话有贴图时不会均匀分布，同时注意不要拉伸。除非在 Blender 里把贴图都画好对齐，但一般特效的贴图都是直接生成的随机噪点，容易分不清是否拉伸，和预想的效果有区别
- 模型原点要在中心或必要的位置，不然缩放、旋转、偏移都会有影响
