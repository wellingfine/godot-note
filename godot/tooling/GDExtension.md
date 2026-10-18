# GDExtension 环境搭建


https://github.com/wellingfine/GDExtension-example

需要编译源码的插件，C++，或者Go写也行

https://docs.godotengine.org/zh-cn/4.x/tutorials/scripting/cpp/gdextension_cpp_example.html

创建一个新目录 
clone https://github.com/godotengine/godot-cpp
指定godot的exe 
E:\godot\Godot_v4.7.1-stable_mono_win64\Godot_v4.7.1-stable_mono_win64.exe --dump-extension-api
生成一个 extension_api.json 

cd godot-cpp
python -m pip install scons

`SCons` 需要对齐大小写，因为没设置环境变量，所以用 python -m
python -m SCons platform=windows custom_api_file=../extension_api.json
这步完成后，生成一个静态库， 在 godot-cpp/bin/

弄好SConstruct 文件之后，运行
```bash
E:\GodotProject\gdext-test>python -m SCons platform=windows
```

打开godot，然后创建项目，指到demo，再运行起来，添加场景，就能找到一个GDExample的节点
极简的GDExtension 就完成了