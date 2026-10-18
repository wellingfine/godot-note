# Shader 实用技巧


dot(uv,uv)  二维就是 x平方+y平方

dot(3d,3d) 三维就是 dot(a,b) = |a||b|cos(θ)

要查shader里有什么函数&常量，可以开一个visual shader，新建一个节点然后查
![[Pasted image 20261018155623.png]]

这个必须打开，不然每次改参数的时候，都会影响到所有共同使用到的实例
![[Pasted image 20261018155633.png]]

