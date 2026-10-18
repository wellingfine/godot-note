# C# 学习笔记

C# 语言与 .NET 的学习记录，按主题分子目录存放。新增笔记请同步更新本文件的「笔记索引」，以及根目录 `README.md` 的总索引。

## 目录结构（现状）

```
csharp/
├── basics/     语法基础（2 篇）
├── tooling/    工具链与 IDE（1 篇）
└── README.md   本文件
```

预留类目（有内容时再建）：`oop/`（类、继承、接口、多态）、`linq/`、`async/`（async/await、Task）、`patterns/`（设计模式与最佳实践）、`samples/`（可运行示例）。

## 笔记索引

### basics/ — 语法基础

| 笔记 | 内容 |
| --- | --- |
| [at标识符与模式匹配.md](./basics/at标识符与模式匹配.md) | `@` 转义标识符（`_UnhandledInput(InputEvent @event)` 里 `event` 是关键字，`@event` 与正常变量名完全等价）与 `is` 类型模式匹配：一次完成「判断类型 + 安全转换 + 绑定变量」，附 `switch` 模式匹配与 `when` 守卫写法；出处是 Godot 的 `_UnhandledInput` |
| [委托使用.md](./basics/委托使用.md) | 委托从定义到使用：`delegate` 定义、`Invoke()` 调用，和直接调用的差别（不在内部处理，通过第三方建立连接）；`Action` 是内置委托、`Func` 是内置有参委托；`event` 修饰符表示只能内部调用或清空，外部只能订阅 / 退订 |

### tooling/ — 工具链与 IDE

| 笔记 | 内容 |
| --- | --- |
| [editorconfig补全.md](./tooling/editorconfig补全.md) | `.editorconfig` 控制 C# 补全生成的代码风格：override 补出 `=> base._Ready();` 的根因是 `csharp_style_expression_bodied_methods = when_on_single_line`、改成 `false` 的写法与其它影响补全的选项、`:silent/suggestion` 严重级别、改完要重启语言服务器；以及「打 `public override void` 途中没提示」的两层原因（VS Code 按当前单词前缀过滤 + Roslyn 的 override 列表由 `override` + 空格触发，只打 `override ` 再敲方法名） |

## 按问题速查

| 我想… | 看哪篇 |
| --- | --- |
| 变量名撞了 C# 关键字怎么办 | basics/at标识符与模式匹配.md |
| 判断类型并安全转换、绑定变量 | basics/at标识符与模式匹配.md |
| 搞懂 delegate / Action / Func / event 的关系 | basics/委托使用.md |
| 补全生成的代码风格不对（块体 / `var` / `this.`） | tooling/editorconfig补全.md |
| `override` 补全列表弹不出来 | tooling/editorconfig补全.md |

## 维护约定

- 新笔记放进对应子目录；没有合适类目就新建目录，并在本文件登记。
- 每篇加进「笔记索引」对应表格，用一句话说清「解决什么问题」，关键词（报错码、API 名、配置项）尽量写进去，方便全文搜索。
- 同步更新根目录 `README.md` 的「全部文章目录」。完整约定见 [`AGENT.md`](../AGENT.md)。
