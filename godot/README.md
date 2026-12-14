# Godot 学习笔记

Godot 4（C# 为主）的学习记录，按主题分子目录存放。新增笔记请同步更新本文件的「笔记索引」。

## 目录结构（现状）

```
godot/
├── signals/      信号与事件（3 篇）
├── nodes/        节点与场景用法（6 篇）
├── animation/    动画（2 篇）
├── input/        输入（1 篇）
├── ui/           界面布局与主题（2 篇）
├── shaders/      着色器（2 篇）
├── effects/      特效与粒子（1 篇）
├── physics/      3D 与物理（2 篇）
├── multiplayer/  多人同步（1 篇）
├── export/       导出与发布（1 篇）
├── scripts/      C# 脚本套路（1 篇）
├── tooling/      工具链与 IDE（6 篇）
├── misc/         综合杂记（1 篇）
└── README.md     本文件
```

暂无预留类目，新主题出现时新建目录并在本文件登记。

## 笔记索引

### signals/ — 信号与事件

| 笔记 | 内容 |
| --- | --- |
| **[CSharp信号基础.md](./signals/CSharp信号基础.md)** ⭐ | `[Signal]` 从零到用：为什么需要信号（打死怪→玩家加分，对比直接 `GetNode` 的耦合）、最小可用示例（声明/发射/订阅/退订）、`[Signal]` 只是编译期标记而 `SignalName` / `MobDied` event / `EmitSignalMobDied` 都是源码生成器产物、名字推导规则、发射方法是 `protected` 所以要包一层对外发射口、四条硬性规则（`GD0201/0202/0203/GD0001`）、Autoload 事件总线完整写法、IDE 标红与重命名的坑、动手验证小实验、术语小抄 |
| [event与信号选型.md](./signals/event与信号选型.md) | C# 项目该用 `[Signal]` 还是原生 `event`：默认用 event（性能/类型安全/可重构），只在跨 GDScript、要编辑器连线、订阅内置节点事件时用信号；`BodyEntered +=` 的 C# 事件写法，以及「编辑器连线 + 代码订阅导致回调触发两次」的坑 |
| [信号发射链路.md](./signals/信号发射链路.md) | 发射一次信号走了多远：`dotnet build /p:EmitCompilerGeneratedFiles=true` dump 源码生成器真实产物（`SignalName` / `backing_` 委托 / `EmitSignalXxx` / `RaiseGodotClassSignalCallbacks`）、`int→Variant` 装箱 → 跨 C#/C++ → 引擎 → 拆箱 → 委托 Invoke 的七步链路与每步开销、性能量级判断（一秒几次随便用、一帧几十次换 event）；C# 的 `+=` 只是 `backing_ += value`，不走引擎 Connect，所以编辑器/`IsConnected()` 看不到 |

### nodes/ — 节点与场景用法

| 笔记 | 内容 |
| --- | --- |
| [节点路径与GetNode.md](./nodes/节点路径与GetNode.md) | C# 取节点的全部姿势：`/root/Game/ScoreLabel` 绝对路径的真实树形与 `/root` 是什么、相对路径与 `..`、场景唯一名 `%`（只在所属场景内有效）、`[Export]` 拖引用、`GetParent/GetChild/FindChild/Owner`、`GetTree().Root` 与 `CurrentScene`、分组 `GetFirstNodeInGroup`；`GetNode` 找不到是返回 null 而非抛异常、`GetNodeOrNull` 的区别、`_Ready` 取兄弟节点的时序坑与选型表 |
| [节点操作.md](./nodes/节点操作.md) | 场景加载与切换流程：`GetTree()` 返回 SceneTree、`.Root` 是根节点、`ChangeSceneToPacked` 换场景；`PackedScene` 加载进内存 → `Instantiate` 实例化成 Node → `AddChild` 挂到树上；拖节点到文件夹也能存成新场景；`%` 场景唯一名；元数据（metadata）运行时 get/set 标记专用数据 |
| [Timer冷却.md](./nodes/Timer冷却.md) | Timer 节点做射击冷却：场景里 `wait_time` + `one_shot` 配置、`IsStopped()` 当门锁的写法、`Start/Stop/TimeLeft/Paused` 与 Timeout 信号；对比手动累加 delta 的写法与常见踩坑 |
| [3D朝向与Basis.md](./nodes/3D朝向与Basis.md) | 3D 方向约定：为什么「前」是 -Z（右手系 / Camera3D 看 -Z / LookAt 对齐 -Z）；Basis 是旋转+缩放矩阵、轴取列；Basis 与 GlobalBasis、Position 与 GlobalPosition 对照表；`GlobalPosition += -GlobalBasis.Z.Normalized() * speed * delta` 及 Normalized 的必要性 |
| [3D局部坐标与父级旋转.md](./nodes/3D局部坐标与父级旋转.md) | 3D 局部坐标系与父子变换翻转：glb 导入的 180° 补偿旋转导致 Marker3D 的 -Z 朝后、子弹朝向反了；含 .tscn 的 Transform3D 行列读法、Use Local Space 排查、GlobalTransform 赋值要点 |
| [GridMap与MeshLibrary.md](./nodes/GridMap与MeshLibrary.md) | GridMap 与 MeshLibrary：GridMap 只认 `.tres`（积木清单），`.tscn` 只是生成它的源场景、运行时无用且不进导出包；编辑器摆赛道全流程（Select/Erase、Q/E 旋转、`cell_size` 要匹配地块模型）、运行时 `SetCellItem`/`GetCellItem`/`LocalToMap` C# API；「源场景引用已删 glb 导致重新生成失败」「cell_size 不匹配出现缝隙」等坑、判断资源有没有用的方法 |

### animation/ — 动画

| 笔记 | 内容 |
| --- | --- |
| [AnimationTree一次性动画.md](./animation/AnimationTree一次性动画.md) | AnimationTree 播放一次性动画：BlendTree 里 OneShot 的 0 号口常态 / 1 号口插播、动画名是 `库名/动画名`（`custom/aa`）、`parameters/OneShot/request` 的 None/Fire/Abort 三种取值、C# `Set()` 写法与子弹命中→Mob→BatModel 的调用链；含「Active 默认关闭导致树不工作」等踩坑 |
| [骨骼动画.md](./animation/骨骼动画.md) | AnimationTree 与骨骼动画：AnimationPlayer 挂到 AnimationTree、TreeRoot 五种类型（`NodeBlendTree` / `NodeBlendSpace1D/2D` / `NodeStateMachine` 等）、对骨骼做部位混合（动画 A 只要头部、B 只要脚部，混出边跑边攻击）；`BoneAttachment3D` 放 Skeleton3D 下选骨骼定位挂点（调位置时关 AnimationMixer > Active 让动画停下）；动画上创建函数调用（类 UE 的事件通知）；OneShot 用来插播单次动作后平滑过渡回基础动作；`ManageAnimations` 添加动画库、自定义动画重新导入会被覆盖所以要存成 library 再 Load；deterministic 有自定义动画时必须关（疑似 bug） |

### input/ — 输入

| 笔记 | 内容 |
| --- | --- |
| [输入.md](./input/输入.md) | 输入处理：`ui_left` 与 `game_left` 分开映射（即使同键位也不冲突）；`Input.GetVector("ui_left","ui_right","ui_up","ui_down")` 返回 Vector2（向前是 -Z 所以方向反着配）；`IsActionJustPressed/Released` 一帧只触发一次 vs `IsActionPressed` 持续按住会多次触发；默认内置输入（上下左右 / enter / esc）；改 Focus 指定组件导航邻居自动顺序；任意流程处都能取输入（与 UE 不太一样）；`_UnhandledInput(InputEvent @event)` 里的类型模式匹配 |

### ui/ — 界面布局与主题

| 笔记 | 内容 |
| --- | --- |
| [UI.md](./ui/UI.md) | Control 布局与主题：上层 Control expand + 子节点锚点 Full Rect 自适应窗口（用左上角锚点窗口大小不同会占不满）；Theme overrides 配各组件（VBox 的 Constants > Separation）、Spacer 节点控制间距；锚点 preset 为 custom 才能配 GrowDirection；`SubViewportContainer + SubViewport` 把 3D 画面投到 UI（需加环境光否则很黑）；PanelContainer 包裹子节点 + StyleBox 背景、Button 的 StyleBoxTexture 设 TextureMargins 相当于九宫格任意缩放不变形；Theme 编辑器用法（先点 + 加组件再编辑、自定义类型在扳手里设 baseType / TypeVariation）、带链接图标的是文件可 SaveAs、`GetThemeStylebox` 编程访问、Project Settings 配全局默认主题 |
| [窗口缩放.md](./ui/窗口缩放.md) | TextureRect 用 shift+alt 拖动做中心缩放、要把 Expand Mode 改为 Ignore Size；项目设置 `Display > Window > Stretch > Mode > Viewport` 让画面按视口大小缩放 |

### shaders/ — 着色器

| 笔记 | 内容 |
| --- | --- |
| [Shader基本语法.md](./shaders/Shader基本语法.md) | Godot Shader 基本语法：首行 `shader_type canvas_item/spatial/particles` 对应 2D/3D/粒子；float 要显式写 `1.0` 不自动转类型、`int/bool/vec2-4/sampler2D`；`varying` 定义跨函数通道但只能顺序用（不能 fragment 传回 vertex）；`uniform` + `source_color` 开颜色选择器、`hint_range` 限范围；`vertex/fragment/light` 三函数（改形状 / 改外观 / 改光照）与 `COLOR/UV/TIME/TEXTURE` 内置变量；`discard` 弃置像素、fragment 内不能提前 return；`.gdshaderinc` 用 `#include "res://..."` 复用工具函数；C# `SetShaderParameter` 传 Color（4 维）/ Vector3；godotshaders.com 素材站 |
| [Shader应用.md](./shaders/Shader应用.md) | Shader 实用技巧：`dot()` 的含义（2D 是 x²+y²、3D 是 |a‖b|cosθ）；开 Visual Shader 新建节点可以查 shader 有哪些函数 & 常量；ShaderMaterial 资源默认多实例共享，改参数会影响所有共用实例，必须开 Local to Scene |

### effects/ — 特效与粒子

| 笔记 | 内容 |
| --- | --- |
| [GPU粒子特效.md](./effects/GPU粒子特效.md) | GPUParticles3D 粒子特效：特效种类（texture/particle/mesh/flipbook/shader/hybrid）与设计原则（timing 蓄力→高潮→消散 / shape / contrast / color）；`ParticleFlags(AlignY)` 沿速度对齐、`ParticleProcessMaterial` 控制生成与加速、DrawPasses 用 QuadMesh、`material_override` 覆盖 DrawPass 材质；blendMode 用 Mix 透明边缘发黑、Add 模式自然；scale Curve 的 X/Y 组合 + AlignY 做指向运动方向的箭形、ColorRamp + `Vertex Color Use As Albedo` 随寿命变色；`Drawing > LocalCoords` 让粒子跟随发射者；Blender 建模做特效的 UV / 模型原点注意 |

### physics/ — 3D 与物理

| 笔记 | 内容 |
| --- | --- |
| [3D基础.md](./physics/3D基础.md) | 3D 与物理入门：draw call 是 CPU 向 GPU 发渲染指令（物体特别多就卡 CPU）、GPU 合并阶段与深度缓冲；右手坐标系（Y 向上、-Z 为前、X 向右）；CharacterBody3D（+ CollisionShape3D 必配如 CapsuleShape3D + MeshInstance3D）、StaticBody3D 静态碰撞、RigidBody 自带重力质量；New Inherited Scene 继承场景：父场景改动实时同步、子场景可局部 Override 不影响父 |
| [RayCast3D.md](./physics/RayCast3D.md) | RayCast3D 射线检测：地面检测 / 射击 hitscan / AI 视线两种做法——节点（`TargetPosition` 局部坐标、`IsColliding`/`GetCollider`/`GetCollisionPoint`/`GetCollisionNormal`）与 `IntersectRay` + `PhysicsRayQueryParameters3D.Create` 即时查询；`Enabled` 默认关、结果每物理帧只刷新一次要 `ForceRaycastUpdate()`、`TargetPosition` 随父节点旋转翻转、打到自己（`ExcludeParent`/`query.Exclude`）、`IntersectRay` 必须在物理帧内调用、`CollisionMask` 不配探不到 |

### multiplayer/ — 多人同步

| 笔记 | 内容 |
| --- | --- |
| [网络同步.md](./multiplayer/网络同步.md) | `Node3D.SetMultiplayerAuthority((int)peerId)` 设为权威后可更新属性自动同步；但不该这样给客户端授权（客户端就能随便移动），正确做法是用 RPC 向服务器发输入 |

### export/ — 导出与发布

| 笔记 | 内容 |
| --- | --- |
| [导出.md](./export/导出.md) | Windows 导出：`editor > export > windows` 配 rcedit（electron/rcedit）改应用图标，官方文档链接；空包体积参考：运行内存 220M、文件 92M |

### scripts/ — C# 脚本套路

| 笔记 | 内容 |
| --- | --- |
| [godotCSharp.md](./scripts/godotCSharp.md) | `[GlobalClass]` 让 Godot 编辑器认识你的 C# 类（必须 partial + 继承 Godot 类型）；Vector3 是值类型返回副本，`GlobalPosition.Y += 10` 不生效，要 `GlobalPosition += new Vector3(0,10,0)` 或 `GlobalPosition = GlobalPosition with { Y = ... }`；`#nullable enable` 开启空值检查（可 csproj 全局加或单独开关） |

### tooling/ — 工具链与 IDE

| 笔记 | 内容 |
| --- | --- |
| [安装.md](./tooling/安装.md) | C# 版 Godot 从安装到能写代码：纯 MIT 无分成；装 .NET SDK、下载 .NET 专用版 Godot；VS Code 装 C# 官方插件（CodeBuddy 等别的 IDE 装不了官方插件，有替代版）；编辑器设置缩进 / 自动加载、禁用保存自动编译；Godot 每次运行时会自动重新整理格式；官方 C# 基础文档链接 |
| [VSCode项目显示.md](./tooling/VSCode项目显示.md) | VS Code 里让 Godot 项目看着不乱：`.import` / `.uid` 是什么、为什么**不能**进 `.gitignore` 而只能靠 `files.exclude` 隐藏；`files.exclude` / `search.exclude` / `files.watcherExclude` / `explorer.excludeGitIgnore` / `.gitignore` 五种机制的分工；`explorer.fileNesting` 折叠替代隐藏；`.vscode` 被忽略时如何共享配置 |
| [Blender协作.md](./tooling/Blender协作.md) | Blender glb 协作流程：导入 glb 先右键 New Inherited Scene 创建新 tscn（里面节点绑死原 glb 变更不了）、用这个 tscn 拖进主场景保持关联；后续改了 glb 文件双击重新导入一次即可同步；Blender 侧节点命名规则 |
| [GDExtension.md](./tooling/GDExtension.md) | GDExtension（C++ / Go）环境搭建：Godot exe `--dump-extension-api` 生成 extension_api.json；clone godot-cpp；`python -m pip install scons`（没设环境变量要对齐大小写用 `python -m SCons`）；`custom_api_file` 编译出静态库到 `godot-cpp/bin/`；写好 SConstruct 再编译一次，Godot 项目里就能搜到 GDExample 节点，极简流程完成 |
| [MaterialMaker.md](./tooling/MaterialMaker.md) | Material Maker：用 Godot 做的开源 PBR 材质生成图片工具；itch.io 下载 / GitHub 源码 |
| [源码编译LimboAI.md](./tooling/源码编译LimboAI.md) | 从源码把 LimboAI 编进 Godot：`mklink /J E:\GodotProject\limboai → modules/limboai`、`scons platform=windows target=editor module_mono_enabled=true -j16` 编编辑器；C# 项目接着用带 `.mono.` 后缀的 exe 跑 `--headless --generate-mono-glue`，`dotnet nuget add source` 注册本地源（一次性），`build_assemblies.py --push-nupkgs-local` 打 nupkg 并清 NuGet 缓存冲突版本，最后 `dotnet build --no-restore`；含胶水生成顺序、SDK 版本撞缓存、导出模板、PowerShell `mklink` 等坑 |

### misc/ — 综合杂记

| 笔记 | 内容 |
| --- | --- |
| [入门.md](./misc/入门.md) | 入门综合杂记：tscn 文本格式场景、拖 node 到 resource 变 tscn（类 Unity prefab）、万物皆 scene、一个 node 只能配一个 script；Signal 必须以 `EventHandler` 结尾、编译后 IDE 才可见、C# 不能自动生成连接（先写方法 build 再 Pick）、`EmitSignal(SignalName.Hit)` 发射；生命周期 `_Init→_Notification→_EnterTree→_Ready→_Input→_UnhandledInput→_UnhandledKeyInput→_PhysicsProcess→_Draw→_Process→_ExitTree`；`QueueFree` 销毁、节点越上越先渲染、zorder 调渲染顺序；自动加载（Autoload 即插 root 的自动化单例，`_EnterTree` 里 `Instance = this`）；`[ExportGroup]` 属性分组；`user://` 保存数据与 `GlobalizePath`；导出永不包含点开头的文件（防 .git 进 PCK）；运行时 Remote 面板；VS Code tasks/launch 用 `${env:GODOT4}` 环境变量便于多人协作；Godot 官方 gitignore |

## 推荐阅读顺序

1. `misc/入门.md` — 先扫一遍全局概念
2. `signals/CSharp信号基础.md` — 入门首选，⭐
3. `signals/event与信号选型.md` — 信号 vs event 选型
4. `signals/信号发射链路.md` — 想深挖底层和性能再看这篇
5. `nodes/节点路径与GetNode.md` — 拿得到节点才谈别的
6. `nodes/节点操作.md` — 场景的加载与切换
7. `nodes/Timer冷却.md` — 第一个完整小功能
8. `input/输入.md` — 接上输入
9. `ui/UI.md` — 接上界面
10. `animation/AnimationTree一次性动画.md` → `animation/骨骼动画.md` — 接上表现层
11. `nodes/3D朝向与Basis.md` → `nodes/3D局部坐标与父级旋转.md` — 3D 方向：先看基础约定，再看排查实录

## 按问题速查

| 我想… | 看哪篇 |
| --- | --- |
| 先了解 Godot 的全局概念（场景/脚本/生命周期/自动加载） | misc/入门.md |
| 搞懂 `[Signal]` 的声明、发射、订阅 | signals/CSharp信号基础.md |
| 决定用 `[Signal]` 还是 C# `event` | signals/event与信号选型.md |
| 想知道信号发射的底层链路 / 性能开销 | signals/信号发射链路.md |
| 取不到节点 / 路径怎么写 | nodes/节点路径与GetNode.md |
| 加载 prefab / 切换场景 | nodes/节点操作.md |
| 做攻击冷却、技能 CD | nodes/Timer冷却.md |
| 播一次攻击/受击动画 | animation/AnimationTree一次性动画.md |
| 骨骼上挂武器 / 动画混合 / 动画库管理 | animation/骨骼动画.md |
| 读键位、做移动输入 / UI 导航顺序 | input/输入.md |
| 摆 UI、配主题、九宫格图片缩放 | ui/UI.md |
| 画面不随窗口缩放 / TextureRect 中心缩放 | ui/窗口缩放.md |
| 写第一个 shader / 查 shader 语法 | shaders/Shader基本语法.md |
| 改 shader 参数影响了别的实例 | shaders/Shader应用.md |
| 做粒子特效 / 特效拖尾朝向 | effects/GPU粒子特效.md |
| 子弹或角色朝向反了 | nodes/3D局部坐标与父级旋转.md |
| 「前」到底是哪个轴、Basis 怎么用 | nodes/3D朝向与Basis.md |
| 选物理节点（CharacterBody/StaticBody/RigidBody） | physics/3D基础.md |
| 射线检测：地面检测 / 射击命中 / 视线判断 | physics/RayCast3D.md |
| 搞懂 GridMap / MeshLibrary、`.tscn` 和 `.tres` 的关系 | nodes/GridMap与MeshLibrary.md |
| 多人权威 / 客户端同步 | multiplayer/网络同步.md |
| 导出 Windows 改图标 | export/导出.md |
| `[GlobalClass]` / Vector3 改不动 / nullable | scripts/godotCSharp.md |
| 装 C# 版 Godot / 配编辑器 | tooling/安装.md |
| VS Code 里 Godot 项目太乱 | tooling/VSCode项目显示.md |
| Blender 模型导入后怎么改 / glb 更新同步 | tooling/Blender协作.md |
| 用 C++ 写 GDExtension | tooling/GDExtension.md |
| 找个工具生成 PBR 材质 | tooling/MaterialMaker.md |
| 把 LimboAI 编进引擎 / 从源码编译 C# 版 Godot | tooling/源码编译LimboAI.md |

## 维护约定

- 新笔记放进对应子目录；没有合适类目就新建目录，并在本文件登记。
- 每篇加进「笔记索引」对应表格，用一句话说清「解决什么问题」，关键词（报错码、API 名）尽量写进去，方便全文搜索。
- 同步更新根目录 `README.md` 的「全部文章目录」。完整约定见 [`AGENT.md`](../AGENT.md)。
