# Blender glb 协作流程

blender节点的命名规则

导入glb 模型时，先右键 new Inherited Scene，创建一个新的tscn，（这个里面的节点变更不了，因为绑定了原glb文件）

然后再用这个代替拖进去主场景，godot 会保持他们之间的关系？

后续如果改了glb文件，只要双击打开重新导入一次就行；

