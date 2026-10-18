# GlobalClass、Vector3 值类型与 nullable


`[GlobalClass]` = 让 Godot 编辑器认识你的 C# 类

必须是partial class

必须继承自godot的类型

GlobalPosition += new Vector3(0, 10, 0);

GlobalPosition = GlobalPosition with { Y = GlobalPosition.Y + 10 };

不能这样： GlobalPositon.Y+=10;

因为Vector3 是值类型，返回的是副本，不能修改

`#nullable` enable  开启空值检查 ，也可以在csproj 文件中全局添加，或单独开启关闭

