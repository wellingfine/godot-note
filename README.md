# godot-note

个人学习笔记（AI含量80%），分为两个相互独立的部分：

| 部分 | 目录 | 内容 |
| --- | --- | --- |
| Godot 学习笔记 | [`godot/`](./godot) | Godot 引擎相关的笔记、示例脚本（GDScript / C#）、场景与节点用法 |
| C# 学习笔记 | [`csharp/`](./csharp) | C# 语言与 .NET 相关的笔记、示例代码、最佳实践 |

写入笔记的同时，如果有新增类目，需要更新目录

## 目录结构

```
godot-note/
├── godot/              # Godot 学习笔记（29 篇）
│   ├── signals/        信号与事件（3 篇）
│   ├── nodes/          节点与场景用法（6 篇）
│   ├── animation/      动画（2 篇）
│   ├── input/          输入（1 篇）
│   ├── ui/             界面布局与主题（2 篇）
│   ├── shaders/        着色器（2 篇）
│   ├── effects/        特效与粒子（1 篇）
│   ├── physics/        3D 与物理（2 篇）
│   ├── multiplayer/    多人同步（1 篇）
│   ├── export/         导出与发布（1 篇）
│   ├── scripts/        C# 脚本套路（1 篇）
│   ├── tooling/        工具链与 IDE（6 篇）
│   ├── misc/           综合杂记（1 篇）
│   └── README.md       分部索引
├── csharp/             # C# 学习笔记（3 篇）
│   ├── basics/         语法基础（2 篇）
│   ├── tooling/        工具链与 IDE（1 篇）
│   └── README.md       分部索引
├── AGENT.md            # 维护约定（AI 写笔记时必须遵守）
└── README.md           # 本文件（全站总索引）
```

## 全部文章目录

### Godot（[分部索引 »](./godot)）

| 分类 | 笔记 | 内容 |
| --- | --- | --- |
| signals/ | [CSharp信号基础.md](./godot/signals/CSharp信号基础.md) ⭐ | `[Signal]` 从零到用：为什么需要信号、最小可用示例（声明/发射/订阅/退订）、`SignalName` 与 `EmitSignalXxx` 都是源码生成器产物、名字推导规则、发射方法是 `protected` 要包一层对外发射口、四条硬性规则（`GD0201/0202/0203/GD0001`）、Autoload 事件总线完整写法、IDE 标红与重命名的坑 |
| signals/ | [event与信号选型.md](./godot/signals/event与信号选型.md) | 用 `[Signal]` 还是原生 `event`：默认用 event，只在跨 GDScript、要编辑器连线、订阅内置节点事件时用信号；`BodyEntered +=` 写法；编辑器连线 + 代码订阅导致回调触发两次的坑 |
| signals/ | [信号发射链路.md](./godot/signals/信号发射链路.md) | 发射一次信号走了多远：dump 源码生成器真实产物、`int→Variant` 装箱 → 跨 C#/C++ → 引擎 → 拆箱的七步链路与开销、性能量级判断；C# 侧 `+=` 只是委托 `+=`，不走引擎 Connect，编辑器 / `IsConnected()` 看不到 |
| nodes/ | [节点路径与GetNode.md](./godot/nodes/节点路径与GetNode.md) | C# 取节点的全部姿势：绝对路径与 `/root`、相对路径与 `..`、场景唯一名 `%`、`[Export]` 拖引用、`GetParent/GetChild/FindChild/Owner`、`GetTree().Root` 与 `CurrentScene`、分组；`GetNode` 返回 null 而非抛异常、`_Ready` 取兄弟节点的时序坑 |
| nodes/ | [节点操作.md](./godot/nodes/节点操作.md) | 场景加载与切换流程：`GetTree()` 返回 SceneTree、`.Root` 是根节点、`ChangeSceneToPacked` 换场景；`PackedScene` 加载进内存 → `Instantiate` 实例化成 Node → `AddChild` 挂到树上；拖节点到文件夹也能存成新场景；`%` 场景唯一名；元数据（metadata）运行时 get/set 标记专用数据 |
| nodes/ | [Timer冷却.md](./godot/nodes/Timer冷却.md) | Timer 节点做射击冷却：`wait_time` + `one_shot` 配置、`IsStopped()` 当门锁、`Start/Stop/TimeLeft/Paused` 与 Timeout 信号；对比手动累加 delta 与常见踩坑 |
| nodes/ | [3D朝向与Basis.md](./godot/nodes/3D朝向与Basis.md) | 3D 方向约定：为什么「前」是 -Z；Basis 是旋转+缩放矩阵、轴取列；Basis/GlobalBasis、Position/GlobalPosition 对照表；`GlobalPosition += -GlobalBasis.Z.Normalized() * speed * delta` |
| nodes/ | [3D局部坐标与父级旋转.md](./godot/nodes/3D局部坐标与父级旋转.md) | 3D 局部坐标系与父子变换翻转：glb 导入的 180° 补偿旋转导致 Marker3D 的 -Z 朝后、子弹朝向反了；.tscn 的 Transform3D 行列读法、Use Local Space 排查、GlobalTransform 赋值 |
| nodes/ | [GridMap与MeshLibrary.md](./godot/nodes/GridMap与MeshLibrary.md) | GridMap 与 MeshLibrary：GridMap 只认 `.tres`（积木清单），`.tscn` 只是生成它的源场景、运行时无用且不进导出包；编辑器摆赛道全流程（Select/Erase、Q/E 旋转、`cell_size` 匹配地块模型）、运行时 `SetCellItem`/`GetCellItem` C# API；「源场景引用已删 glb 导致重新生成失败」「cell_size 不匹配出现缝隙」等坑、判断资源有没有用的方法 |
| animation/ | [AnimationTree一次性动画.md](./godot/animation/AnimationTree一次性动画.md) | AnimationTree 播放一次性动画：OneShot 的 0 号口常态 / 1 号口插播、动画名是 `库名/动画名`、`parameters/OneShot/request` 的 None/Fire/Abort、C# `Set()` 写法与命中→Mob→BatModel 调用链；Active 默认关闭的坑 |
| animation/ | [骨骼动画.md](./godot/animation/骨骼动画.md) | AnimationTree 与骨骼动画：AnimationPlayer 挂到 AnimationTree、TreeRoot 五种类型（`NodeBlendTree/NodeBlendSpace1D/2D/NodeStateMachine` 等）、按部位混合（边跑边攻击）；`BoneAttachment3D` 放 Skeleton3D 下选骨骼定位挂点（调位置时关 AnimationMixer > Active 让动画停下）；动画上创建函数调用（类 UE 事件通知）；`ManageAnimations` 加动画库、自定义动画重导入会被覆盖所以要存成 library；deterministic 有自定义动画时必须关（疑似 bug） |
| input/ | [输入.md](./godot/input/输入.md) | 输入处理：`ui_left` 与 `game_left` 分开映射避免 UI/游戏冲突；`Input.GetVector()` 返回 Vector2（向前是 -Z 所以方向反着配）；`IsActionJustPressed/Released` 一帧一次 vs `IsActionPressed` 持续触发；默认内置输入（上下左右/enter/esc）；改 Focus 指定组件导航邻居；任意流程处都能取输入（与 UE 不同） |
| ui/ | [UI.md](./godot/ui/UI.md) | Control 布局与主题：上层 Control expand + 子节点锚点 Full Rect 自适应窗口；Theme overrides 配各组件（VBox 的 Separation）、Spacer 节点控制间距；锚点 custom 才能配 GrowDirection；`SubViewportContainer + SubViewport` 把 3D 画面投到 UI（需环境光否则黑）；PanelContainer 的 StyleBox 背景、Button 的 StyleBoxTexture TextureMargins 九宫格缩放不变形；Theme 编辑器用法（先 + 加组件、扳手里设 baseType / TypeVariation）、`GetThemeStylebox` 编程访问、Project Settings 配全局默认主题 |
| ui/ | [窗口缩放.md](./godot/ui/窗口缩放.md) | TextureRect 用 shift+alt 拖动做中心缩放、要把 Expand Mode 改为 Ignore Size；项目设置 `Display > Window > Stretch > Mode > Viewport` 让画面按视口大小缩放 |
| shaders/ | [Shader基本语法.md](./godot/shaders/Shader基本语法.md) | Godot Shader 基本语法：首行 `shader_type canvas_item/spatial/particles`、float 不自动转类型、`varying` 只能 vertex→fragment 单向传值；`uniform` + `source_color`/`hint_range` IDE 提示；`vertex/fragment/light` 三函数与 `COLOR/UV/TIME/TEXTURE` 内置变量；`discard` 弃置像素、fragment 内不能提前 return；`.gdshaderinc` 用 `#include` 复用；C# `SetShaderParameter` 传 Color/Vector3 |
| shaders/ | [Shader应用.md](./godot/shaders/Shader应用.md) | Shader 实用技巧：`dot()` 的含义（2D 是 x²+y²、3D 是 |a‖b|cosθ）；开 Visual Shader 新建节点可以查 shader 有哪些函数 & 常量；ShaderMaterial 资源默认多实例共享，改参数会影响所有共用实例，必须开 Local to Scene |
| effects/ | [GPU粒子特效.md](./godot/effects/GPU粒子特效.md) | GPUParticles3D 粒子特效：特效种类（texture/particle/mesh/flipbook/shader/hybrid）与设计原则（timing/shape/contrast/color）；`ParticleFlags(AlignY)`、`ParticleProcessMaterial`、DrawPasses 用 QuadMesh、`material_override` 覆盖 DrawPass 材质；blendMode Mix 透明边缘发黑用 Add；scale Curve + AlignY 做指向速度方向的箭形、ColorRamp + `Vertex Color Use As Albedo` 随寿命变色；`LocalCoords` 让粒子跟随发射者；Blender 建模做特效的 UV / 模型原点注意 |
| physics/ | [3D基础.md](./godot/physics/3D基础.md) | 3D 与物理入门：draw call 是 CPU 向 GPU 发渲染指令（物体多卡 CPU）、GPU 合并阶段与深度缓冲；右手坐标系（Y 上、-Z 前、X 右）；CharacterBody3D/StaticBody3D/RigidBody3D 节点结构（CollisionShape3D 必配）、RigidBody 自带重力质量；New Inherited Scene 继承场景的实时同步与局部重写 |
| physics/ | [RayCast3D.md](./godot/physics/RayCast3D.md) | RayCast3D 射线检测（地面检测 / 射击 hitscan / AI 视线）：节点用法（`TargetPosition` 局部坐标、`IsColliding`/`GetCollider`/`GetCollisionPoint`）与 `IntersectRay` + `PhysicsRayQueryParameters3D.Create` 即时查询；坑：`Enabled` 默认关、结果每物理帧只刷新一次要 `ForceRaycastUpdate()`、射线打到自己（`ExcludeParent`/`query.Exclude`）、`IntersectRay` 必须在物理帧内调用、`CollisionMask` 不配探不到 |
| multiplayer/ | [网络同步.md](./godot/multiplayer/网络同步.md) | `Node3D.SetMultiplayerAuthority((int)peerId)` 设为权威后属性自动同步；但不该给客户端权威（客户端就能随便移动），应该用 RPC 向服务器发输入 |
| export/ | [导出.md](./godot/export/导出.md) | Windows 导出：`editor > export > windows` 配 rcedit（electron/rcedit）改应用图标；空包体积参考：运行内存 220M、文件 92M |
| scripts/ | [godotCSharp.md](./godot/scripts/godotCSharp.md) | `[GlobalClass]` 让编辑器认识 C# 类（必须 partial + 继承 Godot 类型）；Vector3 是值类型返回副本，`GlobalPosition.Y += 10` 不生效，要 `GlobalPosition += new Vector3(0,10,0)` 或 `with { Y = ... }`；`#nullable enable` 开空值检查（可 csproj 全局配） |
| tooling/ | [安装.md](./godot/tooling/安装.md) | C# 版 Godot 从安装到能写代码：纯 MIT 无分成；装 .NET SDK、下载 .NET 专用版 Godot；VS Code 装 C# 官方插件（CodeBuddy 等装不了官方插件有替代版）；编辑器设置缩进 / 自动加载、禁用保存自动编译；Godot 每次运行会自动整理格式；官方 C# 文档链接 |
| tooling/ | [VSCode项目显示.md](./godot/tooling/VSCode项目显示.md) | VS Code 里让 Godot 项目看着不乱：`.import` / `.uid` 为什么不能进 `.gitignore` 只能靠 `files.exclude` 隐藏；五种排除机制的分工；`explorer.fileNesting` 折叠；`.vscode` 被忽略时如何共享配置 |
| tooling/ | [Blender协作.md](./godot/tooling/Blender协作.md) | Blender glb 协作流程：导入 glb 先右键 New Inherited Scene 建新 tscn（节点绑死原 glb 不能改）、拖进主场景使用；后续改了 glb 双击重新导入即可同步；Blender 侧节点命名规则 |
| tooling/ | [GDExtension.md](./godot/tooling/GDExtension.md) | GDExtension（C++/Go）环境搭建：Godot exe `--dump-extension-api` 生成 extension_api.json；clone godot-cpp；`python -m pip install scons`（对齐大小写用 `python -m SCons`）；编译出静态库到 `godot-cpp/bin/`；写好 SConstruct 再编译，Godot 项目里就能搜到 GDExample 节点 |
| tooling/ | [MaterialMaker.md](./godot/tooling/MaterialMaker.md) | Material Maker：用 Godot 做的开源 PBR 材质生成工具，itch.io 下载 / GitHub 源码 |
| tooling/ | [源码编译LimboAI.md](./godot/tooling/源码编译LimboAI.md) | 从源码把 LimboAI 编进 Godot：`mklink /J E:\GodotProject\limboai → modules/limboai`、`scons platform=windows target=editor module_mono_enabled=true -j16` 编编辑器；C# 项目接着用带 `.mono.` 的 exe 跑 `--generate-mono-glue`，`dotnet nuget add source` 注册本地源（一次性），`build_assemblies.py --push-nupkgs-local` 打 nupkg 并清 NuGet 缓存冲突版本，最后 `dotnet build --no-restore`；含胶水生成顺序、SDK 版本撞缓存、导出模板等坑 |
| misc/ | [入门.md](./godot/misc/入门.md) | 入门综合杂记：tscn/prefab/PackedScene、万物皆 scene；Signal 必须 `EventHandler` 结尾编译后才可见、C# 不能自动生成连接（先写方法 build 再 Pick）；生命周期 `_Init→_EnterTree→_Ready→_Input→_UnhandledInput→_PhysicsProcess→_Process→_ExitTree`；`QueueFree` 销毁；自动加载单例（`_EnterTree` 里 `Instance = this`）；`[ExportGroup]` 属性分组；`user://` 存档与 `GlobalizePath`；导出不包含点开头的文件；Remote 面板；VS Code tasks/launch 用 `${env:GODOT4}` 便于协作；Godot 官方 gitignore |

### C#（[分部索引 »](./csharp)）

| 分类 | 笔记 | 内容 |
| --- | --- | --- |
| basics/ | [at标识符与模式匹配.md](./csharp/basics/at标识符与模式匹配.md) | `@` 转义标识符（`_UnhandledInput(InputEvent @event)` 里 `event` 是关键字）与 `is` 类型模式匹配：一次完成「判断类型 + 安全转换 + 绑定变量」，附 `switch` 模式匹配与 `when` 守卫写法 |
| basics/ | [委托使用.md](./csharp/basics/委托使用.md) | 委托：`delegate` 定义与 `Invoke()` 调用、和直接调用的差别（通过第三方建立连接）；`Action` 内置无返回委托、`Func` 有返回值委托；`event` 修饰符只能内部调用/清空，外部只能 `+=` / `-=` 订阅 |
| tooling/ | [editorconfig补全.md](./csharp/tooling/editorconfig补全.md) | `.editorconfig` 控制 C# 补全生成的代码风格：override 补出 `=> base._Ready();` 的根因是 `csharp_style_expression_bodied_methods`、改法与其它影响补全的选项、`:silent/suggestion` 严重级别、改完要重启语言服务器；以及「打 `public override void` 途中没提示」的两层原因（只打 `override` + 空格才会触发成员列表） |

## 说明

- 两部分内容互不依赖，可按主题自由添加文件。
- 涉及 Godot 引擎或 C# 的代码片段、知识点，统一归入对应目录。
- 新增 / 修改 / 删除笔记后，**必须同步更新本文件的「全部文章目录」和对应分部 `README.md` 的索引**，详见 [`AGENT.md`](./AGENT.md)。
