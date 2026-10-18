# GridMap 与 MeshLibrary：关系 + GridMap 使用方法

**结论**：GridMap 只认 **MeshLibrary 资源（`.tres`）**——它是 GridMap 的"积木清单"。旁边的 `.tscn` 只是当初**生成这个 `.tres` 的源场景**，运行时完全没用；而且 `.tscn` 没被任何场景引用，**导出时也不会进最终包**。

出处：Starter-Kit-Racing `models/Library/`、`scenes/main.tscn`。

可以建一个场景然后在菜单中 Scene> Export As.. >Mesh Library 来生成一个 MeshLibrary 资源，每次都会整个 tres 文件覆盖，如果手动添加过tres 文件，就会丢掉手动添加的组件
## 关系链

```
mesh-library.tscn（源场景：手动摆好所有地块）
        │  编辑器菜单「场景 → 转换」→ 导出 MeshLibrary
        ▼
mesh-library.tres（MeshLibrary 资源）◄── 场景里 GridMap 引用的是它
        │
        ▼
GridMap 从清单里挑地块（item），填进 3D 网格格子，拼出赛道
```

证据——`main.tscn` 里的外部引用是 `.tres` 而非 `.tscn`：

```
[ext_resource type="MeshLibrary" ... path="res://models/Library/mesh-library.tres" ...]
[node name="GridMap" type="GridMap" ...]
mesh_library = ExtResource("8_eg7gk")
```

没有 MeshLibrary，GridMap 面板里就是空的，什么都摆不了。

## 编辑器里怎么摆

1. 场景里选中 **GridMap 节点**，视口顶部自动出现 GridMap 工具条。
2. 工具条左侧切换 **Select（放置）/ Erase（擦除）** 模式，右侧是 MeshLibrary 的**地块预览列表**。
3. 点选一个地块，再在场景里点击地面/已有格子放置；Erase 模式点击已放的格子删除。
4. 朝向不对时用工具条的**旋转按钮（快捷键 Q / E）**转 90° 再放。
5. 摆完保存场景即可，格子数据存在 GridMap 的 `data` 属性里，运行时直接加载。

本项目（Starter-Kit-Racing）整条赛道都是这么纯编辑器摆出来的，代码里没有任何 GridMap 调用。

## GridMap 关键属性（来自 main.tscn 实例）

| 属性 | 值 | 说明 |
| --- | --- | --- |
| `mesh_library` | 指向 `.tres` | 积木清单，没有它面板是空的 |
| `cell_size` | `(9.99, 1, 9.99)` | **必须匹配地块模型尺寸**：赛道地块约 10×10（XZ 平面），层高 1（Y）。不匹配会出现缝隙或重叠 |
| `data` | `cells` int 数组 | 所有已摆格子的**打包编码**（坐标、item 编号、朝向），手动改不现实，用编辑器或 API 操作 |
| 节点 Transform | 缩放 0.75 | 整张地图等比缩小，连物理一起缩 |

## 运行时用 C# 读写格子（可选）

纯编辑器摆图用不到；想做运行时生成/修改赛道时：

```csharp
GridMap gridMap = GetNode<GridMap>("GridMap");

// 放置：格子坐标是 Vector3I（格子序号，不是世界坐标），item 是地块编号，orientation 是朝向
gridMap.SetCellItem(new Vector3I(x, y, z), itemIndex, orientation);

// 读取 / 删除（item 为 -1 即删除）
int item = gridMap.GetCellItem(new Vector3I(x, y, z));
gridMap.SetCellItem(new Vector3I(x, y, z), -1);

// 世界坐标 ↔ 格子坐标互转
Vector3I cell = gridMap.LocalToMap(ToLocal(someGlobalPos));
```

注意：`SetCellItem` 生成的是静态碰撞，车辆物理球体撞上去正常工作（本项目赛道碰撞就来自 GridMap）。

## 什么时候才需要 `.tscn`

只有**想重新生成 MeshLibrary** 时（新增地块、改了地块网格）：打开 `.tscn` → 摆好 → 重新转换导出。日常改赛道直接用上面的编辑器操作或 `.tres`，不用碰 `.tscn`。

## 踩坑

**症状：从源场景重新生成 MeshLibrary 失败 / 报缺资源。**
原因：`.tscn` 里引用了已不存在的模型（本项目是 `models/track-ramp.glb` 被删了），重新转换时加载不到。
处理：删掉 `.tscn` 里失效的 `ext_resource` 和对应节点，或找回原 `.glb`。运行时不受影响——`.tres` 里的网格数据已烘焙好，GridMap 照常工作。

**症状：地块之间有缝隙 / 模型互相穿插。**
原因：`cell_size` 和地块模型实际尺寸不匹配。
处理：量一下模型包围盒，把 `cell_size` 调成一致（本项目 9.99 就是贴着 10 单位地块微调的结果）。

**判断一个资源"有没有用"的方法**：全项目文本搜它的文件名。被 `ext_resource` 引用 = 运行时要加载；搜不到引用 = 只有编辑期用途或已失效，删了游戏照跑（但源场景这类"编辑源头"建议保留）。
