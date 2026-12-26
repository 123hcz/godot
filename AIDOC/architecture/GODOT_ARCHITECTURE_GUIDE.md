# Godot 引擎源码架构阅读指南

> 适用版本：本仓库快照 **Godot 4.9 dev**（`master`，提交 `1d0a6fe`，2026-12-22）。
> 文中行号均基于该快照，仅作定位参考；函数名与文件路径才是稳定的锚点。

---

## 目录

- [0. 如何使用本文](#0-如何使用本文)
- [1. 全局地图：目录与分层](#1-全局地图目录与分层)
- [2. 五个核心设计思想](#2-五个核心设计思想)
- [3. 分层详解](#3-分层详解)
  - [3.1 core/：对象系统与基础设施](#31-core对象系统与基础设施)
  - [3.2 servers/ + drivers/：引擎功能的"服务层"](#32-servers--drivers引擎功能的服务层)
  - [3.3 scene/：节点树、场景与资源](#33-scene节点树场景与资源)
  - [3.4 main/ + platform/：启动流程与平台抽象](#34-main--platform启动流程与平台抽象)
  - [3.5 modules/ + thirdparty/：可插拔功能与第三方库](#35-modules--thirdparty可插拔功能与第三方库)
  - [3.6 editor/：编辑器](#36-editor编辑器)
  - [3.7 构建系统（SCons）](#37-构建系统scons)
- [4. 四条端到端调用链](#4-四条端到端调用链)
- [5. 推荐阅读路线](#5-推荐阅读路线)
- [6. 动手实验建议](#6-动手实验建议)
- [7. 术语表](#7-术语表)
- [8. 关键文件速查表](#8-关键文件速查表)

---

## 0. 如何使用本文

Godot 的 C++ 代码量在百万行级别，逐文件阅读既不现实也无必要。理解它的正确方式是**先抓住分层与几个贯穿全局的机制，再沿着真实调用链去读代码**。本文按这个思路组织：

1. 第 1 节给出目录结构与分层图，建立"东西在哪里"的直觉。
2. 第 2 节提炼五个贯穿全局的设计思想，后面所有章节都是它们的展开。
3. 第 3 节逐层说明每层"解决什么问题、核心类是什么、关键文件在哪"。
4. 第 4 节用四条真实调用链把各层串起来（一帧的生命周期、一个 2D 精灵如何上屏、一个刚体如何运动、一次脚本调用如何执行）。
5. 第 5 节给出分阶段的阅读路线，可直接当学习计划使用。

建议把本文与 IDE 配合使用：读到某个类时直接跳转定义，顺着调用关系（Go to Definition / Find Usages）验证文中描述。

---

## 1. 全局地图：目录与分层

### 1.1 顶层目录一览

| 目录 | 职责 | 依赖方向 |
|---|---|---|
| `core/` | 对象系统、反射、Variant、容器、数学、OS/线程/内存抽象、文件与资源加载、脚本语言接口、GDExtension C API | 不依赖引擎其他层，只依赖 `thirdparty/` 中少量库 |
| `servers/` | 渲染、物理（2D/3D）、音频、文本、导航、XR、相机、显示等**引擎服务**的抽象接口与默认实现 | 依赖 `core/` |
| `drivers/` | 与具体图形 API / 音频 API 对接的驱动：GLES3、Vulkan、D3D12、Metal、WASAPI/ALSA/CoreAudio、AccessKit | 依赖 `servers/`（主要是 `rendering/`） |
| `scene/` | `Node`/`SceneTree`、2D/3D/GUI/动画/音频节点、`Resource` 体系、`PackedScene`、主题 | 依赖 `core/` 与 `servers/` |
| `modules/` | 可选功能模块：GDScript、物理实现（GodotPhysics / Jolt）、文本服务器实现、导航、C#（mono）、glTF/FBX 导入、网格体素化等 | 依赖 `core/`，多数依赖 `servers/`/`scene/` |
| `editor/` | 编辑器：`EditorNode`、各 Dock、检查器、导入、导出、调试器、插件系统 | 仅在 `TOOLS_ENABLED`（`target=editor`）下编译；依赖以上所有层 |
| `main/` | 程序入口逻辑 `Main::setup/setup2/start/iteration/cleanup`、主计时同步、`Performance` | 组装以上所有层 |
| `platform/` | 各平台入口（Windows/Linux/macOS/Android/iOS/Web/visionOS）、平台 `OS` 与 `DisplayServer` 实现、导出插件 | 依赖 `main/` 与 `core/`/`servers/` |
| `thirdparty/` | 第三方库（freetype、harfbuzz、glslang、vulkan 头、embree、jolt、mbedtls…） | 被各模块引用 |
| `tests/` | 基于 doctest 的单元测试（`scons tests=yes`） | — |
| `doc/` | 类参考 XML（`doc/classes/*.xml`，供 `--doctool` 使用）与 Doxygen 配置 | — |

### 1.2 分层图

```
┌──────────────────────────────────────────────────────────────────────┐
│  editor/           EditorNode · Dock · Inspector · Import · Export   │  仅 TOOLS_ENABLED
│                    Plugin 系统 · Debugger 客户端 · ProjectManager    │
├──────────────────────────────────────────────────────────────────────┤
│  scene/            SceneTree : MainLoop                               │
│                    Node ─► Node2D ─► CanvasItem ─► Control            │
│                         └► Node3D ─► VisualInstance3D ─► MeshInstance3D│
│                    Resource ─► PackedScene / Mesh / Texture / Theme   │
│          │ 只持 RID / 句柄，调用 Server API（薄包装）                   │
├────────▼─────────────────────────────────────────────────────────────┤
│  servers/          RenderingServer   PhysicsServer3D/2D   AudioServer │
│                    TextServer  NavigationServer3D/2D  XRServer  …     │
│                    DisplayServer（窗口/输入/剪贴板）                   │
│          │ 默认实现 + 线程安全包装（命令队列）                           │
├────────▼─────────────────────────────────────────────────────────────┤
│  drivers/ + modules/ 的实现侧                                          │
│                    RasterizerGLES3 │ RendererCompositorRD(Forward+/Mobile)│
│                    RenderingDevice → RenderingDeviceDriver →          │
│                    RenderingContextDriver（Vulkan/D3D12/Metal）       │
│                    GodotPhysics3D / JoltPhysics3D / GodotPhysics2D    │
│                    TextServerAdvanced / TextServerFallback            │
├──────────────────────────────────────────────────────────────────────┤
│  core/             Object ─► RefCounted ─► Resource                   │
│                    ClassDB + GDType（反射）  MethodBind               │
│                    Variant  Callable  Signal  MessageQueue  RID        │
│                    OS  MainLoop  Thread/Mutex  FileAccess/ResourceLoader│
│                    ScriptLanguage / ScriptInstance  GDExtension C API  │
├──────────────────────────────────────────────────────────────────────┤
│  main/ + platform/  WinMain → Main::setup → setup2 → start → run()    │
│                     Main::iteration()（每帧）  OS_*  DisplayServer_*   │
└──────────────────────────────────────────────────────────────────────┘
```

### 1.3 一句话理解各层

- **core** 回答"引擎如何表示数据和对象"：一切对象继承 `Object`，用 `Variant` 统一承载数值，用 `ClassDB`/`GDType` 提供反射，用 `RID` 提供轻量句柄。
- **servers** 回答"引擎能做什么"：渲染、物理、音频……每个领域一个单例服务，只认 `RID`，不认识 `Node`。
- **scene** 回答"游戏如何组织"：用树状的 `Node` 组合场景，`Node` 把用户的操作翻译成对 Server 的调用。
- **modules/drivers** 回答"具体怎么做"：Server 背后的真实实现，可替换、可裁剪。
- **editor** 回答"如何生产内容"：它是运行在同一个引擎之上的一个大型"游戏"，通过 `EditorPlugin` 机制无限扩展。
- **main/platform** 回答"如何启动和运行"：把所有层按正确顺序装配起来，并提供每帧循环。

---

## 2. 五个核心设计思想

### 2.1 一切皆 Object，反射是一等公民

所有可被脚本访问的 C++ 类都直接或间接继承 `core/object/object.h` 中的 `Object`。类通过 `GDCLASS(子类, 父类)` 宏声明，并在静态函数 `_bind_methods()` 中用 `ADD_PROPERTY`、`ADD_SIGNAL`、`ClassDB::bind_method` 等把自己暴露给反射系统；注册则通过 `GDREGISTER_CLASS(类名)` 完成。

反射元数据在 4.9 中由新的 **`GDType` / `ObjectGDType`**（`core/object/gdtype.h`、`object_gdtype.h`）承载：每个类对应一个静态类型描述对象，把属性、方法、信号、常量、枚举统一存成 `GDType::Member` 联合体；`ClassDB` 退化为一个"类名 → `ObjectGDType*`"的注册表。`Object` 上还有一个 `AncestralClass` 位域，让 `is_class("Node")` 这类热点判断只需一次位测试。

理解这条链是理解 Godot 的前提：**编辑器的检查器、脚本的 `node.position = x`、信号的 `connect`、场景文件的序列化，全部走的是同一套反射接口**。

### 2.2 Variant：统一的动态类型载体

脚本层所有值在 C++ 侧都是 `Variant`（`core/variant/variant.h`）。它用 `Type type` 加一个 24/40 字节的联合体存放从 `bool` 到 `Transform3D`、`String`、`Array`、`Dictionary`、`Object*`、`Callable` 在内的约 40 种类型。对象类型存的是 `ObjectID` 而非裸指针，因此 `Variant` 可以安全地跨越对象生命周期（访问时通过 `ObjectDB` 校验）。

### 2.3 Server 单例 + RID：功能与场景解耦

渲染、物理、音频等子系统都是进程级单例（`RenderingServer::get_singleton()` 等），它们**不持有 `Node`**，而是管理大量用 `RID` 标识的裸数据（纹理、网格、刚体、总线……）。`RID`（`core/templates/rid.h`）是一个打包了"槽位索引 + 校验器"的 64 位句柄，由 `RID_Owner<T>`（`core/templates/rid_owner.h`）分配，访问已释放的 RID 会被校验器拦截。

这样设计的好处：场景树的创建销毁不影响 GPU/物理资源；Server 可以在工作线程上批量处理；后端（GodotPhysics / Jolt、GLES3 / Vulkan、内置 / GDExtension 实现）可以整体替换。

### 2.4 Node + SceneTree：组合式的场景树，通知驱动

游戏世界由 `Node`（`scene/main/node.h`）以父子关系组合而成，整棵树由 `SceneTree`（`scene/main/scene_tree.h`，继承 `core/os/main_loop.h` 的 `MainLoop`）驱动。引擎不直接调用节点的各种回调，而是统一通过 `Object::notification(what)` 下发 `NOTIFICATION_*` 常量（进入树、准备好、处理帧、变换改变……），再由 `Node::_notification` 分发到 `_enter_tree`、`_process` 等虚函数和脚本回调。

### 2.5 注册式装配：register_*_types + 四级模块初始化

引擎没有"硬编码的功能列表"。每个子系统提供 `register_xxx_types()`，由 `main/main.cpp` 按依赖顺序调用；`modules/` 下每个模块由构建系统自动生成 `initialize_<name>_module(ModuleInitializationLevel)` 的调用，模块按 **CORE → SERVERS → SCENE → EDITOR** 四个级别依次初始化；GDExtension 动态库也按同样的四个级别初始化。新增一种功能，本质上就是"在正确的级别注册类、单例或 Server 实现"。

---

## 3. 分层详解

### 3.1 core/：对象系统与基础设施

`core/` 是引擎的地基，子目录按职责划分：

| 子目录 | 内容 |
|---|---|
| `object/` | `Object`、`RefCounted`、`ObjectDB`、`ClassDB`、`GDType`、`MethodBind`、`MessageQueue`、`ScriptLanguage`/`ScriptInstance`、`WorkerThreadPool`、`UndoRedo`、`Callable` 的成员函数指针实现 |
| `variant/` | `Variant`、`Callable`、`Signal`、`VariantParser`/`VariantWriter`、各类型的运算/构造/调用分派表 |
| `templates/` | 容器与内存工具：`Vector`、`LocalVector`、`HashMap`、`AHashMap`、`HashSet`、`List`、`RID`、`RID_Owner`、`PagedAllocator`、`CommandQueueMT`、BVH 等 |
| `string/` | `String`（UTF-32）、`StringName`（驻留字符串）、`NodePath`、`TranslationServer` |
| `math/` | `Vector2/3/4`、`Basis`、`Transform3D`、`AABB`、几何算法、BVH、Delaunay 等 |
| `os/` | `OS` 抽象、`MainLoop`、`Thread`、`Mutex`、`Semaphore`、`Time`、内存分配 `Memory` |
| `io/` | `FileAccess`、`DirAccess`、`ResourceLoader`/`ResourceSaver`、`Resource`、`ResourceImporter`、`ConfigFile`、`JSON`、`XMLParser`、`ResourceUID`、网络 `StreamPeer`/`PacketPeer` |
| `config/` | `Engine`、`ProjectSettings`（`project.godot`） |
| `input/` | `Input`、`InputEvent` 体系、`InputMap` |
| `debugger/` | `EngineDebugger`、`ScriptDebugger`、`RemoteDebugger`、`LocalDebugger` |
| `error/`、`profiling/`、`crypto/` | 错误宏（`ERR_FAIL_*`）、性能计数器、加密与哈希 |
| `extension/` | GDExtension：C API 实现（`gdextension_interface.cpp`）、`.gdextension` 加载管理（`GDExtension`/`GDExtensionManager`） |
| `core_bind.cpp`、`register_core_types.cpp` | 暴露给脚本的核心类（`@GlobalScope` 工具函数等）与 core 层全部类/单例的注册 |

#### 3.1.1 Object 的生命周期与 ObjectDB

- 继承链：`Object` → `RefCounted`（引用计数）→ `Resource`、`Script`、`TextServer` 等；`Node`、`MainLoop`、`ScriptLanguage` 等则直接继承 `Object`，由持有者管理生命周期。`Ref<T>`（`core/object/ref_counted.h`）是 `RefCounted` 的智能指针。
- 创建：`memnew(T)` 宏（`core/os/memory.h`）分配内存 → 构造函数里 `Object::_construct_object` 向 **`ObjectDB`** 注册并获得 `ObjectID` → 构造完成后 `_post_initialize()` 发出 `NOTIFICATION_POSTINITIALIZE`。注意 `_post_initialize` 是刻意安排在构造**之后**的，避免在构造期间触发虚调用或脚本回调。
- 销毁：`memdelete` → `predelete_handler` → `Object::_predelete()`（发 `NOTIFICATION_PREDELETE`，释放脚本实例与 GDExtension 实例）→ 析构 → 从 `ObjectDB` 移除。
- `ObjectID`（`core/object/object_id.h`）是 64 位值，编码了"槽位索引 + 校验器"，`ObjectDB::get_instance(id)` 会核对校验器，因此持有一个旧 `ObjectID` 不会误指向新对象。

#### 3.1.2 反射：GDCLASS、ClassDB 与 GDType

- `GDCLASS(MyClass, Base)`（`object.h`）生成 `get_class_static()`、`is_class_ptr()`、静态 `ObjectGDType` 的访问器以及 `_get_bind_methods()` 等胶水。
- `_bind_methods()` 是每个类可选的静态函数，用 `ClassDB::bind_method(D_METHOD("foo", "bar"), &MyClass::foo)` 绑定方法，`ADD_PROPERTY(PropertyInfo(Variant::INT, "count"), "set_count", "get_count")` 绑定属性，`ADD_SIGNAL(MethodInfo("changed"))` 声明信号。它**不是**在程序启动时全部执行，而是在该类第一次被实例化或被查询前由 `initialize_class()` 惰性触发。
- `GDREGISTER_CLASS(MyClass)` / `GDREGISTER_ABSTRACT_CLASS` / `GDREGISTER_VIRTUAL_CLASS` 在各层的 `register_*_types.cpp` 中把类加入 `ClassDB`；`ClassDB::set_current_api(API_CORE / API_EDITOR)` 用来给核心 API 与编辑器 API 分别计算哈希（`extension_api.json` 校验依赖它）。
- 虚函数对脚本的暴露：`GDVIRTUAL_BIND(_process, delta)` 把一个可被子类/脚本覆盖的回调登记到 `ClassDB::add_virtual_method`；`GDVIRTUAL_CALL(_process, delta)` 则是"有脚本覆盖就调脚本，否则调 C++ 默认实现"的统一入口。
- 方法调用有三条路径（`core/object/method_bind.h`）：`call()` 走 `Variant` 参数（最通用）、`validated_call()` 带类型校验、`ptrcall()` 直接用裸指针调用成员函数（GDScript/GDExtension 热路径）。

#### 3.1.3 Variant 与 Callable

- `Variant::Type` 枚举覆盖 `NIL`、`BOOL/INT/FLOAT`、`STRING/STRING_NAME/NODE_PATH`、数学类型（`VECTOR2`…`TRANSFORM3D`、`PROJECTION`）、`COLOR`、`RID`、`OBJECT`、`CALLABLE`、`SIGNAL`、`DICTIONARY/ARRAY` 以及一组 `PACKED_*_ARRAY`。
- 对象类型以 `ObjData { ObjectID id; Object *obj; }` 存储，`Variant::OBJECT` 对 `RefCounted` 会维护引用计数。
- 文本序列化由 `VariantParser`/`VariantWriter`（`core/variant/variant_parser.h`）完成，`.tscn`、`.tres`、`.godot`、`.import` 等文本格式都用它。
- `Callable`（`core/variant/callable.h`）统一三种可调用体：① `ObjectID + 方法名`（普通方法或脚本方法）；② `CallableCustom` 派生类（`callable_bind.h` 的 `bind()`/`unbind()` 参数预绑定、`callable_mp.h` 的成员函数指针、GDScript 的 lambda `gdscript_lambda_callable.h`）；③ 脚本/GDExtension 自定义实现。`Signal` 本质上是"对象 + 信号名"，信号连接表保存在 `Object::signal_map` 中。

#### 3.1.4 MessageQueue：延迟调用

`call_deferred()`、`set_deferred()` 以及 `CONNECT_DEFERRED` 的信号连接，都会被 `MessageQueue::push_callp/push_set/push_notification`（`core/object/message_queue.h`）按 `ObjectID` 入队。主循环在固定时机调用 `MessageQueue::get_singleton()->flush()`（见 3.3.2 与 3.4.3），一次性顺序执行。4.9 把通用部分抽成了 `CallQueue` 基类，`SceneTree::ProcessGroup` 也各自持有一个 `CallQueue` 用于同组内的延迟调用。

#### 3.1.5 MainLoop、OS 与平台抽象

- `MainLoop`（`core/os/main_loop.h`）是 `Object` 的子类，只定义 `initialize()`、`physics_process(delta)`、`process(delta)`、`finalize()` 四个虚函数以及 `iteration_prepare()`/`iteration_end()` 钩子。`SceneTree` 是它的默认实现；用 `--script` 运行一个继承 `MainLoop` 的脚本也可以完全不使用场景树。
- `OS`（`core/os/os.h`）是进程级抽象：时间戳、环境变量、线程、子进程、文件路径、系统信息、电源、日志等，由各平台子类实现并在平台入口处用栈对象构造（构造函数设置 `OS::singleton`）。

#### 3.1.6 脚本语言接口：ScriptLanguage / ScriptInstance

这是 core 层最值得精读的一组抽象（`core/object/script_language.h`、`script_instance.h`）：

- `Script`（`Resource` 子类）代表一份脚本资源，负责 `instance_create(Object*)` 生成 `ScriptInstance`、`can_instantiate()`、`reload()`、提供方法/属性/信号列表、`get_global_name()`（`class_name`）等。
- `ScriptInstance` 是"脚本在某个对象上的实例"：`set/get`（脚本变量）、`get_property_list`、`callp`（脚本方法调用）、`notification`（转发 `NOTIFICATION_*`）、`to_string`、`get_rpc_config` 等。
- `ScriptLanguage` 是语言级别的抽象：`init/finish`、调试钩子（`debug_get_stack_level_*`）、全局常量、模板生成、性能分析；`ScriptServer` 是管理所有语言的静态入口（`register_language`、`get_language(i)`、全局类表）。
- `Object` 通过一个 `ScriptInstance *script_instance` 指针接入脚本。`Object::set_script()` 调用 `Script::instance_create(this)` 创建实例；在编辑器中脚本尚不能实例化时会先放一个 `PlaceHolderScriptInstance` 保存属性默认值。

#### 3.1.7 GDExtension：用 C ABI 暴露整个 core

`core/extension/gdextension_interface.cpp` 把 `ClassDB`、`Variant`、`Object` 的能力以**纯 C 函数指针表**的形式导出（接口定义在 `gdextension_interface.json`，由脚本生成 `gdextension_interface.gen.h`）。`Variant` 的内部访问器（如取 `int*` 的指针）也直接暴露给扩展，以便零拷贝读写。`GDExtension` 类（`gdextension.h`）负责打开动态库、调用入口函数、注册类与脚本语言。内置 `modules/` 与 GDExtension 的区别见 3.5.4。

---

### 3.2 servers/ + drivers/：引擎功能的"服务层"

#### 3.2.1 Server 是什么

`servers/` 下的每个子目录对应一个引擎子系统，对外都是一个 `Object` 子类的单例：

| Server | 头文件 | 职责 |
|---|---|---|
| `RenderingServer` | `servers/rendering/rendering_server.h` | 纹理、材质、网格、实例、相机、视口、灯光、环境、粒子、画布（2D）等一切渲染资源与命令 |
| `PhysicsServer3D` / `PhysicsServer2D` | `servers/physics_3d/physics_server_3d.h`、`servers/physics_2d/physics_server_2d.h` | 刚体、区域、形状、关节、空间步进与查询 |
| `AudioServer` | `servers/audio/audio_server.h` | 音频总线、效果链、播放实例、混音回调 |
| `TextServer` + `TextServerManager` | `servers/text/text_server.h` | 字体加载、字形、文本塑形（shaping）、双向文本 |
| `NavigationServer3D` / `NavigationServer2D` | `servers/navigation_3d/…`、`servers/navigation_2d/…` | 导航地图、区域、代理、障碍、路径查询 |
| `XRServer` | `servers/xr/xr_server.h` | XR 接口与追踪器管理 |
| `CameraServer` | `servers/camera/camera_server.h` | 摄像头输入源 |
| `DisplayServer` | `servers/display/display_server.h` | 窗口、屏幕、鼠标光标、剪贴板、输入法、虚拟键盘、对话框等与窗口系统交互的能力 |
| `MovieWriter` | `servers/movie_writer/` | `--write-movie` 的帧输出 |

`servers/register_server_types.cpp` 做两件事：`register_server_types()` 把各 Server 类注册进 `ClassDB`（使脚本能调用 `RenderingServer.*`），`register_server_singletons()` 把实例以 `Engine::Singleton` 的形式登记，供脚本层以同名全局访问。

**scene 层的 Node 只是 Server 数据的薄包装**。例如 `MeshInstance3D` 持有一个 `RID instance`，`set_mesh()` 实际调用 `RenderingServer::instance_set_base(instance, mesh->get_rid())`；`RigidBody3D` 持有 `RID` 并调用 `PhysicsServer3D::body_*`。理解了这一点，就能明白为什么"改一个属性"在代码里往往只是向某个 Server 发一条命令。

#### 3.2.2 线程安全的 Server：命令队列 + 包装类

Server 可能运行在独立线程（渲染线程、物理线程）。为了既保证线程安全又不让调用者关心线程归属，Godot 用 `servers/server_wrap_mt_common.h` 里的 `FUNC0R`/`FUNC1R`/…/`FUNCRID` 宏族生成转发方法：调用线程与服务器线程不同时，把"成员函数指针 + 参数"压入 `CommandQueueMT`（`core/templates/command_queue_mt.h`），否则直接调用。

- 渲染：`RenderingServerDefault`（`servers/rendering/rendering_server_default.h`）自身内嵌 `command_queue` 与可选的 `render_thread`，并通过 `RSG::*`（`rendering_server_globals.h`）访问各子存储。
- 物理：`PhysicsServer3DWrapMT`（`servers/physics_3d/physics_server_3d_wrap_mt.h`）包裹真实实现；`modules/godot_physics_3d/register_types.cpp` 中先 `memnew(GodotPhysicsServer3D(using_threads))` 再 `memnew(PhysicsServer3DWrapMT(physics_server_3d, using_threads))`。主线程只投递命令，物理线程在 `step()` 时真正求解，`sync()`/`end_sync()` 用于对齐帧边界。2D 完全对称。

#### 3.2.3 渲染分层链（最值得理解的架构）

从脚本可见的接口到 GPU，渲染分为清晰的几层，每层一个代表文件：

```
RenderingServer                     公开接口（纯虚），按资源类型分组：texture_* / material_* / mesh_* /
  │                                 instance_* / camera_* / viewport_* / canvas_item_* / light_* / environment_*
  ▼
RenderingServerDefault              默认实现：命令队列、线程管理，持有 RSG::* 后端指针
  │                                 _init() 装配 → _draw() 每帧驱动
  ▼
RendererSceneCull · RendererCanvasCull · RendererViewport
  │                                 场景数据与剔除：RID_Owner<Instance>、相机、可见性、画布项
  ▼
RendererCompositor                  后端工厂：create() 返回当前后端，提供 get_scene()/get_canvas()/各 storage
  │
  ├───────────────────────────────┐
  ▼                               ▼
RasterizerGLES3                  RendererCompositorRD          具体后端（二选一，由 rendering_method 决定）
(drivers/gles3/)                 (servers/rendering/renderer_rd/)
直接走 OpenGL 3                  基于 RenderingDevice
  │                               │  ├─ forward_clustered/   → Forward+
  │                               │  ├─ forward_mobile/     → Mobile
  ▼                               ▼
                              RenderingDevice               统一的现代 GPU 抽象：缓冲、纹理、管线、
                                │                           着色器、描述符集、绘制/计算列表
                                ▼
                              RenderingDeviceDriver         纯虚接口，以 Vulkan 语义为准
                                ▼
                              RenderingContextDriver        设备与窗口表面（surface）管理
                                │
                                ├─ drivers/vulkan/  ├─ drivers/d3d12/  └─ drivers/metal/
```

要点：

- `RendererSceneRender`（`renderer_scene_render.h`）是"3D 场景怎么画"的抽象，`RendererCanvasRender`（`renderer_canvas_render.h`）是"2D 画布怎么画"的抽象；`RenderingMethod`（`rendering_method.h`）则描述一个渲染方法需要提供的能力。`RendererSceneCull` 本身继承 `RenderingMethod`，把剔除与渲染入口衔接起来。
- `RenderingServerDefault::_draw()` 的每帧顺序：`begin_frame → scene->update → canvas->update → particles → render_probes → viewport->draw_viewports → canvas_render->update → end_frame`。
- `DisplayServer` 的各平台实现负责创建 `RenderingContextDriver` 并调用 `RendererCompositorRD::make_current()`，这就是窗口系统与渲染后端粘合的地方。
- 着色器：`servers/rendering/shader_language.*`（词法/语法）、`shader_compiler.*`（编译到目标后端）、`renderer_rd/shaders/*.glsl` 与 `drivers/gles3/shaders/*.glsl` 在**构建期**由 `glsl_builders.py`/`gles3_builders.py` 编成 C++ 源码。

#### 3.2.4 物理后端的选型与扩展

- `PhysicsServer3DManager`（`servers/physics_3d/physics_server_3d_manager.h`）读取项目设置 `physics/3d/physics_engine`，在已注册的后端中按名选择（`"GodotPhysics3D"`、`"Jolt Physics"`，均由对应模块在 `register_server_types.cpp` 中注册），找不到则回退默认后端，再失败退到 `PhysicsServer3DDummy`。
- `PhysicsServer3DExtension`（`physics_server_3d_extension.h`）把所有虚方法用 `GDVIRTUAL` 转发，让 GDExtension 也能实现一套物理后端。
- 2D/3D 分开的原因：数学类型（`Vector2/Transform2D` vs `Vector3/Transform3D`）、形状与关节类型完全不同，可分别裁剪（`PHYSICS_2D_DISABLED`/`PHYSICS_3D_DISABLED`），且 3D 常用独立物理线程而 2D 更轻量。

#### 3.2.5 音频、文本、导航速览

- **AudioServer**：内部是 `Vector<Bus*> buses`，每条总线有若干通道缓冲和效果链（`AudioEffect` → `AudioEffectInstance`，实现位于 `servers/audio/effects/`）。播放中的每个流是一个 `AudioStreamPlaybackListNode`，挂在 `SafeList playback_list` 上：主线程创建/删除节点，音频线程在 `_driver_process() → _mix_step()` 中混音，用状态机（`PLAYING`、`FADE_OUT_TO_DELETION` 等）做无锁切换。
- **TextServer**：接口覆盖字体与塑形（`font_*`、`shaped_text_*`）。`TextServerManager` 持有多个实现并指定一个主接口，代码中随处可见的宏 `TS` 就是 `TextServerManager::get_singleton()->get_primary_interface()`。实现在 `modules/text_server_adv/`（复杂文本，依赖 harfbuzz/ICU）与 `modules/text_server_fb/`（极简回退）。
- **NavigationServer**：与物理相同的 Manager 模式，实现在 `modules/navigation_3d/`、`modules/navigation_2d/`；`servers/nav_heap.h` 是 A* 用的带索引二叉堆。

---

### 3.3 scene/：节点树、场景与资源

#### 3.3.1 目录结构

| 子目录 | 内容 |
|---|---|
| `main/` | `Node`、`SceneTree`、`SceneTreeFTI`、`Viewport`、`Window`、`CanvasItem`、`CanvasLayer`、`Timer`、`HTTPRequest`、`MultiplayerAPI`、`InstancePlaceholder`、`MissingNode` |
| `resources/` | 各类 `Resource`：`PackedScene`、`Mesh`、`Texture`、`Material`、`Shader`、`Shape2D/3D`、`World2D`、`Theme`、`Font`、`Animation`、`StyleBox`、`Environment`、`TileSet` 等 |
| `2d/` | `Node2D`、`Sprite2D`、`Camera2D`、`TileMap`、`Light2D`、粒子、`physics/`（`CollisionObject2D`、`RigidBody2D`、`CharacterBody2D`、`Area2D`…）、`navigation/` |
| `3d/` | `Node3D`、`VisualInstance3D`、`MeshInstance3D`、`Camera3D`、`Light3D`、`Skeleton3D`、粒子、`physics/`（`PhysicsBody3D`、`RigidBody3D`、`CharacterBody3D`、`Area3D`、`CollisionShape3D`…）、`navigation/`、`xr/` |
| `gui/` | `Control`、`Container` 及各种 UI 控件（`Button`、`Label`、`Panel`、`LineEdit`…） |
| `animation/` | `AnimationPlayer`、`AnimationMixer`、`AnimationTree`、`AnimationNode`、`Tween` |
| `audio/` | `AudioStreamPlayer`（内部类 `AudioStreamPlayerInternal`） |
| `theme/` | `ThemeDB`、`ThemeOwner`、默认主题 |
| `debugger/` | 运行时节点选择、远程场景树辅助 |

#### 3.3.2 Node：数据、生命周期与通知

`Node`（`scene/main/node.h`）把全部字段收拢在一个 `struct Data data` 中，核心字段：`name`、`parent`、`children`、`owner`（场景归属，决定能否被 `PackedScene` 保存）、`owned_unique_nodes`（`%UniqueName`）、`tree`、`viewport`、`process_mode`、`process_priority`、`process_group`、`scene_file_path`、`instance_state`（来自 `PackedScene` 的 `SceneState`）。

**从 `add_child` 到 `_ready`**（`scene/main/node.cpp`）：

1. `add_child()` → `_add_child_nocheck()`：插入 `children`、设置 `parent`、发 `NOTIFICATION_PARENTED`；若父节点已在树中则调用子节点的 `_set_tree(data.tree)`。
2. `_set_tree()` → `_propagate_enter_tree()`：沿父链继承 `tree`/`viewport`，把节点加入所属分组，发 `NOTIFICATION_ENTER_TREE` → 调用虚函数 `_enter_tree()` → 发信号 `tree_entered` → `SceneTree::node_added()`；然后递归子节点。
3. `_propagate_ready()`：先递归子节点，再发 `NOTIFICATION_POST_ENTER_TREE`，首次进入树时发 `NOTIFICATION_READY` → 虚函数 `_ready()` → 信号 `ready`。`Node::_notification` 在收到 `NOTIFICATION_READY` 时会检查脚本是否覆盖了 `_process`/`_physics_process`/`_input` 等，若是则自动开启对应处理。
4. `remove_child()` 触发 `_propagate_exit_tree()`（`_exit_tree()`、`NOTIFICATION_EXIT_TREE`、`tree_exited`），`queue_free()` 则把节点放入 `SceneTree::delete_queue`，在当前帧末尾 `_flush_delete_queue()` 统一删除。

常用通知常量（`Node::Notification`）：`ENTER_TREE=10`、`EXIT_TREE=11`、`READY=13`、`PAUSED=14`、`UNPAUSED=15`、`PHYSICS_PROCESS=16`、`PROCESS=17`、`PARENTED=18`、`UNPARENTED=19`、`INTERNAL_PROCESS=25`、`INTERNAL_PHYSICS_PROCESS=26`、`POST_ENTER_TREE=27`、`DISABLED=28`、`ENABLED=29`；`CanvasItem::NOTIFICATION_DRAW=30`、`TRANSFORM_CHANGED`（`Node3D`/`CanvasItem` 为 2000）。

`propagate_notification()` 自父向子递归调用 `notification()`，期间 `data.blocked++` 禁止修改树结构。节点路径解析在 `get_node_or_null()` 中逐段处理 `"."`、`".."`、`"%UniqueName"`（查 `owner` 的 `owned_unique_nodes`）与绝对路径。

#### 3.3.3 SceneTree：一帧里发生了什么

`SceneTree`（`scene/main/scene_tree.h`）继承 `MainLoop`，持有根 `Window`（`root`）、`current_scene`、分组表 `group_map`、变换脏列表 `xform_change_list`、删除队列、`SceneTreeTimer` 与 `Tween` 列表、`MultiplayerAPI`。`Main::iteration()`（见 3.4.3）每帧调用它的四个钩子，内部顺序如下：

**每个物理步（`physics_process(delta)`）**：
`current_frame++` → `flush_transform_notifications()` → `MainLoop::physics_process` → 发信号 `physics_frame` → `_process(true)`（执行所有可处理节点的 `NOTIFICATION_INTERNAL_PHYSICS_PROCESS`、`NOTIFICATION_PHYSICS_PROCESS`）→ `_flush_ugc()` → `MessageQueue::flush()` → `process_timers()` → `process_tweens()` → `flush_transform_notifications()` → `_flush_delete_queue()` → `_call_idle_callbacks()`。

**每个渲染帧（`process(delta)`）**：
`SceneTreeFTI::frame_update(root, true)`（物理插值第一遍）→ `MainLoop::process` → `MultiplayerAPI::poll()` → 发信号 `process_frame` → `MessageQueue::flush()` → `flush_transform_notifications()` → `_process(false)`（`NOTIFICATION_INTERNAL_PROCESS`、`NOTIFICATION_PROCESS`）→ `_flush_ugc()` → `MessageQueue::flush()` → `flush_transform_notifications()` → `_flush_scene_change()`（`change_scene_to_*` 的延迟切换）→ `process_timers()` → `process_tweens()` → `flush_transform_notifications()` → `_flush_delete_queue()` → `_flush_accessibility_changes()` → `_call_idle_callbacks()` → `SceneTreeFTI::frame_update(root, false)` → `RenderingServer::pre_draw()`。

**处理分组 ProcessGroup**：节点通过 `set_process(true)` 等被加入其 `process_group`（默认 `default_process_group`，设置了 `process_thread_group` 的节点会成为新组的根）。`_process_group()` 先 flush 组内 `CallQueue`，按 `process_priority`（同优先级按树序）排序后遍历节点，跳过不可处理或已被移除的节点，最后再次 flush。标记为子线程处理的组会通过 `WorkerThreadPool::add_template_group_task` 并行执行。

**暂停与 process_mode**：`SceneTree::set_pause()` 通知物理服务器 `set_active(false)` 并向根节点传播 `_propagate_pause_notification`，只对"可处理状态发生变化"的节点发 `NOTIFICATION_PAUSED/UNPAUSED`。`Node::_can_process(paused)` 的规则：`INHERIT` 取 `process_owner` 的模式，`DISABLED` 永不处理，`ALWAYS` 总是处理，`PAUSABLE` 仅未暂停时处理，`WHEN_PAUSED` 仅暂停时处理。

**变换通知**：`Node3D`/`Node2D` 修改变换时不立即递归更新子节点，而是把自己挂入 `xform_change_list`，由 `flush_transform_notifications()` 统一发 `NOTIFICATION_TRANSFORM_CHANGED`，避免一帧内重复计算。

#### 3.3.4 SceneTreeFTI：固定时间步插值

物理以固定频率（默认 60 Hz）运行，渲染帧率往往不同，直接把物理步的变换拿来渲染会抖动。`SceneTreeFTI`（`scene/main/scene_tree_fti.h`）为每个启用插值的 `Node3D` 保留前后两个物理步的变换（`tick_xform_list[2]` 双缓冲），在 `frame_update()` 中按 `Engine::get_physics_interpolation_fraction()` 计算插值后的全局变换并下发到 `RenderingServer`。为了降低开销，它用脏标记和按树深度分桶的 `dirty_node_depth_lists` 避免遍历整棵树。

#### 3.3.5 从 Node 到各 Server 的桥接点

| 场景节点 | 关键调用 | 位置 |
|---|---|---|
| `CanvasItem`（2D 绘制基类） | 持 `RID canvas_item`；`draw_line()` 等 → `RenderingServer::canvas_item_add_*`；`queue_redraw()` → `canvas_item_clear` + 重新触发 `NOTIFICATION_DRAW` → `_draw()` | `scene/main/canvas_item.cpp` |
| `Node2D` | 在 `CanvasItem` 之上维护 `position/rotation/scale/skew` 与缓存的 `Transform2D`，脏标记延迟重算 | `scene/2d/node_2d.cpp` |
| `VisualInstance3D` | 构造时 `RenderingServer::instance_create()`；`set_base()` → `instance_set_base()`；变换 → `instance_set_transform()`；可见性 → `instance_set_visible()` | `scene/3d/visual_instance_3d.cpp` |
| `Node3D` | 维护本地/全局 `Transform3D`，用 `TransformDirty` 位掩码惰性更新，并向 `xform_change_list` 登记变化 | `scene/3d/node_3d.cpp` |
| `CollisionObject3D`（`PhysicsBody3D`/`Area3D`/`StaticBody3D` 的基类） | 构造时 `PhysicsServer3D::body_create()` 或 `area_create()`；进出树时 `body_set_space()`/`area_set_space()` | `scene/3d/physics/collision_object_3d.cpp`、`physics_body_3d.cpp` |
| `RigidBody3D`/`AnimatableBody3D`/`PhysicalBone3D` | `body_set_state_sync_callback(rid, callable_mp(this, &_body_state_changed))`，物理步后由服务器回调把新变换写回节点 | `scene/3d/physics/rigid_body_3d.cpp` |
| `Shape3D`/`Shape2D` | 构造时 `PhysicsServer3D::shape_create()`，`CollisionShape3D` 把形状 RID 挂到父 `CollisionObject3D` 上 | `scene/resources/3d/shape_3d.cpp` |
| `AudioStreamPlayer` | 通过 `AudioStreamPlayerInternal` 调 `AudioServer::start_playback_stream()/stop_playback_stream()` | `scene/audio/audio_stream_player.cpp` |

#### 3.3.6 Resource 与 PackedScene

- `Resource`（`core/io/resource.h`，注意在 core 而非 scene）：继承 `RefCounted`，带 `path`、`resource_local_to_scene`、`changed` 信号，并由全局 `ResourceCache` 按 `res://` 路径缓存，保证同一路径只加载一份。
- `ResourceLoader`（`core/io/resource_loader.h`）维护 `ResourceFormatLoader` 列表，按扩展名选择加载器（`.tscn/.tres` 由 `scene/resources/resource_format_text.cpp` 解析，导入资源由 `core/io/resource_importer.h` 的 `ResourceFormatImporter` 转发到 `.godot/imported/` 产物），并提供 `load_threaded_*` 多线程加载。
- `PackedScene`（`scene/resources/packed_scene.cpp`）内部是一个 `SceneState`：扁平数组 `names`、`variants`、`node_paths`，每个节点的 `NodeData{parent, owner, type, name, instance, index, properties, groups}`，以及 `connections`（信号连接）和 `editable_instances`。`instantiate()` 遍历 `NodeData` 创建节点、设置属性/分组/连接；遇到尚未加载的脚本或实例化场景时用 `MissingNode`、`InstancePlaceholder` 占位。

#### 3.3.7 Viewport、Window 与 Control 布局

- `Viewport : Node` 持有 `RID viewport`，并把 `CanvasItem` 挂到自己的 canvas 上；`World2D`/`World3D` 提供 2D 画布与物理空间、3D 场景与物理空间。`Viewport::get_texture()` 返回 `ViewportTexture`，用于把视口内容当纹理使用。
- `Window : Viewport`，对应 `DisplayServer` 的一个原生窗口；根 `Window` 由 `SceneTree` 创建，嵌入子窗口由 `Viewport::_sub_window_*` 管理。
- 输入事件路径：`DisplayServer` → `Input::parse_input_event()` → `Window` → `Viewport::push_input()` → `_gui_input_event()`（命中测试找到目标 `Control` 并沿父链调用 `_gui_input`）→ 未处理则由 `SceneTree::_call_input_pause()` 按分组 `_vp_input`、`_vp_shortcut_input`、`_vp_unhandled_input`、`_vp_unhandled_key_input` 逆序派发给节点。
- `Control : CanvasItem` 用 `anchor[4]` + `offset[4]` + `grow` 描述布局，`size_flags` 与 `custom_minimum_size` 供 `Container` 分配空间；主题通过 `ThemeOwner` 沿类型变体 → 节点类型 → 父链 → `ThemeDB` 默认主题查找。

---

### 3.4 main/ + platform/：启动流程与平台抽象

#### 3.4.1 平台入口

每个平台在 `platform/<name>/` 下提供自己的入口函数，模式完全一致：构造平台 `OS_*` 对象（构造函数设置 `OS::singleton`）→ `Main::setup()` → `Main::start()` → 进入平台消息循环并反复调用 `Main::iteration()` → `Main::cleanup()`。

| 平台 | 入口 | 消息循环 |
|---|---|---|
| Windows | `platform/windows/godot_windows.cpp`（`WinMain`） | `OS_Windows::run()`；`DisplayServerWindows::WndProc` 处理窗口消息，`process_events()` 泵消息，并在其中调用 `Main::iteration()` |
| Linux/BSD | `platform/linuxbsd/godot_linuxbsd.cpp` | `OS_LinuxBSD::run()`；X11 与 Wayland 各有 `DisplayServer` 实现 |
| macOS | `platform/macos/godot_main_macos.mm` | Cocoa `NSApplication` 事件循环 |
| Android | `platform/android/java_godot_lib_jni.cpp`（`GodotLib.setup/step`） | 由 Java 层每帧调用 JNI `step` → `Main::iteration()` |
| iOS / visionOS | `platform/ios/main_ios.mm` + Swift 应用委托 | `UIApplicationMain` 事件循环 |
| Web | `platform/web/web_main.cpp` | Emscripten `emscripten_set_main_loop` 回调 |

`DisplayServer` 同样由各平台实现（`display_server_windows.cpp`、`display_server_x11.cpp`、`display_server_wayland.cpp`、`display_server_macos.mm`、`display_server_android.cpp`、`display_server_ios.mm`、`display_server_web.cpp`），并通过 `DisplayServer::register_create_function()` 登记创建函数；`Main::setup2()` 根据项目设置 `display/display_server/driver` 或 `--display-driver` 调用 `DisplayServer::create()`，失败时按注册表回退（headless 总是可用）。

#### 3.4.2 启动顺序：`Main::setup()` / `setup2()` / `start()`

`main/main.cpp` 是整台引擎的"装配车间"，阅读时抓两条线：**类型注册**与**单例创建**。

```
Main::setup()
  Thread::make_main_thread() → OS::initialize()
  Engine                                   （Engine 单例：版本、特性、帧计数、单例表）
  register_core_types() + register_core_driver_types()
  PackedData、ProjectSettings（读取 project.godot）、register_core_settings()
  TranslationServer、TextServerManager（先放入 TextServerDummy 占位）
  PhysicsServer3D/2DManager、NavigationServer3D/2DManager::initialize_server_manager()
  解析命令行参数（--path/--editor/--headless/--rendering-driver/--script/--main-pack…）
  设置 physics_ticks_per_second、max_physics_steps_per_frame、max_fps 等

Main::setup2()
  register_server_types()                  ← 注册 Server 类
  initialize_modules(LEVEL_SERVERS) + GDExtension(SERVERS)
  Input
  DisplayServer::create()                  ← 窗口系统就绪
  RenderingServerDefault + init()          ← 渲染后端（GLES3 或 RenderingDevice）就绪
  AudioServer、XRServer，选择 TextServer
  ThemeDB 初始化，NavigationServer3D/2D 实现
  register_scene_types() + register_driver_types() + register_scene_singletons()
  initialize_modules(LEVEL_SCENE) + GDExtension(SCENE)
  [TOOLS_ENABLED] register_editor_types() → initialize_modules(LEVEL_EDITOR)
  register_platform_apis()                 ← 平台专属类（如 PlatformUtils）
  CameraServer::create()，PhysicsServer3D/2DManager::initialize_server()   ← 物理后端实例化
  register_server_singletons()
  ScriptServer::init_languages()           ← GDScript 等 ScriptLanguage 就绪
  加载默认主题、默认音频总线布局、全局着色器参数

Main::start()
  创建主循环：默认 SceneTree；--script 时实例化自定义 MainLoop 子类
  OS::set_main_loop()，SceneTree 创建根 Window
  [游戏模式] 加载 autoload（两遍：先注册全局名，再实例化并 add_child 到 root）
            → ResourceLoader::load(application/run/main_scene) → PackedScene::instantiate() → add_child
  [编辑器模式] memnew(EditorNode) 并挂到 root；--project-manager 时创建 ProjectManager
```

初始化级别枚举定义在 `modules/register_module_types.h`（`MODULE_INITIALIZATION_LEVEL_CORE / SERVERS / SCENE / EDITOR`），与 GDExtension 的初始化级别一一对应。

#### 3.4.3 每帧循环：`Main::iteration()`

```
main_timer_sync.advance(physics_step, ticks_per_second)
    → MainFrameTime { physics_steps, process_step, interpolation_fraction }
XRServer::_process()
for (每个 physics_steps)                      ← 一帧可能执行 0~N 个物理步
    Input::flush_buffered_events()（agile 模式）
    main_loop->iteration_prepare()           ← SceneTreeFTI 滚动插值缓冲
    PhysicsServer3D/2D::sync() + flush_queries()
    main_loop->physics_process(step)         ← 节点 _physics_process
    NavigationServer2D/3D::physics_process()
    MessageQueue::flush()
    PhysicsServer3D/2D::end_sync() + step()  ← 真正求解
    MessageQueue::flush()
    main_loop->iteration_end()
Input::flush_buffered_events()
main_loop->process(step)                     ← 节点 _process
MessageQueue::flush()
NavigationServer2D/3D::process()
RenderingServer::sync()
RenderingServer::draw(wants_present, step)   ← 提交本帧渲染
GDExtensionManager::frame()，各 ScriptLanguage::frame()
AudioServer::update()
EngineDebugger::iteration()，Performance 统计，MovieWriter::add_frame()
OS::add_frame_delay()                        ← 按 max_fps / 低功耗模式休眠
```

`MainTimerSync`（`main/main_timer_sync.cpp`）负责决定本帧执行几个物理步：把真实流逝时间累加到余数上，看能容纳几个 `1/physics_ticks_per_second`；超过 `max_physics_steps_per_frame` 的部分直接丢弃以免"死亡螺旋"；`interpolation_fraction` 交给 `SceneTreeFTI` 做变换插值，`DeltaSmoother` 用来平滑 `process_step` 的抖动。

#### 3.4.4 `Main::cleanup()`

销毁顺序严格是创建顺序的逆序：先 `main_loop`（`SceneTree` 析构会释放整棵树），再各 Server（`rendering_server->finish()` 后 `memdelete`），最后 `unregister_*_types()`、`ProjectSettings`、`Engine`、`OS`。读这段代码可以快速反推出"谁依赖谁"。

---

### 3.5 modules/ + thirdparty/：可插拔功能与第三方库

#### 3.5.1 一个模块长什么样

每个 `modules/<name>/` 至少包含：

- `SCsub`：SCons 脚本，用 `env.add_source_files(env.modules_sources, "*.cpp")` 把源码加入模块库；可读取构建选项（如 `env["tools"]`、`env["target"]`）决定编译哪些文件。
- `register_types.cpp`：实现 `initialize_<name>_module(ModuleInitializationLevel p_level)` 与 `uninitialize_<name>_module(p_level)`，在合适的级别调用 `GDREGISTER_CLASS`、`ScriptServer::register_language`、`PhysicsServer3DManager::register_server` 等。以 `modules/gdscript/register_types.cpp` 为例，它在 SERVERS/SCENE 级别创建 `GDScriptLanguage` 并 `ScriptServer::register_language(script_language_gd)`，在 EDITOR 级别注册 LSP 与导出插件。
- 可选 `config.py`：提供 `can_build(env)`、`is_buildable(env)`、`configure(env)` 等钩子，用于依赖检测（如 `mono` 检测 .NET SDK）。
- 可选 `doc_classes/*.xml`、`tests/`：类参考文档与单元测试。

构建系统 `methods.py` 的 `detect_modules()` 扫描所有带 `SCsub` 或 `config.py` 的目录，并生成两个文件：`modules_enabled.gen.h`（`MODULE_<NAME>_ENABLED` 宏，供 `#ifdef`）和 `register_module_types.gen.cpp`（`initialize_modules()` / `uninitialize_modules()` 中对每个模块的 switch 调用）。`module_<name>_enabled=no` 可以关闭任一模块，`modules_enabled_by_default=no` 则只编译显式开启的模块。

#### 3.5.2 关键模块速览

| 模块 | 作用 |
|---|---|
| `gdscript/` | GDScript 语言（见下） |
| `godot_physics_2d/`、`godot_physics_3d/` | 默认物理后端 `GodotPhysicsServer2D/3D` |
| `jolt_physics/` | 可选的 3D 物理后端 `JoltPhysicsServer3D`（基于 thirdparty/jolt_physics） |
| `text_server_adv/`、`text_server_fb/` | 文本服务器实现 |
| `navigation_2d/`、`navigation_3d/` | 导航服务器实现（含 Recast 导航网格烘焙、RVO 避让） |
| `mono/` | C# 支持：`CSharpScript`/`CSharpInstance`/`CSharpLanguage` 实现 `Script`/`ScriptInstance`/`ScriptLanguage` 三件套 |
| `gltf/`、`fbx/`、`csg/`、`gridmap/`、`tilemap/`、`meshoptimizer/` | 模型导入、CSG 建模、网格地图、瓦片地图等 |
| `freetype/`、`msdfgen/`、`svg/` | 字体与矢量图形 |
| 图片格式 `png/ jpg/ webp/ bmp/ tga/ dds/ ktx/ hdr/ exr(tinyexr)/ astcenc/ basis_universal/ etcpak/ bcdec/ cvtt/ betsy` | 解码与压缩 |
| 音频 `ogg/ vorbis/ mp3/ theora/` | 解码 |
| 网络 `enet/ websocket/ webrtc/ upnp/ jsonrpc/ multiplayer/` | 多人与网络协议 |
| `openxr/ mobile_vr/ webxr/ visionos_xr` | XR 接口 |
| `lightmapper_rd/ raycast/ xatlas_unwrap/ vhacd` | 光照烘焙、GPU 拾取、UV 展开、凸分解 |
| `glslang/` | 着色器编译（SPIR-V） |
| `visual_shader/`、`noise/`、`interactive_music/` | 可视化着色器、噪声、交互音乐 |

#### 3.5.3 GDScript 编译与执行管线

`modules/gdscript/` 下的文件按阶段排列：

```
源码 .gd
  │ GDScriptTokenizer            gdscript_tokenizer.cpp      词法分析（gdscript_tokenizer_buffer 缓存 token 流）
  ▼
GDScriptParser                   gdscript_parser.cpp         递归下降解析 → AST（ClassNode/FunctionNode/SuiteNode/…）
  ▼
GDScriptAnalyzer                 gdscript_analyzer.cpp       类型推断与检查、reduce_expression、警告
  ▼
GDScriptCompiler                 gdscript_compiler.cpp       遍历 AST 生成字节码
  │  通过 GDScriptCodeGenerator 抽象（gdscript_codegen.h），后端为 GDScriptByteCodeGen（gdscript_byte_codegen.cpp）
  ▼
GDScriptFunction                 gdscript_function.h/.cpp    常量池、栈大小、行号表、Opcode 列表
  ▼
虚拟机                           gdscript_vm.cpp             GDScriptFunction::call 内按 opcode 解释执行
```

- `GDScript`（`gdscript.h`）是 `Script` 子类，保存 `member_functions`（函数名 → `GDScriptFunction*`）、`member_indices`（变量 → 槽位/类型/getter/setter）、`_signals`、`static_variables`、`subclasses`（内部类）以及热重载所需的旧成员表；`GDScriptInstance : ScriptInstance` 持有每个对象实例的 `TightLocalVector<Variant> members`。
- `GDScriptCache`（`gdscript_cache.h`）按路径缓存 `GDScript` 与解析结果，`preload`/`load` 与 `class_name` 全局类都经它复用。
- `await` 编译成 `OPCODE_AWAIT*`：执行时把当前 `GDScriptFunctionState`（保存栈、指令指针、实例）挂起并连接目标信号，信号到来后 `resume()` 继续。
- `gdscript_lambda_callable.h` 实现闭包，`gdscript_rpc_callable.h` 实现 `@rpc`，`gdscript_utility_functions.cpp` 是内置全局函数表，`gdscript_linter`/`gdscript_disassembler` 服务于编辑器与调试，`editor/` 子目录提供补全与文档注释，`language_server/` 是 LSP 服务端。

#### 3.5.4 内置模块与 GDExtension 的区别

| | 内置模块（`modules/`） | GDExtension |
|---|---|---|
| 链接方式 | 编译期直接链进可执行文件 | 运行期 `OS::open_dynamic_library` 加载 `.gdextension` 指定的动态库 |
| 接口 | 直接使用 C++ API（`ClassDB::register_class<T>`、`GDREGISTER_CLASS`） | 只能使用 `gdextension_interface.gen.h` 中的 C 函数指针表，无 C++ ABI 依赖 |
| 注册类 | `register_types.cpp` | `GDExtensionClassCreationInfo` + `ClassDB::register_extension_class` |
| 脚本语言 | 直接 `ScriptServer::register_language(new Lang)` | `ScriptLanguageExtension`（`core/object/script_language_extension.h`）把虚函数转发给扩展 |
| 初始化级别 | 同样四级 | 同样四级，由 `GDExtensionManager::initialize_extensions(level)` 触发 |
| 热重载 | 无 | 支持 `reloadable` |

---

### 3.6 editor/：编辑器

编辑器只在 `TOOLS_ENABLED`（`target=editor`）下编译，它本身是运行在引擎之上的一个"大程序"：`EditorNode` 被作为节点挂到 `SceneTree` 的根 `Window` 下。

#### 3.6.1 EditorNode 与 Dock

`EditorNode : Node`（`editor/editor_node.h`，不是 `Control`）持有一个 `Control *gui_base` 作为整棵 UI 的根，以及：

- 数据：`EditorData`（已打开场景与编辑状态）、`EditorSelection`、`EditorSelectionHistory`、`EditorFolding`。
- 子系统：`EditorLog`（Output 面板后端）、`EditorResourcePreview`、`EditorExport`、`EditorFileSystem`（`editor/file_system/`）、`EditorUndoRedoManager`（按场景维护 `UndoRedo`，是 `EditorPlugin::get_undo_redo()` 的来源）、`EditorSettings`。
- 布局：`EditorDockManager`（`editor/docks/editor_dock_manager.h`）管理各 Dock 的注册与布局；`EditorMainScreen` 管理 2D/3D/Script/AssetLib 主屏切换；`EditorSceneTabs`、`EditorTitleBar`、`EditorRunBar`。
- 被编辑场景的根视口 `SubViewport *scene_root`。

常用 Dock 在 `editor/docks/`：`SceneTreeDock`、`FileSystemDock`、`InspectorDock`、`ImportDock`、`GroupsDock`、`HistoryDock`、`SignalsDock`。`InspectorDock` 持有 `EditorInspector`（`editor/inspector/`），它根据 `Object::get_property_list()` 动态生成属性行，并按 `Variant::Type` 挑选对应的 `EditorProperty` 子类。

#### 3.6.2 插件系统：EditorPlugin / EditorInterface

- `EditorPlugin : Node`（`editor/plugins/editor_plugin.h`）是所有编辑器扩展的基类。关键虚函数（都有对应的 `GDVIRTUAL` 可被 GDScript/C# 覆盖）：`_handles(object)`/`_edit(object)`（选中对象时接管）、`_make_visible(bool)`/`_has_main_screen()`/`_get_plugin_name()`（主屏插件）、`_forward_canvas_gui_input()`/`_forward_3d_gui_input()`（视口输入）、`_save_external_data()`/`_apply_changes()`/`_get_state()`/`_set_state()`（保存与布局）、`_build()`（构建回调）、`_get_breakpoints()`。
- 注册扩展点：`add_inspector_plugin`、`add_import_plugin`、`add_export_plugin`、`add_export_platform`、`add_node_3d_gizmo_plugin`、`add_scene_format_importer_plugin`、`add_debugger_plugin`、`add_custom_type`、`add_tool_menu_item`、`add_control_to_container`、`add_dock` 等。
- **内置编辑器功能本身也是 `EditorPlugin`**：2D 编辑器 `CanvasItemEditorPlugin`（`editor/scene/canvas_item_editor_plugin.h`）、3D 编辑器 `Node3DEditorPlugin`（`editor/scene/node_3d_editor_plugin.h`）、脚本编辑器 `ScriptEditorPlugin`（`editor/script/script_editor_plugin.h`）、资源编辑器如 `SpriteFramesEditorPlugin`、`MaterialEditorPlugin`。
- `EditorInterface`（`editor/editor_interface.h`）是面向脚本的门面单例，把 `edit_node()`、`get_selection()`、`get_edited_scene_root()`、`save_scene()`、`play_main_scene()`、`get_resource_filesystem()` 等转发给 `EditorNode`。
- GDScript 插件通过项目设置 `editor_plugins/enabled` 启用 `res://addons/<name>/plugin.cfg`；`EditorNode::set_addon_plugin_enabled()` 实例化并调用插件的 `_enter_tree()`。

#### 3.6.3 运行与调试游戏

- `EditorRun::run()`（`editor/run/editor_run.cpp`）用 `OS::create_instance()` **启动一个独立子进程**（可执行文件就是编辑器自身），传入 `--path <项目>`、`--remote-debug <uri>`、`--editor-pid`、`--breakpoints`、`--debug-collisions` 等参数；`stop()` 用 `OS::kill()`。
- "嵌入运行"（Game 视图）由 `editor/run/embedded_process.*` 与 `game_view_plugin.*` 实现，本质仍是子进程，只是把游戏窗口画面回传到编辑器内的 `TextureRect`。
- 调试协议：运行端 `EngineDebugger`（`core/debugger/engine_debugger.h`）+ `RemoteDebugger`（`core/debugger/remote_debugger.h`）通过 TCP 连接编辑端 `EditorDebuggerServerTCP`；消息为"通道名 + `Array` 参数"（如 `stack_dump`、`breakpoint_set`、`profiler:*`），编辑端 `EditorDebuggerNode`（`editor/debugger/editor_debugger_node.h`）分发给 `ScriptEditorDebugger`（断点、栈、变量、性能分析、网络分析面板）。栈信息由各 `ScriptLanguage::debug_get_stack_level_*` 提供。

#### 3.6.4 导入系统

源文件（`png`、`obj`、`glb`、`wav`、`ttf`…）放入 `res://` 后的流程：

1. `EditorFileSystem`（`editor/file_system/editor_file_system.cpp`）扫描目录，构建 `EditorFileSystemDirectory` 树，并根据修改时间与 `.import` 文件中记录的 md5 判断是否需要（重）导入。
2. 对每个需要导入的文件读取旁边的 `<文件名>.import`（`ConfigFile` 格式），其 `[remap]` 节记录 `importer` 名、`type`、`uid`、`path`（产物路径）、`dest_files`、`valid`；`importer="keep"`/`"skip"` 表示跳过。
3. 通过 `ResourceFormatImporter::get_importer_by_name()` 找到导入器（基类 `ResourceImporter`，`core/io/resource_importer.h`；脚本侧为 `EditorImportPlugin`，`editor/import/editor_import_plugin.h`），调用 `import()` → `_import(source_file, save_path, options, …)`，产物写到 `res://.godot/imported/<文件名>-<md5>.<扩展名>`。
4. 写回 `.import` 并广播 `resources_reimported` / `filesystem_changed`。
5. 运行时 `ResourceLoader` 遇到 `xxx.png` 时，`ResourceFormatImporter` 根据 `.import` 把路径重定向到 `.godot/imported/` 下的产物，再由具体格式加载器读取。

内置导入器位于 `editor/import/`（`resource_importer_texture.h`、`resource_importer_scene.h` 等）；3D 场景导入支持 `EditorSceneFormatImporter`（glTF/FBX/OBJ 等格式）与 `EditorScenePostImport`（导入后处理）两级扩展。

#### 3.6.5 导出系统

- 预设存于项目根 `export_presets.cfg`，由 `EditorExport`（`editor/export/editor_export.h`）读取为 `EditorExportPreset` 列表（平台、`export_filter`、包含/排除过滤、脚本导出模式、加密过滤、平台 `options/…`）。
- `EditorExportPlatform`（`editor_export_platform.h`）是平台抽象，桌面平台继承 `EditorExportPlatformPC`，Android/Web/iOS 等在各自 `platform/<name>/export/` 下实现并通过 `register_exporters.h` 注册；GDExtension 可注册 `EditorExportPlatformExtension`。
- 导出时 `EditorExportPlatform::export_project_files()` 从 `EditorFileSystem` 收集文件（含依赖分析、`EditorExportPlugin::_export_file/_customize_resource/_customize_scene` 钩子），再由 `save_pack()` 写成 **PCK**（带目录与加密选项），最后与导出模板的可执行文件拼接或内嵌。
- **导出模板**（`editor/export/export_template_manager.h`）就是同一份源码用 `target=template_debug/template_release` 编译出的各平台可执行文件，存放在用户数据目录的 `export_templates/<版本>/` 下。

---

### 3.7 构建系统（SCons）

Godot 使用 SCons（根目录 `SConstruct` + 各子目录的 `SCsub`），辅助函数在 `methods.py`。

常用命令：

```bash
scons platform=windows target=editor                      # 编辑器（默认 target）
scons platform=linuxbsd target=template_release           # 导出模板（无编辑器）
scons platform=web target=template_debug                  # 调试模板
scons tests=yes                                           # 同时编译单元测试
scons module_gdscript_enabled=no module_mono_enabled=no   # 关闭模块
scons compiledb=yes                                      # 生成 compile_commands.json
```

关键选项与宏：

| 选项 | 效果 |
|---|---|
| `target=editor` | 定义 `TOOLS_ENABLED`、`DEBUG_ENABLED`，编译 `editor/` |
| `target=template_debug` | 定义 `DEBUG_ENABLED`，不含编辑器 |
| `target=template_release` | 不含编辑器与调试特性 |
| `dev_build=yes` | `DEV_ENABLED`：额外断言与开发者工具 |
| `rendering_driver=vulkan` / `opengl3` / `d3d12` / `metal` | `drivers/SCsub` 据此选择驱动目录 |
| `module_<name>_enabled=no` | 关闭单个模块 |
| `disable_3d=yes`、`disable_physics_2d=yes` 等 | 裁剪功能（对应 `*_DISABLED` 宏） |
| `tests=yes` | 编译 `tests/` 并生成强制链接头文件 |

构建期生成的文件：`core/version_generated.gen.h`（来自 `version.py`）、`modules/register_module_types.gen.cpp` 与 `modules_enabled.gen.h`、`platform/register_platform_apis.gen.cpp`、`editor/register_editor_types.gen.cpp`、着色器 C++ 源（`servers/rendering/renderer_rd/shaders/*.glsl` → `*_shader_rd.cpp`，`drivers/gles3/shaders/*.glsl` → `*_shader_gles3.cpp`）、启动图与图标头文件（`main/main_builders.py`）。

---

## 4. 四条端到端调用链

下面四条链把前面的分层串起来。建议对照 IDE 跟一遍，每条链花半小时，比泛读十几个文件更有收获。

### 4.1 链一：一帧的生命周期

`WinMain`（`platform/windows/godot_windows.cpp`）→ `OS_Windows::run()` → 每帧 `Main::iteration()`（`main/main.cpp`）：

1. `MainTimerSync::advance()` 算出本帧 `physics_steps` 与 `process_step`。
2. 对每个物理步：`SceneTree::iteration_prepare()` → `PhysicsServer3D::sync()`（物理线程把上一轮结果同步给主线程）→ `SceneTree::physics_process()`（依次执行节点的 `_physics_process`，节点通过 `PhysicsServer3DWrapMT` 的命令队列向物理线程投递 `body_apply_impulse` 等命令）→ `PhysicsServer3D::step()`（物理线程真正求解）。
3. `SceneTree::process()`：先 flush `MessageQueue`（执行 `call_deferred`），再执行 `_process`，处理 `Tween`、`Timer`、延迟场景切换，最后删除 `queue_free` 的节点。
4. `RenderingServer::sync()` + `draw()`：把本帧所有 `instance_set_transform`、`canvas_item_*` 累积的命令渲染到屏幕。
5. `AudioServer::update()`、调试器、`Performance` 统计、`OS::add_frame_delay()`。

### 4.2 链二：一个 `Sprite2D` 如何被画出来

1. `Sprite2D::set_texture()` → `queue_redraw()` → `RenderingServer::canvas_item_clear(rid)` 并登记重绘。
2. 下一帧渲染前 `CanvasItem::_notification(NOTIFICATION_DRAW)` → `Sprite2D::_draw()`（或脚本的 `_draw`）→ `CanvasItem::draw_texture_rect_region()`。
3. `RenderingServer::canvas_item_add_texture_rect_region(canvas_item, rect, texture_rid, …)`：若在主线程而渲染在独立线程，`RenderingServerDefault` 通过 `ASYNC_COND_PUSH` 把命令压入 `command_queue`，否则直接调用。
4. `RendererCanvasCull` 把命令存入该 canvas item 的绘制列表；`RenderingServer::draw()` → `RendererViewport::draw_viewports()` → `RendererCanvasRender::canvas_render_items()`。
5. 具体后端：`RasterizerCanvasGLES3`（OpenGL 3 直接绘制）或 `RendererCanvasRenderRD`（通过 `RenderingDevice` 提交到 Vulkan/D3D12/Metal）。
6. `DisplayServer::swap_buffers()` 呈现。

### 4.3 链三：一个 `RigidBody3D` 如何运动

1. 构造：`RigidBody3D` → `PhysicsBody3D(PhysicsServer3D::body_create(), …)`；子节点 `CollisionShape3D` 持有的 `Shape3D` 在构造时 `shape_create()`，挂载时 `body_add_shape()`。
2. 进入树：`CollisionObject3D` 调用 `body_set_space(rid, world->get_space())`，并通过 `body_set_state_sync_callback(rid, callable_mp(this, &RigidBody3D::_body_state_changed))` 登记回调。
3. 每个物理步：`_physics_process` 中脚本调用 `apply_central_impulse()` → `PhysicsServer3D::body_apply_central_impulse()` → 命令入队 → `PhysicsServer3D::step()` 时 `GodotPhysicsServer3D`（或 Jolt）求解。
4. 下一次 `PhysicsServer3D::sync()` 时服务器调用登记的回调 → `RigidBody3D::_body_state_changed()` → `Node3D::set_global_transform()`。
5. `Node3D` 把新变换经 `VisualInstance3D` 送到 `RenderingServer::instance_set_transform()`；若开启物理插值，`SceneTreeFTI` 会在渲染帧上进一步平滑。
6. `RenderingServer::draw()` 把更新后的实例矩阵用于本帧渲染。

### 4.4 链四：一次脚本调用如何执行

以 GDScript 中 `enemy.take_damage(10)` 为例：

1. GDScript 虚拟机（`modules/gdscript/gdscript_vm.cpp`）执行 `OPCODE_CALL` → `Object::callp(enemy, "take_damage", args)`。
2. `Object::callp()`（`core/object/object.cpp`）先查 `ClassDB` 中由 `_bind_methods` 绑定的 `MethodBind`；未找到则交给 `script_instance->callp()`。
3. `GDScriptInstance::callp()` 在 `GDScript::member_functions` 中找到 `GDScriptFunction`，分配栈并调用 `GDScriptFunction::call()` → 虚拟机解释执行字节码。
4. 脚本里的 `hp -= amount` → `OPCODE_SET_MEMBER` → `GDScriptInstance::set()` 直接写成员槽位；`queue_free()` → `Object::callp("queue_free")` 命中 `MethodBind` → `SceneTree::queue_delete()`。
5. `await get_tree().create_timer(1.0).timeout` → `OPCODE_AWAIT` → 创建 `GDScriptFunctionState` 保存栈与指令指针，连接 `timeout` 信号后返回；信号触发时 `resume()` 继续执行。

引擎回调脚本的路径则相反：`SceneTree` → `Node::_notification(NOTIFICATION_PROCESS)` → `GDVIRTUAL_CALL(_process, delta)` → `GDScriptInstance::notification()` → 虚拟机执行脚本的 `_process`。

---

## 5. 推荐阅读路线

按阶段推进，每个阶段给出阅读目标与文件顺序。所有路径相对仓库根目录。

### 阶段 1：core 基础（约 1 周）

目标：能解释 `memnew`、`GDCLASS`、`Variant`、`Callable`、`RID` 分别做了什么。

1. `core/typedefs.h`、`core/os/memory.h` — 基础类型与 `memnew/memdelete`、`_post_initialize`
2. `core/string/string_name.h`、`core/string/ustring.h` — 驻留字符串与 `String`
3. `core/templates/hash_map.h`、`a_hash_map.h`、`local_vector.h`、`rid.h` — 容器与句柄
4. `core/variant/variant.h` — 重点看 `enum Type` 与 `union _data`
5. `core/object/object_id.h`、`core/object/object.h` — `Object`、`GDCLASS`、`AncestralClass`、`ObjectDB`
6. `core/object/object.cpp` — 构造/析构、`_get/_set`、`callp`、`set_script`、信号实现
7. `core/object/method_bind.h`、`core/object/gdtype.h`、`core/object/class_db.h` — 反射核心
8. `core/object/ref_counted.h` — 引用计数与 `Ref<T>`
9. `core/variant/callable.h`、`core/object/callable_mp.h` — 可调用体
10. `core/object/message_queue.h` — 延迟调用
11. `core/templates/rid_owner.h` — Server 的内存模型
12. `core/os/main_loop.h`、`core/os/os.h` — 主循环与平台抽象
13. `core/object/script_language.h`、`core/object/script_instance.h` — 脚本接口
14. `core/register_core_types.cpp` — 浏览一遍 core 注册了哪些类与单例

### 阶段 2：scene 层（约 1~2 周）

目标：能画出 `add_child` 到 `_ready` 的时序图，说出 `SceneTree::process` 每一步做什么。

1. `scene/main/node.h`、`scene/main/node.cpp` — 重点 `_propagate_enter_tree`、`_propagate_ready`、`_set_tree`、`_can_process`、`_notification`
2. `scene/main/scene_tree.h`、`scene/main/scene_tree.cpp` — 重点 `physics_process`、`process`、`_process_group`、`flush_transform_notifications`、`set_pause`
3. `scene/main/scene_tree_fti.h` — 物理插值
4. `scene/main/canvas_item.h`、`scene/main/canvas_item.cpp` — 2D 绘制与 `RenderingServer` 的桥接
5. `scene/2d/node_2d.h`、`scene/3d/node_3d.h`、`scene/3d/node_3d.cpp` — 2D/3D 变换处理差异
6. `scene/3d/visual_instance_3d.cpp` — 3D 实例注册
7. `scene/3d/physics/collision_object_3d.cpp`、`scene/3d/physics/physics_body_3d.cpp`、`scene/3d/physics/rigid_body_3d.cpp` — 物理节点桥接
8. `core/io/resource.h`、`core/io/resource_loader.h`、`scene/resources/packed_scene.cpp` — 资源体系与场景实例化
9. `scene/main/viewport.h`、`scene/main/viewport.cpp` — 视口与 GUI 输入派发
10. `scene/gui/control.h`、`scene/gui/container.h` — UI 布局
11. `scene/animation/animation_mixer.h`、`scene/animation/tween.h` — 动画与补间
12. `scene/register_scene_types.cpp` — scene 层注册总览

### 阶段 3：servers 层（约 2 周）

目标：能画出渲染分层链，解释 `PhysicsServer3DManager` 如何选后端。

1. `servers/register_server_types.cpp` — 注册总览
2. `servers/rendering/rendering_server.h` — 浏览方法分组即可
3. `servers/rendering/rendering_server_default.h`、`.cpp` — 重点 `_init()`、`_draw()` 与命令队列
4. `servers/server_wrap_mt_common.h` — 理解 `FUNC*` 宏
5. `servers/rendering/renderer_compositor.h`、`renderer_scene_cull.h`、`rendering_method.h`
6. `drivers/gles3/rasterizer_gles3.cpp` — 看一个具体后端如何接入
7. `servers/rendering/renderer_rd/renderer_compositor_rd.h`、`servers/rendering/rendering_device.h`、`rendering_device_driver.h`、`rendering_context_driver.h`
8. `servers/physics_3d/physics_server_3d.h`、`physics_server_3d_manager.cpp`、`physics_server_3d_wrap_mt.h`
9. `modules/godot_physics_3d/register_types.cpp`、`godot_physics_server_3d.h` — 接口与实现的对应
10. `servers/audio/audio_server.h`、`servers/text/text_server.h`、`servers/display/display_server.h`

### 阶段 4：启动、平台与构建（约 3 天）

目标：能独立说出从 `WinMain` 到第一帧的顺序，并知道如何裁剪构建。

1. `main/main.h`、`main/main.cpp` — 按 `setup → setup2 → start → iteration → cleanup` 阅读
2. `main/main_timer_sync.cpp`
3. `platform/windows/godot_windows.cpp`、`platform/windows/os_windows.cpp`、`platform/windows/display_server_windows.cpp`（`WndProc`、`process_events`、`_create_rendering_context`）
4. `core/os/os.h`、`servers/display/display_server.h` — 对照平台实现看抽象面
5. `SConstruct`、`methods.py`、`modules/SCsub`、`modules/modules_builders.py`、`drivers/SCsub`
6. 任选模块的 `register_types.cpp` 与 `SCsub`（如 `modules/gdscript/`）

### 阶段 5：编辑器与 GDScript（按需，约 1~2 周）

目标：理解插件机制、导入导出流程，能读懂 GDScript 从源码到字节码的过程。

1. `modules/gdscript/gdscript.h`、`gdscript.cpp` — `GDScript`、`GDScriptInstance`、`GDScriptLanguage`
2. `modules/gdscript/gdscript_tokenizer.cpp` → `gdscript_parser.h` → `gdscript_analyzer.h` → `gdscript_compiler.cpp` → `gdscript_byte_codegen.cpp`
3. `modules/gdscript/gdscript_function.h`、`gdscript_vm.cpp` — 字节码与虚拟机
4. `modules/gdscript/gdscript_cache.h`、`register_types.cpp`
5. `editor/editor_node.h`、`editor/plugins/editor_plugin.h`、`editor/editor_interface.h`
6. `editor/run/editor_run.cpp`、`editor/debugger/editor_debugger_node.h`、`core/debugger/engine_debugger.h`、`remote_debugger.h`
7. `editor/file_system/editor_file_system.cpp`、`editor/import/editor_import_plugin.h`、`core/io/resource_importer.h`
8. `editor/export/editor_export.h`、`editor/export/editor_export_platform.h`、`editor/export/export_template_manager.h`
9. `core/extension/gdextension.h`、`core/extension/gdextension_interface.cpp` — 浏览即可，了解 C API 的形态

---

## 6. 动手实验建议

读源码最容易迷失在细节里，下面几个实验可以用最少的代码验证文中的结论：

1. **用调试版编辑器下断点跟踪一帧**：`scons platform=windows target=editor dev_build=yes` 编译后，在 `Main::iteration()`、`SceneTree::_process_group()`、`RenderingServer::draw()` 三处下断点，观察一次调用栈，文中 3.4.3 与 3.3.3 的顺序会一目了然。
2. **验证 `call_deferred` 的时机**：在脚本里 `print()` 前后各放一句，分别在 `_process` 中直接 `call` 与 `call_deferred` 同一方法，对照 `MessageQueue::flush()` 的断点位置。
3. **观察 Server 的薄包装**：在 `RenderingServer::instance_set_transform` 下断点，移动一个 `Node3D`，查看调用栈经过 `Node3D → VisualInstance3D → RenderingServerDefault`。
4. **切换物理后端**：在项目设置中把 `physics/3d/physics_engine` 改为 Jolt（需启用 `module_jolt_physics`），在 `PhysicsServer3DManager::initialize_server()` 下断点观察选择过程。
5. **写一个最小模块**：在 `modules/` 下新建一个只含 `SCsub` 与 `register_types.cpp` 的模块，注册一个 `GDREGISTER_CLASS` 的空类，用 `scons module_<name>_enabled=yes` 编译后在脚本里实例化，体会模块注册机制。
6. **查看生成的注册代码**：构建后打开 `modules/register_module_types.gen.cpp` 与 `modules_enabled.gen.h`，对照 `modules/SCsub` 理解自动生成逻辑。
7. **导出并拆开 PCK**：用编辑器导出一次 PCK，对照 `editor/export/editor_export_platform.cpp` 的 `save_pack()` 理解文件布局。

---

## 7. 术语表

| 术语 | 含义 |
|---|---|
| `Object` / `ObjectID` / `ObjectDB` | 引擎所有可反射对象的基类；`ObjectID` 是带校验器的 64 位句柄；`ObjectDB` 是全局对象注册表 |
| `GDCLASS` / `GDREGISTER_CLASS` | 声明类元数据的宏 / 把类注册进 `ClassDB` 的宏 |
| `GDType` / `ObjectGDType` | 4.9 引入的每类静态类型描述对象，`ClassDB` 的实际元数据载体 |
| `MethodBind` | 绑定 C++ 成员函数到反射系统的对象，提供 `call/validated_call/ptrcall` |
| `GDVIRTUAL_BIND / GDVIRTUAL_CALL` | 把虚函数暴露给脚本覆盖 / 调用可能被脚本覆盖的回调 |
| `Variant` | 脚本层统一动态类型 |
| `Callable` / `Signal` | 可调用体（方法、bind、lambda）/ 信号（对象 + 信号名） |
| `RID` / `RID_Owner<T>` | Server 层使用的轻量句柄 / 分配与管理 RID 对应对象的模板 |
| `MessageQueue` / `CallQueue` | 延迟调用队列（`call_deferred`）/ 其通用基类 |
| `MainLoop` / `SceneTree` | 主循环抽象 / 默认实现，驱动整棵节点树 |
| `NOTIFICATION_*` | 引擎向对象广播事件的统一方式 |
| `ProcessGroup` | `SceneTree` 中按线程组与优先级组织的节点处理单元 |
| `FTI`（Fixed Timestep Interpolation） | 物理步之间的变换插值 |
| `Server`（RenderingServer 等） | 引擎功能单例，只认 `RID` |
| `RSG` | `RenderingServerGlobals`，渲染默认实现持有的各子后端指针集合 |
| `RenderingDevice` / `RenderingDeviceDriver` / `RenderingContextDriver` | 现代 GPU 抽象 / 驱动接口 / 设备与表面管理 |
| `Forward+` / `Mobile` | 基于 `RenderingDevice` 的两种渲染方法（`renderer_rd/forward_clustered`、`forward_mobile`） |
| `Compatibility` | 基于 OpenGL 3 / GLES3 的渲染方法 |
| `PhysicsServer3DWrapMT` | 把物理命令转发到物理线程的包装类 |
| `GDExtension` | 运行期加载的 C ABI 扩展机制 |
| `Script` / `ScriptInstance` / `ScriptLanguage` | 脚本资源 / 脚本在某对象上的实例 / 语言级抽象 |
| `TOOLS_ENABLED` | 编辑器构建宏；关闭时整个 `editor/` 不参与编译 |
| 导出模板（export template） | `target=template_*` 编译出的各平台运行时可执行文件 |
| PCK | 导出时打包的游戏资源包 |
| `.import` / `.godot/imported/` | 源文件旁的导入配置 / 导入产物目录 |
| `SCsub` | SCons 子目录构建脚本 |
| `ModuleInitializationLevel` | 模块/GDExtension 的四级初始化：CORE、SERVERS、SCENE、EDITOR |

---

## 8. 关键文件速查表

| 想了解的内容 | 去哪里看 |
|---|---|
| 对象创建/销毁、属性读写、方法调用、信号 | `core/object/object.cpp` |
| 类注册、反射查询、虚方法绑定 | `core/object/class_db.h`、`class_db.cpp`、`gdtype.h` |
| 引用计数 | `core/object/ref_counted.h`、`ref_counted.cpp` |
| 延迟调用 | `core/object/message_queue.cpp` |
| 脚本如何接入对象 | `core/object/object.cpp`（`set_script`、`callp`、`notification`）、`core/object/script_instance.h` |
| 脚本语言如何注册 | `core/object/script_language.h`（`ScriptServer`） |
| Variant 类型与转换 | `core/variant/variant.h`、`variant.cpp`、`variant_internal.h` |
| 容器与内存池 | `core/templates/`（`a_hash_map.h`、`local_vector.h`、`paged_allocator.h`、`rid_owner.h`） |
| 资源加载/保存 | `core/io/resource_loader.cpp`、`resource_saver.cpp`、`resource.h` |
| 导入资源的运行时重定向 | `core/io/resource_importer.h` |
| 项目设置 | `core/config/project_settings.h`、`project_settings.cpp` |
| 引擎单例表 | `core/config/engine.h` |
| 节点生命周期 | `scene/main/node.cpp` |
| 每帧顺序、暂停、分组 | `scene/main/scene_tree.cpp` |
| 物理插值 | `scene/main/scene_tree_fti.cpp` |
| 2D 绘制到渲染服务器 | `scene/main/canvas_item.cpp` |
| 3D 变换与实例 | `scene/3d/node_3d.cpp`、`scene/3d/visual_instance_3d.cpp` |
| 物理节点到物理服务器 | `scene/3d/physics/collision_object_3d.cpp`、`rigid_body_3d.cpp` |
| 场景文件实例化 | `scene/resources/packed_scene.cpp` |
| 视口与输入派发 | `scene/main/viewport.cpp` |
| UI 布局 | `scene/gui/control.cpp`、`container.cpp` |
| 渲染公开接口 | `servers/rendering/rendering_server.h` |
| 渲染默认实现与每帧绘制 | `servers/rendering/rendering_server_default.cpp` |
| 渲染后端工厂 | `servers/rendering/renderer_compositor.h`、`drivers/gles3/rasterizer_gles3.cpp`、`servers/rendering/renderer_rd/renderer_compositor_rd.h` |
| GPU 抽象 | `servers/rendering/rendering_device.h`、`rendering_device_driver.h`、`rendering_context_driver.h` |
| 线程安全包装宏 | `servers/server_wrap_mt_common.h`、`servers/physics_3d/physics_server_3d_wrap_mt.h` |
| 物理后端选型 | `servers/physics_3d/physics_server_3d_manager.cpp` |
| 音频混音 | `servers/audio/audio_server.cpp` |
| 文本接口与实现选择 | `servers/text/text_server.h`、`modules/text_server_adv/` |
| 窗口与输入抽象 | `servers/display/display_server.h` |
| 启动与主循环 | `main/main.cpp` |
| 物理步数与帧时间 | `main/main_timer_sync.cpp` |
| 平台入口 | `platform/<name>/godot_*.cpp`（或 `.mm`）、`platform/android/java_godot_lib_jni.cpp`、`platform/web/web_main.cpp` |
| 平台窗口实现 | `platform/windows/display_server_windows.cpp`（其他平台同名模式） |
| 构建选项 | `SConstruct`、`methods.py` |
| 模块自动发现与注册 | `modules/SCsub`、`modules/modules_builders.py`、`modules/register_module_types.h` |
| 驱动选择 | `drivers/SCsub` |
| GDScript 编译管线 | `modules/gdscript/gdscript_tokenizer.cpp` → `gdscript_parser.cpp` → `gdscript_analyzer.cpp` → `gdscript_compiler.cpp` → `gdscript_byte_codegen.cpp` |
| GDScript 虚拟机 | `modules/gdscript/gdscript_function.cpp`、`gdscript_vm.cpp` |
| GDScript 语言与实例 | `modules/gdscript/gdscript.h`、`gdscript.cpp`、`gdscript_cache.cpp` |
| 编辑器主框架 | `editor/editor_node.h`、`editor_node.cpp` |
| 插件与脚本接口 | `editor/plugins/editor_plugin.h`、`editor/editor_interface.h` |
| 运行游戏与调试 | `editor/run/editor_run.cpp`、`editor/debugger/editor_debugger_node.cpp`、`core/debugger/engine_debugger.cpp` |
| 文件扫描与导入 | `editor/file_system/editor_file_system.cpp`、`editor/import/editor_import_plugin.h` |
| 导出 | `editor/export/editor_export.cpp`、`editor_export_platform.cpp` |
| GDExtension C API | `core/extension/gdextension_interface.cpp`、`gdextension_interface.gen.h` |
| 类参考文档源 | `doc/classes/<ClassName>.xml` |

