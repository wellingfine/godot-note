# 从源码编译 Godot（集成 LimboAI + .NET）

LimboAI 以 C++ 模块形式装进 Godot：把源码放到 `modules/limboai`，SCons 会自动扫到并编进编辑器。若游戏项目用 C#，还要额外生成 .NET 胶水、打出 NuGet 包并注册本地源，否则 `dotnet build` 找不到 `Godot.NET.Sdk`。

本机两个源码根目录：引擎 `E:\GodotProject\godot`、模块 `E:\GodotProject\limboai`。在 **Godot 源码根目录** 下按顺序执行：

```bat
REM 0. 目录联接：把 LimboAI 源码挂成 modules/limboai
mklink /J "E:\GodotProject\godot\modules\limboai" "E:\GodotProject\limboai"

REM 1. 编译编辑器（含 .NET）
python -m SCons platform=windows target=editor module_mono_enabled=true -j16

REM 2. 生成胶水代码（注意产物名带 .mono.）
bin\godot.windows.editor.x86_64.mono.exe --headless --generate-mono-glue modules/mono/glue

REM 3. 注册本地 NuGet 源（只需执行一次）
dotnet nuget add source "E:\GodotProject\godot\bin\GodotSharp\Tools\nupkgs" --name GodotNugetSource

REM 4. 生成 NuGet 包并推进本地源（自动清掉缓存冲突版本）
python modules/mono/build_scripts/build_assemblies.py --godot-output-dir=./bin --push-nupkgs-local "E:\GodotProject\godot\bin\GodotSharp\Tools\nupkgs" --godot-platform=windows

REM 5. 编译游戏项目
dotnet build YourGame.csproj --no-restore
```

## 每一步在做什么

- **0. 目录联接**：`mklink /J` 建的是目录 junction，源码不用挪位置也能让 SCons 在 `modules/` 下看到它。LimboAI 源码目录里要有 `SCsub` + `config.py`（Godot 靠这两个文件识别模块）。`/J` 不需要管理员权限，`/D` 符号链接才需要。改完 LimboAI 源码不用重新挂，增量编译即可。
- **1. 编译编辑器**：`target=editor` 出带编辑器的二进制，`module_mono_enabled=true` 打开 .NET 模块（官方文档写 `yes`，SCons 都认），`-j16` 是 16 线程并行。LimboAI 随这次编译一起进编辑器；编辑器里能看到行为树 / 状态机节点就说明挂上了。
- **2. 生成胶水**：从 ClassDB 生成 C# 绑定（`modules/mono/glue/GodotSharp/.../Generated`）。**必须用上一步带 `.mono.` 后缀的 exe**，没开 .NET 的二进制没这能力。因为 LimboAI 注册了新类（`BTPlayer`、`LimboHSM` 等），胶水必须在「挂了模块的编辑器编出来之后」生成，顺序不能反。
- **3. 注册源**：把 `nupkgs` 文件夹加成 NuGet 源，游戏项目才能 restore 到刚编出来的 SDK。这是**一次性**操作，之后重新打包含同名版本不用再加；`--push-nupkgs-local` 只负责推包和清缓存，不会替你注册源。
- **4. NuGet 包**：`build_assemblies.py` 编译 `GodotSharp` 托管程序集，把 `Godot.NET.Sdk`、`GodotSharp` 等打成 `.nupkg` 推到上面的本地源；`--push-nupkgs-local` 同时**清掉 NuGet 缓存里冲突的旧版本**，避免 MSBuild 拿到缓存旧包。`bin/GodotSharp/Api/` 是编辑器运行要用的 API 程序集。
- **5. 编译游戏**：`--no-restore` 跳过还原，前提是已经 restore 过一次。

## 踩坑

- **`dotnet build` 报 `Godot.NET.Sdk` 找不到 / 版本不匹配**：本地源没注册（第 3 步只做一次），或 csproj 里 `Godot.NET.Sdk` 的版本和编出来的 nupkg 版本对不上。源码编译的版本号由 `GODOT_VERSION_STATUS` 决定，要让 csproj 用它；第 4 步的 `--push-nupkgs-local` 会自动清缓存冲突版本，若手动打包则要删 `GodotNuGetFallbackFolder` 再 restore。
- **编译完还有还原 / 版本怪问题**：跑 `dotnet nuget locals all --clear` 清掉 NuGet 全部本地缓存（global-packages / http-cache / temp / plugins-cache），再重新 `dotnet restore` + `dotnet build`。第 4 步的 `--push-nupkgs-local` 只清冲突版本，这条是更彻底的重置手段。
- **SLN 也可能缓存旧引用**：游戏项目根目录的 `YourGame.sln` 由 Godot 编辑器生成，过期 / 损坏时删掉它再在 Godot 里重新构建，让编辑器重新生成；引擎侧 `modules/mono/glue/GodotSharp/GodotSharp.sln` 是 Godot 源码自带文件，一般不动，它引用的 C# 绑定由第 2 步 `--generate-mono-glue` 生成，异常时重跑第 2 步。
- **报 glue sources missing / API mismatch**：用了不带 `.mono.` 的 exe，或改了 ClassDB 注册的类 / 方法（含升级 LimboAI）后没重跑胶水。重新执行第 2、4 步即可，不用重编 C++。
- **编辑器里找不到 LimboAI 节点**：junction 指错目录（`E:\GodotProject\limboai` 里必须直接是 `SCsub` / `config.py` / `*.cpp`），或编译前没挂上；SCons 没扫到模块不会报错，要看编译日志确认 `modules/limboai` 参与了编译。
- **`dotnet build --no-restore` 首次失败**：还没 restore 过。先跑一次 `dotnet restore YourGame.csproj`（或去掉 `--no-restore`），再走第 5 步。
- **能跑编辑器但导出后没行为树**：只编了编辑器。导出游戏要用 LimboAI 还得编导出模板：`scons platform=windows target=template_debug module_mono_enabled=yes` 和 `target=template_release`。
- **`mklink` 提示语法不正确**：`mklink` 是 cmd 内建命令，在 PowerShell 里要用 `cmd /c mklink /J ...`，或直接整段放进 `.bat` 跑。

## 出处

- 用户提供的编译流程（6 步 bat），NuGet 部分采用 Godot 官方推荐的 `--push-nupkgs-local`
- LimboAI 文档：https://limboai.readthedocs.io/en/v1.4.0/getting-started/contributing.html （Compiling as module of the Godot Engine）
- Godot 文档《使用 .NET 编译》：https://godot-zh-cn.readthedocs.io/zh-cn/4.x/engine_details/development/compiling/compiling_with_dotnet.html
- `modules/mono/README.md`：`--push-nupkgs-local` 与 NuGet 缓存说明
