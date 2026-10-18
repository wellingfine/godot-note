# RayCast3D 射线检测

RayCast3D 节点解决的问题是：**从一点沿一条方向探测「碰到了谁、碰在哪」**——地面检测、射击命中（hitscan）、视线判断（AI 是否能看到玩家）、鼠标点选 3D 物体，全靠它。

两种用法：

| 方式 | 适用场景 |
| --- | --- |
| **RayCast3D 节点** | 每帧固定方向持续探测（地面检测、枪口射线） |
| **`IntersectRay()` 即时查询** | 一次性的、方向不固定的、一帧要打多条射线 |

## RayCast3D 节点最简用法

场景结构（在编辑器里搭）：

```
CharacterBody3D
├── CollisionShape3D
├── MeshInstance3D
└── RayCast3D          # 挂在角色脚底，TargetPosition = (0, -1, 0) 即向下探 1 米
```

代码里读结果：

```csharp
public partial class Player : CharacterBody3D
{
    private RayCast3D _groundRay;

    public override void _Ready()
    {
        _groundRay = GetNode<RayCast3D>("RayCast3D");
    }

    public override void _PhysicsProcess(double delta)
    {
        if (_groundRay.IsColliding())
        {
            // 碰到的物体（返回 GodotObject，要转成具体类型）
            var collider = _groundRay.GetCollider();
            // 碰撞点（全局坐标）
            Vector3 point = _groundRay.GetCollisionPoint();
            // 碰撞面法线（做贴地滑行 / 斜坡处理用）
            Vector3 normal = _groundRay.GetCollisionNormal();

            GD.Print($"踩在 {collider.Name} 上，接触点 {point}");
        }
    }
}
```

### 节点关键属性（编辑器里配）

| 属性 | 说明 |
| --- | --- |
| `TargetPosition` | 射线终点，**局部坐标**。默认 `(0, -1, 0)` 即沿 -Y 探 1 米。方向是「相对该节点的局部朝向」，父节点旋转会连带旋转射线方向 |
| `Enabled` | 关了就不探测。默认是关的，**要记得勾上** |
| `CollisionMask` | 探测哪些物理层。默认 1，探不到未勾选层上的物体 |
| `ExcludeParent` | 是否忽略父节点。默认开，否则射线从身体里发出会先打到自己 |
| `HitFromInside` | 射线起点在碰撞体内部时是否也算命中 |
| `CollideWithAreas` | 是否探测 Area3D（默认只探 Body） |

## 即时射线：IntersectRay

不摆节点，代码里直接打一条射线（射击、AI 视线最常用）：

```csharp
public override void _PhysicsProcess(double delta)
{
    // 只在刚开火时检测
    if (Input.IsActionJustPressed("fire"))
    {
        ShootRay(GlobalPosition, -GlobalBasis.Z); // 从枪口朝「前」(-Z) 打
    }
}

private void ShootRay(Vector3 from, Vector3 dir)
{
    var query = PhysicsRayQueryParameters3D.Create(from, from + dir * 100f);
    query.CollisionMask = 1;          // 探测哪些层
    query.Exclude = new Godot.Collections.Array<Rid> { GetRid() }; // 排除自己

    // 在物理帧内调用才有效
    Dictionary result = GetWorld3D().DirectSpaceState.IntersectRay(query);

    if (result.Count > 0)
    {
        var hitBody = result["collider"].As<Node3D>();
        Vector3 hitPoint = result["position"].AsVector3();
        GD.Print($"打中 {hitBody.Name}，命中点 {hitPoint}");
    }
}
```

`PhysicsRayQueryParameters3D.Create(from, to)` 的两个参数都是**全局坐标**：起点和终点（不是方向）。

## 踩坑 / 易错点

- **RayCast3D 结果每物理帧只刷新一次**。在同一帧里移动节点后立刻读 `IsColliding()`，拿到的是移动前的旧结果。要立刻刷新就调 `ForceRaycastUpdate()`。
- **`Enabled` 默认是关的**：节点摆好了、代码也对了，就是永远 `IsColliding() == false`，先检查这个。
- **`TargetPosition` 是局部坐标**：glb 导入或父节点带 180° 补偿旋转时，射线方向会跟着翻转（同 `nodes/3D局部坐标与父级旋转.md` 的坑）。排查时选中节点看编辑器里的蓝色射线箭头方向对不对。
- **射线打到发射者自己**：用 RayCast3D 节点开 `ExcludeParent`，或代码 `AddException(node)`；用 `IntersectRay` 则填 `query.Exclude`。
- **`GetCollider()` 返回 `GodotObject`**，命中对象可能已被 `QueueFree()`，用之前先判空、再 `is` 转型：
  ```csharp
  if (_groundRay.GetCollider() is Node3D hit && IsInstanceValid(hit)) { ... }
  ```
- **`IntersectRay` 必须在物理帧内调用**（`_PhysicsProcess` 或物理信号回调里）。在 `_Process` / `_Ready` 里调用会报 "Space is locked" 之类的错误或拿不到结果。
- **`CollisionMask` 没配对就探不到**：物体在别的层上、掩码没勾那一层，射线直接穿过去。症状是「明明摆着墙却 `IsColliding()` 为 false」。

## 出处

- 官方文档：RayCast3D 类（docs.godotengine.org）、3D 射线检测（3D Physics Ray Casting / raycasting 教程）
- 官方示例中的用法：地面检测、射击命中
