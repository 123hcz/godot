# Godot 渲染管线剥离设计：独立渲染库 + 最小宿主

| 项目 | 内容 |
|---|---|
| 基线源码 | Godot 4.9 dev（`master`，提交 `1d0a6fe`，2026-12-22） |
| 文档状态 | 草案 v0.2（2026-12-26，P0 方案 A 已完成 `RenderingDevice` 层验证，见 9.1） |
| 适用平台 | 首期 Windows，架构预留跨平台 |
| 渲染后端 | 仅 RenderingDevice 后端（Forward+ / Mobile），首期 Vulkan，后续 D3D12 |
| 用途 | 离线渲染 / 工具链（无窗口、批量渲染、截图、烘焙） |

## 0. 已确认的需求决策

| 编号 | 决策 | 选择 |
|---|---|---|
| R1 | 剥离后的形态 | **独立渲染库 + 最小宿主程序**：编译出可复用的渲染模块，附带一个不依赖 `SceneTree`/编辑器的最小宿主，验证 `RenderingServer::draw` 可独立运行 |
| R2 | 渲染后端 | **仅 RenderingDevice 后端**（`servers/rendering/renderer_rd` + `drivers/vulkan`/`d3d12`），不含 GLES3 |
| R3 | 依赖策略 | **第一阶段保留 `core/` 依赖**（`Object`/`RID`/`Variant`/`Thread`/`OS` 等基础设施），只剥离 `servers/rendering` 与 `drivers`；去除 `core` 依赖作为远期目标 |
| R4 | 主要用途 | **离线渲染 / 工具**：无窗口批量渲染、截图、烘焙等 |

---

## 1. 背景与目标

### 1.1 背景

Godot 的渲染栈本身已经是分层的（`RenderingServer → RenderingServerDefault → Renderer* 抽象 → RendererCompositorRD → RenderingDevice → RenderingDeviceDriver → RenderingContextDriver`，详见《GODOT_ARCHITECTURE_GUIDE.md》3.2.3），渲染代码在目录上也集中在 `servers/rendering/`、`drivers/` 与 `thirdparty/`。但它在**装配层面**仍然与整个引擎耦合：

- 渲染后端由 `Main::setup2()` 通过 `DisplayServer::create()` 间接创建（`RenderingContextDriver` 在平台 `DisplayServer` 内部构造），没有独立的"渲染初始化入口"。
- `RenderingServerDefault`、`RendererCompositorRD`、`RenderingDevice` 大量读取 `ProjectSettings`（`GLOBAL_GET`）、`Engine`、`OS` 单例。
- 构建系统把 `servers/`、`scene/`、`editor/` 作为整体编译，没有"只编译渲染"的目标。
- 平台 `OS_Windows::run()` 直接调用 `Main::iteration()`，复用平台 `OS` 类会把 `main.cpp` 乃至整个引擎拖进链接。

### 1.2 目标

| 编号 | 目标 | 可验证方式 |
|---|---|---|
| G1 | 产出一个独立的渲染库目标（`godot_render`），其链接闭包不包含 `scene/`、`editor/`、`main/`、物理/音频/导航/文本等 Server 与任何 `modules/`（glslang 除外） | 检查链接器输入与 `dumpbin /symbols`，不含 `SceneTree`、`EditorNode`、`PhysicsServer3D` 等符号 |
| G2 | 提供最小宿主 `render_host`，在**不创建窗口**的情况下完成"初始化 → 多次 `RenderingServer::draw` → 读回图像 → 保存 PNG" | 命令行运行 `render_host --output out.png`，生成正确尺寸与内容的 PNG |
| G3 | 渲染更新循环可脱离 `Main::iteration()` 与 `SceneTree` 独立驱动，帧步长、帧数由宿主控制 | 宿主以任意步长连续调用 N 帧并逐帧读回，无崩溃、无泄漏（`ObjectDB` 泄漏检查通过） |
| G4 | 复用 Godot 现有渲染能力：网格/材质/着色器/灯光/相机/环境/视口，首期不修改渲染核心代码（允许新增文件与对 `SCsub` 的非破坏性拆分） | 渲染核心目录 `git diff` 为空 |
| G5 | 初始化顺序、必需的引擎单例与设置项有明确文档，可作为后续去除 `core` 依赖的基线 | 本文第 4、5 节 |

### 1.3 非目标

- NG1：不实现实时窗口呈现、输入处理、多窗口管理（属 `DisplayServer` 职责）。
- NG2：不支持 GLES3（Compatibility）后端。
- NG3：第一阶段不追求去除对 `core/` 的依赖，不重写 `Object`/`Variant`/`ClassDB`。
- NG4：不替换 Godot 的着色器语言与着色器编译链（继续使用 `ShaderRD` + glslang）。
- NG5：不改动引擎默认行为——所有新增构建目标必须对现有 `target=editor/template_*` 构建零影响。

### 1.4 成功标准

1. `scons platform=windows target=render_host`（或独立 `SConstruct`）可在只启用必要模块的情况下构建成功，产物体积与链接符号满足 G1。
2. `render_host` 以 headless 方式渲染一个带灯光与材质的立方体，输出 PNG 与引擎内同场景截图像素级一致（或差异在可解释范围内，如时间相关的效果关闭后）。
3. 连续运行 1000 帧并逐帧读回，`ObjectDB` 与 `RenderingDevice` 资源计数回到初始状态（退出前 `RenderingServer::finish()` 后无泄漏报告）。
4. 现有编辑器与导出模板构建不受影响（CI 等价的 `scons platform=windows target=editor` 通过）。

---

## 2. 现状分析

### 2.1 渲染栈回顾

```
RenderingServer（公开接口，Object 单例，脚本可见）
  └ RenderingServerDefault（命令队列、RSG::* 装配、_draw 每帧驱动）
      ├ RendererSceneCull / RendererCanvasCull / RendererViewport（场景数据与剔除）
      └ RendererCompositor::create()
          └ RendererCompositorRD（Forward+ / Mobile）
              ├ RendererSceneRenderRD / RendererCanvasRenderRD / 各 *_storage_rd
              └ RenderingDevice（缓冲/纹理/管线/着色器/绘制列表）
                  └ RenderingDeviceDriver（Vulkan 语义接口）
                      └ RenderingContextDriver（设备、窗口表面、交换链）
```

### 2.2 现有耦合点

| 耦合类别 | 具体表现 | 影响 |
|---|---|---|
| 进程装配 | 渲染初始化分散在 `Main::setup2()` 与平台 `DisplayServer::_create_rendering_context()`；`OS_Windows::run()` 调用 `Main::iteration()` | 不能"只链接渲染" |
| 窗口系统 | `RenderingContextDriverVulkan/D3D12::surface_create()` 依赖 `DisplayServer` 提供的原生窗口句柄创建交换链 | 离线渲染需要无 surface 的设备路径或替代方案 |
| 全局单例与设置 | `GLOBAL_GET`/`GLOBAL_DEF` 读取 `rendering/*`、`display/*` 等数十项设置；`Engine`、`OS`、`WorkerThreadPool` 被直接访问 | 宿主必须先建立这些单例并提供默认值 |
| 构建系统 | 渲染源文件在 `servers/SCsub` 中与其他 Server 一起列出；`drivers/SCsub` 按 `rendering_driver` 选项选择；glslang/spirv-reflect 由多处 SCsub 引入 | 缺少"仅渲染"的构建目标 |
| 着色器 | RD 后端在运行时用 glslang 编译 GLSL → SPIR-V，首次启动耗时数秒；着色器缓存路径依赖 `ProjectSettings`/`OS` 用户目录 | 离线工具需可配置缓存与预热 |

### 2.3 可复用的现有先例

- `DisplayServerHeadless`（`servers/display/display_server_headless.h`）可以直接 `memnew` 作为无窗口的 `DisplayServer` 单例，但**不能**通过 `DisplayServer::create("headless")` 创建——其 `create_func` 会先调用 `RasterizerDummy::make_current()`，使后续 `RenderingServer` 装配哑渲染器而非 RD 后端。
- `tests/display_server_mock.h` 证明了"以 `DisplayServerHeadless` 为基类、不开窗口运行 Server 层"的可行性。
- `modules/betsy`、`modules/lightmapper_rd` 在没有主渲染设备时会自建 `RenderingContextDriverVulkan` + `RenderingDevice` 并以 `rd->initialize(rcd)`（无主窗口）初始化，证明无窗口设备创建路径可行。

---

## 3. 总体方案

### 3.1 产出物

| 产出 | 形态 | 说明 |
|---|---|---|
| `godot_render` | 静态库（首期），可按需改为动态库 | 链接闭包 = `core/` 子集 + `servers/rendering/`（含 `renderer_rd/`）+ `drivers/vulkan/`（后续 `drivers/d3d12/`）+ `servers/display/`（`DisplayServerHeadless`）+ `drivers/png/` + 必要的 `thirdparty/` |
| `render_host` | 可执行文件 | 最小宿主：解析命令行 → 初始化渲染库 → 创建视口与场景数据 → 循环 `draw` → 读回 → 保存 PNG → 关闭 |
| `render_host_api.h/.cpp` | 薄门面（随库发布） | `RenderHost::init(const RenderHostConfig&) / render_frame(float step) / readback() -> Ref<Image> / shutdown()`；封装引擎单例装配与销毁顺序，供其他工具直接复用，避免每个工具各自重写初始化 |

### 3.2 架构图

```
┌─────────────────────────────────────────────────────────────────────┐
│  工具层：render_host（CLI） / 其他离线工具（烘焙、截图、批量渲染）        │
├─────────────────────────────────────────────────────────────────────┤
│  render_host_api：RenderHost 门面                                     │
│    init() → 装配单例 → 创建上下文与设备 → 创建 RenderingServer         │
│    render_frame(step) → RenderingServer::sync() + draw(false, step)  │
│    readback() → viewport_get_texture → texture_2d_get → Image        │
│    shutdown() → 逆序销毁                                               │
├───────────────────────────────────────┬─────────────────────────────┤
│  godot_render（静态库）                 │  宿主提供的引擎侧前置条件      │
│                                        │  （由 api 内部装配）           │
│  servers/rendering/*                   │  OS（最小子类）               │
│  servers/rendering/renderer_rd/*       │  Engine                       │
│  drivers/vulkan, drivers/d3d12         │  ProjectSettings（默认值）     │
│  servers/display（DisplayServerHeadless）│  DisplayServerHeadless       │
│  drivers/png（PNG 读写）                │  WorkerThreadPool             │
│  core/*（Object/RID/Variant/IO/OS/…）   │  RenderingContextDriver       │
│  thirdparty: vulkan headers, volk,     │  RenderingDevice              │
│    glslang, spirv-reflect, directx-headers, d3d12ma, dxil_hash, zlib… │
└────────────────────────────────────────┴─────────────────────────────┘
```

### 3.3 关键设计决策

| 编号 | 决策 | 选择 | 理由 | 备选（未选原因） |
|---|---|---|---|---|
| D1 | 依赖策略 | 第一阶段整体链接 `core/`，不裁剪 | `core/` 内部相互依赖紧密（`Object`→`ClassDB`→`Variant`→`StringName`…），按符号裁剪收益低、风险高；先保证跑通，再依据链接映射裁剪 | 按文件挑选 `core/` 子集：容易遗漏导致链接错误，且上游改动频繁 |
| D2 | 渲染后端 | 仅 `RendererCompositorRD`，不编译 GLES3 | 用户需求；RD 后端结构最清晰，Forward+/Mobile 共用一套存储与着色器基础设施 | GLES3：需要 GL 上下文与另一套渲染器，维护两套无收益 |
| D3 | 图形上下文 | 优先"无 surface 设备"路径；不可行时退回"隐藏窗口"方案 | 离线工具不应依赖可见窗口；具体可行性由 4.3 的源码核查结论决定 | 隐藏窗口：最稳妥但依赖平台窗口系统；自写 headless 驱动：改动最大 |
| D4 | 线程模型 | `RenderingServerDefault(false)`：渲染在调用线程执行 | 宿主是离线串行工具，无需渲染线程；避免 `sync()`/`draw()` 的跨线程语义复杂性 | 渲染线程：需要 `WorkerThreadPool` 与帧同步，首期不必要 |
| D5 | 场景数据来源 | 首期直接用 `RenderingServer` API 构造网格/材质/相机/灯光；不引入 `ResourceLoader`/`PackedScene` | 避免把 `scene/` 与资源格式解析拖进链接闭包（与 G1 冲突） | 复用 `PackedScene`：需要链接 `scene/` 与 `ResourceFormatLoaderText`，第二阶段以后作为可选插件 |
| D6 | 构建方式 | 新增独立 `SConstruct` 入口（`render/SConstruct`），直接复用已有的 `servers/rendering/SCsub`、`renderer_rd/SCsub`、`drivers/SCsub`、`modules/glslang/SCsub` | `servers/SCsub` 本就通过 `rendering/SCsub` 引入渲染源文件，无需拆分；对现有构建零影响（NG5） | 在根 `SConstruct` 加 `target=render_host`：改动核心构建脚本，影响面大；拆分 SCsub：已存在，无必要 |
| D7 | `OS` 实现 | 宿主提供最小 `OS` 子类（实现 28 个纯虚方法 + 渲染需要的虚方法） | 复用 `OS_Windows` 会通过 `run() → Main::iteration()`（`os_windows.cpp` L2392）把整个引擎拖进链接 | 修改 `OS_Windows::run()` 为帧回调注入：需改动平台代码，可作为后续上游化改进 |
| D8 | `DisplayServer` | 单线程离屏路径**不创建** `DisplayServer`；保留 `memnew(DisplayServerHeadless)` 直接构造作为可选兼容模式（需先创建 `Input`） | 渲染代码对 `DisplayServer::get_singleton()` 的直接访问全部位于呈现路径或 `create_thread=true` 分支；**禁止** `DisplayServer::create("headless")`，其 `create_func` 会调用 `RasterizerDummy::make_current()` 使 RD 后端失效 | 自写 `DisplayServer` 子类：需实现大量纯虚方法，无额外收益 |
| D9 | 设置项 | 实例化 `ProjectSettings` 但不加载 `project.godot`，由 `GLOBAL_DEF` 默认值 + 宿主显式覆盖 | 渲染代码大量使用 `GLOBAL_GET`；需保证单例存在且键有默认值 | 加载真实项目文件：离线工具不应依赖项目目录 |

### 3.4 库的边界与约定

- `godot_render` 对外只暴露 `render_host_api.h` 与必要的 `RenderingServer` 公开头文件；引擎单例的装配/销毁顺序封装在 `RenderHost` 内部，调用方不得绕过门面直接 `memnew(RenderingServerDefault)`。
- 库不注册脚本语言、不初始化 `SceneTree`、不触碰 `editor/`；`ClassDB` 仅用于渲染类自身的元数据（C++ 调用不需要注册）。
- 所有新增文件放在新目录 `render/`（库源码、门面、宿主、构建脚本），不修改任何既有目录的源码与构建脚本；唯一可能的源码级处理是 `shader_types.cpp` 对 `scene/` 的单处引用（见 5.3）。

---

## 4. 详细设计

### 4.1 模块边界与目录布局

所有新增文件集中在仓库根目录下的新目录 `render/`，对既有目录零改动：

```
render/
├── SConstruct                      # 独立构建入口（见第 6 节）
├── SCsub                           # 库与宿主的源文件列表
├── render_host_api.h / .cpp        # RenderHost 门面：init / render_frame / readback / shutdown
├── os_render_host.h / .cpp         # 最小 OS 子类（实现 28 个纯虚方法 + 渲染需要的虚方法）
├── rendering_context_driver_headless.h / .cpp
│                                   # 继承 RenderingContextDriverVulkan，surface_create 永不被调用
└── host/
    └── main.cpp                    # render_host 命令行入口
```

`godot_render` 的链接闭包（第一阶段）：

| 组件 | 来源 | 说明 |
|---|---|---|
| 基础设施 | `core/**`（整体） | `Object`/`ClassDB`/`GDType`/`Variant`/`RID`/容器/线程/`OS`/`IO`/`ProjectSettings`/`Engine`/`WorkerThreadPool`/`GDExtension` |
| 渲染服务 | `servers/rendering/*.cpp`（22 个通用文件）+ `storage/` + `environment/` + `dummy/` | 由 `servers/rendering/SCsub` 已有列表给出 |
| RD 核心 | `servers/rendering/rendering_device*.cpp`、`rendering_device_driver.cpp`、`rendering_device_graph.cpp`、`rendering_shader_container.cpp`、`rendering_context_driver.cpp` | `env["rendering_device"]=True` 时由同一 SCsub 加入 |
| RD 渲染器 | `servers/rendering/renderer_rd/**`（含 `spirv-reflect`、`storage_rd`、`effects`、`environment`、`forward_clustered`/`forward_mobile`） | `renderer_rd/SCsub` 已存在，按 `env["forward_*_renderer"]` 选择子目录 |
| 图形驱动 | `drivers/vulkan/**`（P4 起加 `drivers/d3d12/**`） | `drivers/SCsub` 按 `env["vulkan"]`/`env["d3d12"]` 选择 |
| 显示枚举与兼容单例 | `servers/display/**` | 提供 `DisplayServerEnums`；`DisplayServerHeadless` 仅作可选兼容模式 |
| PNG 读写 | `drivers/png/**` + `drivers/register_driver_types.cpp` | `register_core_driver_types()` 注册 `ImageLoaderPNG`/`ResourceSaverPNG` 并设置 `Image::save_png_func` |
| 着色器编译 | `modules/glslang/**` | `rendering_device.cpp` 直接 `#include "modules/glslang/shader_compile.h"`，必须保留 |
| 第三方库 | `thirdparty/{vulkan, volk, re-spirv, spirv-headers, spirv-reflect, glslang}`；P4 起 `{directx_headers, d3d12ma}` + 外部 `godot-mesa`；`core/` 所需的 `zlib`、`pcre2`、`mbedtls` 等随 core 带入 | — |

**不进入链接闭包**：`servers/{audio,physics_2d,physics_3d,navigation_2d,navigation_3d,text,xr,camera,movie_writer,debugger}`、`scene/**`、`editor/**`、`main/**`、`platform/**`、`drivers/{gles3,gl_context,egl,metal}`、除 `glslang` 外的全部 `modules/`。

### 4.2 宿主初始化时序

```
 1. Thread::make_main_thread()
 2. memnew(OSRenderHost)                      # 构造函数设置 OS::singleton
 3. memnew(Engine)                            # 设置 shader cache 路径；editor hint 保持 false
 4. memnew(ProjectSettings)                   # 构造函数只注册默认键，不读取 project.godot
 5. register_core_types()                     # Object/ClassDB/ResourceLoader/WorkerThreadPool/ResourceUID 等单例
    register_core_driver_types()              # PNG 编解码，Image::save_png_func
 6. [可选兼容模式] memnew(Input); memnew(DisplayServerHeadless)   # 直接构造，禁止调用 DisplayServer::create()
 7. ctx = memnew(RenderingContextDriverHeadlessVulkan); ctx->initialize()
 8. rd = memnew(RenderingDevice); rd->initialize(ctx, INVALID_WINDOW_ID)
                                              # main_surface = 0, frame_count = 1, 无呈现队列断言
                                              # 构造函数已把 rd 设为 RenderingDevice::get_singleton()
 9. RendererCompositorRD::make_current()      # 平时由平台 DisplayServer 调用，这里必须显式调用
10. rs = memnew(RenderingServerDefault(false))
                                              # 构造函数第一步调用 RenderingServer::init() 注册约 80 个渲染默认值
11. rs->init()                                # 单线程：server_thread = MAIN_ID → _init() 创建 RendererCompositorRD 与各存储
12. 构建场景数据（视口/场景/相机/网格/材质）    # 见 4.4
```

要点：

- 第 4 步必须先于第 10 步：`GLOBAL_GET` 宏直接解引用 `ProjectSettings::get_singleton()`，没有判空。
- 第 8 步必须先于第 10 步：`RendererCompositorRD` 及各 `*_storage_rd` 通过 `RD::get_singleton()`（即 `RenderingDevice::get_singleton()`）访问设备。
- 第 9 步必须在第 11 步之前：`RendererCompositor::create()` 依赖 `_create_func`，否则会回退到哑渲染器。
- 第 11 步 `_init()` 中 `RendererCompositorRD` 构造会调用 `OS::get_singleton()->get_current_rendering_method()`，宿主 `OS` 必须返回 `"forward_plus"` 或 `"mobile"`，否则打印错误并回退 Forward+。
- 第 10 步构造函数中的 `RenderingServer::init()` 注册默认值，因此第 12 步之前无需手工 `set_setting`；仅在需要覆盖离线场景默认值时才设置（见 4.6）。

销毁顺序严格逆序：释放场景 RID → `rs->finish()`（内部 `canvas->finalize()`、`rasterizer->finalize()` 并删除组合器）→ `memdelete(rs)` → `rd->finalize()` + `memdelete(rd)` → `memdelete(ctx)` → `memdelete(ProjectSettings)` → `memdelete(Engine)` → `memdelete(OS)`。

### 4.3 图形上下文与离屏方案

| 候选 | 可行性 | 依赖与风险 | 结论 |
|---|---|---|---|
| A. 隐藏窗口 + `DisplayServerWindows` | 高：现有路径完整（`create_func` 内 `initialize → window_create → RenderingDevice::initialize(ctx, MAIN_WINDOW_ID)`） | 引入 `platform/windows` 与 `Input`，渲染路径会访问 `DisplayServer::get_singleton()`；平台耦合重 | 仅作兜底 |
| **B. 自写 headless 上下文驱动** | **高**：`RenderingContextDriverVulkan::initialize()` 只做 `volkInitialize`、实例/设备枚举，不触碰窗口与 `DisplayServer`；基类 `surface_create` 是 `DEV_ASSERT` 桩，子类覆盖为返回无效 `SurfaceID`；`RenderingDevice::initialize(ctx, INVALID_WINDOW_ID)` 是代码中明确支持的路径（`is_main_instance=false`、`main_surface=0`、`frame_count=1`、`present_supported=false`） | 需验证：无 surface 时 `VK_KHR_surface` 实例扩展请求（驱动将其标为必需，有 Vulkan 加载器即可满足）；`swap_buffers(false)` 只做帧推进不呈现 | **推荐** |
| C. `RenderingServer::create_local_rendering_device()` | 低：它复用已存在主设备的 `context`，前提是主 `RenderingDevice` 已由 `DisplayServer` 创建 | 不能独立存在 | 不采用 |
| D. `DisplayServer::create("headless")` | **不可用于 RD**：`DisplayServerHeadless::create_func` 会先调用 `RasterizerDummy::make_current()` | 会让 `RenderingServer` 装配哑渲染器 | 禁止 |
| E. 直接使用 `RenderingDeviceDriverVulkan` | 理论可行 | 需自行实现帧与资源管理，与 R2 冲突 | 不采用 |

现有先例：`modules/betsy/image_compress_betsy.cpp` 与 `modules/lightmapper_rd/lightmapper_rd.cpp` 都会在没有主设备时 `memnew(RenderingContextDriverVulkan)` + `memnew(RenderingDevice)` 并调用 `rcd->initialize()`、`rd->initialize(rcd)`（等价于 `INVALID_WINDOW_ID`），证明无窗口设备创建路径可行；但二者只自建 Vulkan/Metal 上下文，D3D12 的无窗口路径没有先例，放到 P4 验证。

实现要点（`rendering_context_driver_headless.cpp`）：

```cpp
class RenderingContextDriverHeadlessVulkan : public RenderingContextDriverVulkan {
    // 不请求平台 surface 扩展；surface_create 永不被调用，覆盖为返回 SurfaceID() 并 DEV_ASSERT
};
```

### 4.4 宿主主循环与离屏读回

```cpp
RS *rs = RS::get_singleton();
RID scenario = rs->scenario_create();
RID viewport = rs->viewport_create();
rs->viewport_set_size(viewport, W, H);                 // 创建 render_target 纹理
rs->viewport_set_active(viewport, true);
rs->viewport_set_update_mode(viewport, RS::VIEWPORT_UPDATE_ALWAYS);
rs->viewport_set_scenario(viewport, scenario);
RID camera = rs->camera_create();
rs->camera_set_perspective(camera, fov, near, far);
rs->camera_set_transform(camera, cam_xform);
rs->viewport_attach_camera(viewport, camera);
// 不调用 viewport_attach_to_screen：viewport_to_screen 保持 INVALID_WINDOW_ID，
// draw_viewports 不会 blit 到屏幕，也不会触碰 DisplayServer

RID shader = rs->shader_create();   rs->shader_set_code(shader, glsl_source);
RID material = rs->material_create(); rs->material_set_shader(material, shader);
RID mesh = rs->mesh_create();       rs->mesh_add_surface_from_arrays(mesh, RS::PRIMITIVE_TRIANGLES, arrays);
rs->mesh_surface_set_material(mesh, 0, material);
RID instance = rs->instance_create();
rs->instance_set_base(instance, mesh);
rs->instance_set_scenario(instance, scenario);
rs->instance_set_transform(instance, xform);

for (int frame = 0; frame < frames; ++frame) {
    // 按需更新变换、材质参数等
    rs->sync();                 // 单线程：command_queue.flush_all()
    rs->draw(false, step);      // p_present = false；_draw 立即在调用线程执行
    // P0 验证项：若 RendererCompositorRD::end_frame(false) 未推进设备帧，
    // 则显式调用 RenderingDevice::get_singleton()->swap_buffers(false)
}

RID tex = rs->viewport_get_texture(viewport);     // render_target_get_texture
Ref<Image> img = rs->texture_2d_get(tex);          // Ref<Image>
img->convert(Image::FORMAT_RGBA8);
img->save_png("out.png");                          # 依赖 register_core_driver_types()
```

说明：

- `draw_viewports()` 只在 `render_target` 有效、尺寸大于 1 且 `update_mode` 为 `ALWAYS/ONCE`（或 `WHEN_VISIBLE` 且纹理曾被使用）时渲染；`VIEWPORT_UPDATE_ALWAYS` 保证每帧离屏更新。
- `texture_2d_get()` 对 RD 渲染目标纹理的格式转换行为未逐行核实，P2 需验证；备选方案是 `RenderingDevice::texture_get_data(rd_texture, 0)` 取原始字节后按 `texture_get_format()` 自行解释。
- 渲染结果在线性空间，输出 PNG 前需按视口色彩配置转换为 sRGB，避免 K7 风险。

### 4.5 资源输入路径

| 阶段 | 方式 | 说明 |
|---|---|---|
| P1~P2 | 直接用 `RenderingServer` API 构造 | 网格：`mesh_add_surface_from_arrays`；纹理：`Image::load()`（PNG）→ `texture_2d_create(image)`；着色器：`shader_set_code()`（RD 后端仍走 `ShaderLanguage → ShaderCompiler → ShaderRD`，不存在绕过 GLSL 的 `shader_set_native_source`） |
| P3（可选） | 宿主内置轻量 OBJ/glTF 解析器 | `modules/gltf` 依赖 `scene/`，与 G1 冲突，因此不复用该模块 |

### 4.6 配置项与宿主默认值

| 设置 / 接口 | 宿主默认值 | 原因 |
|---|---|---|
| `OS::get_current_rendering_method()` | `"forward_plus"`（可切 `"mobile"`） | `RendererCompositorRD` 构造时读取，决定 Forward+/Mobile 管线 |
| `OS::get_current_rendering_driver_name()` | `"vulkan"` | 日志与诊断 |
| `rendering/shader_compiler/shader_cache/enabled` | `true` | 避免每次启动重编译着色器（非编辑器下不会被强制开启） |
| `rendering/rendering_device/pipeline_cache/enable` | `false`（或提供可写的 `user://` 目录） | 管线缓存写入 `user://vulkan/pipelines.*`，依赖 `OS::get_user_data_dir()` |
| `Engine::set_shader_cache_path()` | 宿主指定的缓存目录 | `RendererCompositorRD` 用它作为 `user://shader_cache`；`res://.godot/shader_cache` 需 `res://` 映射到可写目录，否则该目录缓存被跳过 |
| `rendering/anti_aliasing/*`、`rendering/environment/glow/*` 等时间相关效果 | 关闭 | 离线单帧输出可复现 |
| `debug/settings/profiler/max_timestamp_query_elements` | 引擎默认 | `RenderingDevice::initialize` 读取 |

### 4.7 线程模型

首期固定 `create_thread=false`：`sync()` 等价于 `command_queue.flush_all()`，`draw()` 在调用线程直接执行 `_draw()`，不涉及 `DisplayServer::release_rendering_thread()`（该方法无判空，是单线程模式回避 `DisplayServer` 依赖的关键）。后续若切换到渲染线程，需要先创建 `DisplayServer` 并补齐 `WorkerThreadPool` 的帧同步语义（K8）。

### 4.8 着色器编译与缓存

RD 后端在运行时用 glslang 把 GLSL 编译为 SPIR-V（`ShaderRD::_compile_variant`），首次启动可能耗时数秒到数十秒。缓解措施：启用着色器缓存；提供 `render_host --preheat` 命令预热缓存目录；缓存目录由宿主配置，不依赖项目目录。

### 4.9 错误处理与日志

`OSRenderHost` 实现 `print()`、`is_stdout_verbose()`、`alert()`（离线场景下 `alert` 只写日志，不弹窗）、`get_environment()`。GPU 错误遵循 `Engine::is_abort_on_gpu_errors_enabled()`，宿主默认关闭中止并记录日志，便于批量任务继续执行。

---

## 5. 依赖清单

### 5.1 必须包含的源码与第三方库

见 4.1 表格。补充说明：

- `servers/rendering/SCsub` 与 `servers/rendering/renderer_rd/SCsub` 已存在，`servers/SCsub` 本身就是通过前者引入渲染源文件，因此**无需拆分既有 SCsub**。
- 着色器生成由 `servers/rendering/renderer_rd/shaders/SCsub` 调用 `glsl_builders.py` 的 `RD_GLSL`/`GLSL_HEADER` builder，为每个 `*.glsl` 生成 `X.gen.h`（`class XShaderRD : public ShaderRD`）；复用该 SCsub 即自动获得生成逻辑。

### 5.2 引擎侧前置条件

| 前置项 | 具体需求 | 证据 |
|---|---|---|
| `ProjectSettings` 单例 | 必须先于 `RenderingServerDefault` 构造存在；`GLOBAL_GET` 宏无判空 | `core/config/project_settings.h`；`rendering_server_default.cpp:496` 构造函数首行调用 `RenderingServer::init()` 注册默认值 |
| `OS` 单例 | `get_current_rendering_method`（20 处）、`get_ticks_usec`（12 处）、`get_current_rendering_driver_name`、`get_processor_count`、`get_environment`、`is_stdout_verbose`、`print`、`alert`、`is_layered_allowed`、`get_user_prefers_integrated_gpu`、`get_ticks_msec` | `servers/rendering/**` 统计 |
| `Engine` 单例 | `is_editor_hint`（10 处）、`get_physics_interpolation_fraction`（9 处）、`is_extra_gpu_memory_tracking_enabled`（8 处）、`get_gpu_index`、`get_shader_cache_path`、`get_architecture_name`、`is_validation_layers_enabled`、`is_generate_spirv_debug_info_enabled`、`is_abort_on_gpu_errors_enabled`、`get_frames_drawn`、`get_process_frames`、`is_in_physics_frame` | 同上 |
| `DisplayServer` | 单线程离屏路径**不需要**；仅 `create_thread=true` 时的 `release_rendering_thread()` 与呈现路径（`gl_window_make_current`、`window_set_vsync_mode`、`blit_render_targets_to_screen`）访问 | `rendering_server_default.cpp:280`、`renderer_viewport.cpp:348/1755`、`renderer_compositor_rd.cpp:250` |
| `WorkerThreadPool` / `Thread` / `Mutex` / `Semaphore` | `register_core_types()` 创建 `WorkerThreadPool`；剔除与管线缓存保存使用任务 | `renderer_scene_cull.cpp`、`rendering_device.cpp` |
| `FileAccess` / `DirAccess` 与 `user://`、`res://` 映射 | 管线缓存（`user://vulkan/pipelines.*`）与着色器缓存（`user://shader_cache`、`res://.godot/shader_cache`） | `rendering_device.cpp:8861`、`renderer_compositor_rd.cpp:336/355` |
| `ClassDB` | `rendering_device.cpp` 等大量 `ClassDB::bind_method`（741 处），属 `core/`，随 core 带入 | 统计 |
| `ResourceLoader` / `Ref<Resource>` | `shader_preprocessor.cpp`、`material_storage.cpp` 少量使用，属 `core/` | 统计 |
| `modules/glslang` | `rendering_device.cpp`、`rendering_device_binds.cpp` 直接包含其头文件 | `rendering_device.cpp:47/50` |
| PNG 编解码 | `register_core_driver_types()` 必须显式调用，否则 `Image::save_png()` 报错返回 | `drivers/register_driver_types.cpp:44-53`、`core/io/image.cpp:2910` |

### 5.3 必须切断或裁剪的引用

| 引用 | 位置 | 处理 |
|---|---|---|
| `#include "scene/resources/shader.h"` | `servers/rendering/shader_types.cpp:34`，仅使用 `Shader::MODE_MAX` 做一处 `DEV_ASSERT` | 第一阶段通过编译定义跳过该断言或改用本地常量；这是 `servers/rendering` 对 `scene/` 的唯一引用 |
| 对未链接 Server 的引用（`XRServer`、导航、物理） | `rendering_server_default.cpp`、`renderer_viewport.cpp` 等 | 以 `XR_DISABLED`、`NAVIGATION_2D_DISABLED`、`NAVIGATION_3D_DISABLED`、`PHYSICS_2D_DISABLED`、`PHYSICS_3D_DISABLED` 编译；P1 以链接错误清单确认完整宏集合 |
| `drivers/gles3`、`gl_context`、`egl` | `drivers/SCsub` | `env["opengl3"] = False` 即可排除 |

---

## 6. 构建方案

### 6.1 独立构建入口 `render/SConstruct`

```
scons -C render platform=windows rendering_driver=vulkan rendering_method=forward_plus
```

| 项目 | 取值 | 说明 |
|---|---|---|
| 复用的环境搭建 | 导入根目录 `methods.py`，调用 `platform/windows/detect.py` | 与引擎一致的编译器与平台宏；P1 任务是抽出最小必要的环境搭建逻辑，避免复制整个根 `SConstruct` |
| `env["rendering_device"]` | `True` | 启用 `rendering_device*.cpp` 与 `renderer_rd/SCsub` |
| `env["opengl3"]` | `False` | 排除 GLES3 |
| `env["vulkan"]` / `env["d3d12"]` | 按 `rendering_driver` 二选一 | `drivers/SCsub` 据此选择驱动目录 |
| `env["forward_plus_renderer"]` / `env["forward_mobile_renderer"]` | 按 `rendering_method` | `renderer_rd/SCsub` 据此选择管线子目录 |
| `env["builtin_glslang"]` | `True` | 编译 `thirdparty/glslang` 并加入 include 路径 |
| 预处理宏 | `RD_ENABLED`、`FORWARD_RD_ENABLED` 或 `MOBILE_RD_ENABLED`、`XR_DISABLED`、`NAVIGATION_2D_DISABLED`、`NAVIGATION_3D_DISABLED`、`PHYSICS_2D_DISABLED`、`PHYSICS_3D_DISABLED`、`TOOLS_ENABLED` 不定义 | 与根 `SConstruct` L714-728 的定义保持一致 |
| SConscript 列表 | `core/SCsub`、`modules/glslang/SCsub`、`servers/rendering/SCsub`（内部引入 `renderer_rd/SCsub`）、`drivers/SCsub`、`servers/display/SCsub`、`render/SCsub` | — |
| 产物 | `libgodot_render.a`（静态库）、`render_host.exe` | — |

### 6.2 对现有构建零影响

- 不修改根 `SConstruct`、`methods.py` 或任何既有 `SCsub`。
- 新增文件全部位于 `render/`；`shader_types.cpp` 的断言处理优先用编译定义而非改源码，若必须改源码则保持对编辑器构建无语义变化。

---

## 7. 分阶段实施计划

| 阶段 | 目标 | 主要工作 | 产出 / 验收 | 预估 |
|---|---|---|---|---|
| P0 可行性验证 | 在**不改构建**的前提下验证运行时序列 | 采用方案 A：新增单元测试 `tests/servers/rendering/test_rendering_device_headless.cpp`，以 `target=template_debug tests=yes` 构建，在无 `DisplayServer` 的测试环境中验证无窗口创建上下文与设备、无呈现推进帧、GPU 清屏后读回 | **已完成（2026-12-26）**：1 用例 14 断言全部通过，结果见 9.1；`RenderingServer` 层的 V3/V5/V6/V8 留到 P1 首个里程碑 | 已完成 |
| P1 构建拆分 | 得到只含渲染的库与宿主 | 新增 `render/SConstruct`、`render/SCsub`（复用已有 `servers/rendering/SCsub`、`renderer_rd/SCsub`、`drivers/SCsub`、`modules/glslang/SCsub`，无需拆分）；实现最小 `OS` 子类与 `RenderHost::init/shutdown`；单线程模式不创建 `DisplayServer` | `render_host` 输出清屏色 PNG；链接符号满足 G1；补齐 V3/V5/V6/V8 | 约 1 周 |
| P2 完整离屏渲染 | 验证真实渲染路径 | 网格/材质/着色器/灯光/相机/环境；视口 `VIEWPORT_UPDATE_ALWAYS`；读回与颜色空间处理；着色器缓存预热 | 带灯光与材质的立方体 PNG；1000 帧无泄漏 | 1~2 周 |
| P3 资源输入（可选） | 支持外部模型 | 方案 A：引入 `modules/gltf` 的 `EditorSceneFormatImporter` 离线转换；方案 B：宿主自定义轻量 OBJ/glTF 解析直接喂 `RenderingServer` | `render_host --scene model.glb` | 1~2 周 |
| P4 D3D12 后端 | 覆盖第二套驱动 | `drivers/d3d12` 加入库；`rendering_driver=d3d12` 选项；对比 Vulkan 输出 | 两后端输出一致 | 约 1 周 |
| P5 减依赖（远期） | 缩小 `core/` 依赖 | 根据链接映射识别未使用符号；用适配层替换 `ClassDB`/`Variant` 绑定等 | 链接闭包报告 | 持续 |

每个阶段结束需更新本文档第 5 节依赖清单与第 9 节验证结果，并按 `AIDOC/README.md` 规则归档阶段记录。

---

## 8. 风险与对策

| 编号 | 风险 | 影响 | 对策 |
|---|---|---|---|
| K1 | `RenderingContextDriverVulkan/D3D12` 的 `initialize()` 或 `RenderingDevice::initialize()` 强依赖窗口 surface | 无窗口方案不可行 | 以 4.3 核查结论为准：优先无 surface 路径；否则使用隐藏窗口（`DisplayServerWindows` 创建不可见窗口）或自写最小 context driver |
| K2 | 渲染代码读取的 `ProjectSettings` 键缺少默认值或 `ProjectSettings` 单例为空 | 崩溃或渲染结果异常 | 5.2 列出必需键；`init()` 中显式 `set_setting` 覆盖离线场景默认值（关闭 TAA、运动模糊等时间相关效果） |
| K3 | 运行时 GLSL→SPIR-V 编译导致首次启动耗时数秒到数十秒 | 工具体验差 | 启用 `RenderingDevice` 着色器缓存并提供预热命令；缓存目录由宿主配置而非 `res://.godot` |
| K4 | 复用平台 `OS` 类拖入 `Main::iteration` 及整个引擎 | 违反 G1 | D7：最小 `OS` 子类；或在 P0 用桩函数 `Main::iteration` 临时验证 |
| K5 | `core/` 整体链接导致库体积偏大 | 体积与编译时间 | 第一阶段接受；P5 依据链接映射裁剪 |
| K6 | 与上游同步时 `SCsub` 拆分产生冲突 | 维护成本 | 拆分保持"纯移动"；新文件集中在 `render/` 目录 |
| K7 | 读回纹理的颜色空间/格式与预期不符 | 输出偏亮或偏暗 | 统一在线性空间渲染、读回后显式转换到 sRGB；P2 用已知颜色立方体验证 |
| K8 | 渲染线程与单线程语义差异 | 若后续切换 `create_thread=true` 行为变化 | 首期固定单线程；文档记录切换前提 |
| K9 | `DisplayServerHeadless` 对某些渲染路径（如 `screen_get_refresh_rate`、HDR）返回默认值导致断言 | 运行时错误 | 单线程离屏路径不创建 `DisplayServer`；若启用兼容模式，逐项核对 5.2 中 `DisplayServer` 能力清单，必要时在宿主内派生 `DisplayServerMock` 风格的子类补齐 |

---

## 9. 验证与测试

### 9.1 P0 可行性验证清单

**2026-12-26 结果（方案 A，`RenderingDevice` 层）**：新增 `tests/servers/rendering/test_rendering_device_headless.cpp`，构建命令 `scons platform=windows target=template_debug tests=yes accesskit=no d3d12=no -j16`（`accesskit`、`d3d12` 需额外下载依赖，与 P0 无关），运行 `godot.windows.template_debug.x86_64.console.exe --test --test-case="[RenderingDevice]*"`：**1 个用例、14 个断言全部通过，0 失败，引擎无错误输出**。该用例名称不含 `[SceneTree]`/`[Editor]`，因此测试框架不会为其创建 `DisplayServer`，是在无 `DisplayServer` 环境下运行的。

| 编号 | 验证项 | 通过标准 | 结果 |
|---|---|---|---|
| V1 | `RenderingContextDriverVulkan::initialize()` 在无窗口下成功 | 返回 `OK`，能枚举到设备 | ✅ 通过：直接实例化基类 `RenderingContextDriverVulkan`，`initialize()` 返回 `OK` |
| V2 | `RenderingDevice::initialize(ctx, INVALID_WINDOW_ID)` 成功 | 返回 `OK`，`get_singleton()` 非空，`get_frame_delay()==1` | ✅ 通过：三项均满足 |
| V3 | 显式 `RendererCompositorRD::make_current()` 后 `RenderingServerDefault(false)` 装配 RD 组合器 | `RSG::rasterizer` 为 `RendererCompositorRD`，日志无 "dummy" 回退 | ⏳ 待 P1：测试框架已用哑渲染器初始化 `RenderingServer`，无法在本用例中验证 |
| V4 | `draw(false, step)` 后 `RendererCompositorRD::end_frame(false)` 是否推进设备帧 | 若不推进，确认 `RenderingDevice::swap_buffers(false)` 可替代 | ✅ `RenderingDevice` 层通过：连续 3 次 `swap_buffers(false)` 无崩溃，之后设备仍可创建纹理、清屏并读回；`end_frame(false)` 是否内部推进帧待 P1 |
| V5 | `viewport_get_texture → texture_2d_get` 对 RD 渲染目标可读回 | 得到与视口同尺寸的 `Image`，颜色与清屏色一致 | ✅ `RenderingDevice` 层通过：`texture_clear` → `texture_get_data` 读回 64×64 RGBA8，红/绿清屏色与预期一致；`texture_2d_get` 对渲染目标的路径待 P1 |
| V6 | 着色器缓存目录可写、第二次启动命中缓存 | 第二次启动不再出现编译日志 | ⏳ 待 P1（P0 不涉及着色器编译） |
| V7 | 不创建 `DisplayServer` 时全流程无空指针崩溃 | 无 `DisplayServer::get_singleton()` 解引用 | ✅ `RenderingDevice` 层通过：用例起始断言 `DisplayServer::get_singleton() == nullptr`，全流程无崩溃；完整 `RenderingServer` 路径待 P1 |
| V8 | `OSRenderHost` 覆盖的方法集合完整 | 链接与运行均无未实现虚函数错误 | ⏳ 待 P1（P0 复用测试框架的 `OS`） |

**结论**：设计的核心假设——无窗口、无 `DisplayServer` 即可创建 `RenderingDevice` 并完成 GPU 写入与读回——已被实际运行证实；剩余风险集中在 `RenderingServer`/组合器装配层（V3~V8），可在 P1 的第一个里程碑中集中验证。

### 9.2 冒烟测试（P1~P2，`render/tests/`）

- `init_shutdown_no_leak`：`RenderHost::init → shutdown` 后 `ObjectDB` 实例数回到初始值。
- `clear_color_readback`：设置视口清屏色为已知 RGB，读回像素误差 ≤ 1/255。
- `lit_cube_readback`：带方向光与材质的立方体，输出 PNG 与基准图逐像素比对（容差见 1.4）。
- `thousand_frames`：连续 1000 帧 `render_frame` 并逐帧读回，无崩溃、内存增长在阈值内。

### 9.3 回归

- `scons platform=windows target=editor` 与 `target=template_release` 构建通过，产物与改动前一致（本设计不改既有文件，预期无差异）。

---

## 10. 附录

### 10.1 关键 API 速查（`servers/rendering/rendering_server.h`）

| 用途 | 方法 |
|---|---|
| 视口 | `viewport_create()`、`viewport_set_size(RID, w, h, view_count=1)`、`viewport_set_active`、`viewport_set_update_mode(RID, ViewportUpdateMode)`、`viewport_set_scenario`、`viewport_attach_camera`、`viewport_get_texture(RID) const`、`viewport_set_clear_mode`、`viewport_set_use_hdr_2d`（不要调用 `viewport_attach_to_screen`） |
| 场景 | `scenario_create()`、`scenario_set_environment(RID, RID)` |
| 实例 | `instance_create()`、`instance_set_base`、`instance_set_scenario`、`instance_set_transform` |
| 相机 | `camera_create()`、`camera_set_perspective(fovy, near, far)`、`camera_set_transform`、`camera_set_cull_mask` |
| 网格/材质/着色器 | `mesh_create()`、`mesh_add_surface_from_arrays(RID, PrimitiveType, Array, …)`、`mesh_surface_set_material`、`material_create()`、`material_set_shader`、`material_set_param`、`shader_create()`、`shader_set_code` |
| 纹理 | `texture_2d_create(Ref<Image>)`、`texture_2d_get(RID) const → Ref<Image>`、`texture_get_format(RID)` |
| 帧驱动 | `sync()`、`draw(bool p_swap_buffers = true, double p_frame_step = 0.0)`、`get_rendering_device()` |
| 设备 | `RenderingDevice::initialize(RenderingContextDriver *, WindowID = INVALID_WINDOW_ID)`、`swap_buffers(bool p_present)`、`texture_get_data(RID, uint32_t layer)`、`texture_get_format(RID)` |
| 图像 | `Image::convert(Format)`、`Image::save_png(path)`、`Image::save_png_to_buffer()` |
| 后端选择 | `RendererCompositorRD::make_current()` |

### 10.2 待核实事项（P0 处理）

1. `RendererCompositorRD::end_frame(false)` 是否内部调用 `RenderingDevice::swap_buffers(false)`；若否，宿主需显式推进设备帧（V4）。
2. `RenderingServer::texture_2d_get()` 对 RD 渲染目标纹理的格式支持与颜色空间处理（V5）。
3. `RenderingContextDriverVulkanWindows` 请求的平台 surface 扩展是否影响直接使用基类 `RenderingContextDriverVulkan`（预期不影响，基类 `initialize()` 不请求平台扩展）。
4. D3D12 无窗口路径：`RenderingContextDriverD3D12::initialize()` 结构上不依赖窗口，但无现成先例，P4 验证。
5. `OSRenderHost` 必需覆盖的虚方法完整集合：以 P1 链接错误与运行日志为准补充 5.2 的清单。
6. 未链接 Server 的引用所需的 `*_DISABLED` 宏集合：以 P1 链接错误为准。

### 10.3 参考资料

- 《GODOT_ARCHITECTURE_GUIDE.md》3.2 节：渲染分层链与 Server 线程模型。
- `servers/rendering/rendering_server_default.cpp`：构造函数（L495）、`init()`（L277）、`_init()`、`finish()`、`draw()`（L454）、`_draw()`（L77）。
- `servers/rendering/rendering_device.cpp`：`initialize()`（L8585 起）、`create_local_device()`（L9298）、`swap_buffers()`（L8131）。
- `drivers/vulkan/rendering_context_driver_vulkan.cpp`：`initialize()`（L905 起）、`surface_create()` 桩（L961）。
- `servers/rendering/renderer_rd/renderer_compositor_rd.cpp`：构造函数（L316 起）、`make_current()`。
- `servers/rendering/renderer_viewport.cpp`：`draw_viewports()`（L795 起）、`_draw_viewport()`（L341）。
- `platform/windows/display_server_windows.cpp`：`_create_rendering_context_window()`（L7788）、`create_func` 内的设备创建顺序（L8374-8412）。
- `modules/betsy/image_compress_betsy.cpp`、`modules/lightmapper_rd/lightmapper_rd.cpp`：无主设备时自建上下文与设备的先例。
- `core/config/project_settings.h`：`GLOBAL_GET`/`GLOBAL_DEF` 宏定义。
- `drivers/register_driver_types.cpp`：PNG 编解码注册。
