# UI 布局与主题

事件：

先在CS写好签名，编译，然后就可以通过Signals (选中按钮后，在node下面可以找到)

关联之后，就能响应

上层一个 control为 expand，占满vbox，然后子节点锚点为 full rect ，直接战满格，然后再手动调横向大小。如果用左上角，那就有可能在窗口大小不一样的时候占不同
![[Pasted image 20261018155213.png]]

各个组件的特殊配置都在Theme overrides下面设置

vbox 间隔： Theme overrides>Constants > Separate

还可以用spacer 节点控制

锚点preset 为custom 时才能控制 GrowDirection，就可以控制组件的长宽增长方向，两边增长，单边长
![[Pasted image 20261018155225.png]]

SubViewportContainer + SubviewPort 轻松做一个摄 像机投映到UI上面，

只要做一个subviewport场景，再把这个场景当节点拖到container即可。不过运行起来的时候，需要环境光才行，不然很黑。组件在UI上面的大小，由subvireport场景里面控制

加一个环境节点在场景里面，加一些环境光

PanelContainer 可以包裹着它的子节点，也可以加背景颜色，在ThemeOverrides>Styles>新建一个stylebox

Button 的styleBoxTexture 设置 TextureMargins 就相当于设置9宫格截图，可以任意缩放4个角，而不会变形

样式：

Panel 的style box 有点像CSS一样了，边框圆角阴影
![[Pasted image 20261018155236.png]]

按住alt ，然后调整 UI大小，就会拉着锚点一起动

通过主题 很容易做一套一致的UI主题，但这个界面比较迷惑，左边是预览，右边才是编辑属性。在编辑之前需要先在上面点+号，把组件加进业，然后选中属性进行编辑。也可以在编辑好样式之后，再做这种调整。然后你就可以了解为什么每个组件都有ThemeOverrides ，就是用于把自定义或默认的样式进行覆盖
![[Pasted image 20261018155245.png]]

这里好像有些bug，自定义type 的时候，

默认是无名字，自定义在主题配置最后那个扳手里面设置baseType，这样组件类型变体TypeVariation就能下拉出对应的名字，直接赋值
![[Pasted image 20261018155254.png]]

有链接图标的是文件，可以右键 SaveAs 保存成文件，如果没有就是内置到组件里面，有个Resource 属性显示它的内部路径
![[Pasted image 20261018155303.png]]

甚至可以在 ProjectSetting >General >theme 配置自定义的默认主题
主题也可以给一个脚本，好像能弄些更定制的能力

主题可以编程访问，  GetThemeStylebox
var p = GetNode<Panel>("%Panel");
var theme = p.GetThemeStylebox("panel") as StyleBoxFlat
有个套路是很多都需要进行子类型转换


