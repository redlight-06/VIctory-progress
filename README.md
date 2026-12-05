# VIctory 进度跟踪：GTA6（Xbox Series X 版）在 Windows 上跑到哪了

这份笔记跟着 [Belobug/VIctory-Belobug-AMD](https://github.com/Belobug/VIctory-Belobug-AMD) 走。上游不是我的项目，我只是提 PR、在自己的笔记本上跑。内容分两种：从上游 README 和 docs 里读到的，和我自己跑出来的。前者会写明是读来的，没写的就是我这边实测。

最后更新：2026-11-27 晚上。

## 现在的状态

上游现在最新的公开线是 `a-publier`（`4eb6cfd`，11-27 06:27 +08），比之前的 `cd8dfc0` 多 49 个提交；`main` 是另一条更旧的线。仓库 HEAD 也指向它，直接按它拉。

我把 fork 的 6 个提交 rebase 到 `4eb6cfd` 上，`system` 现在到 `12fc45e`，旧 tip 留在 `backup-before-rebase2`（`bb666a6`）。只有 `gameinput.rs` 一处冲突：上游把单 pad 的兜底从 `stand_in` 改成了 `fallback(&keys)`，我保留上游语义，在上面叠加 `VICTORY_PAD_LOG` 的诊断输出。

真正的变化是改用优化构建跑。之前所有 run 都是 `cargo build -p victory` 的 debug 构建，工作区代码 opt-level 0；换成 `--profile diag --features diagnostics`（optimized + debuginfo）后，同样的世界场景帧时间大约减半，list call 记录从 40,344 次 9.3 秒降到 42,286 次 2.1 秒，等管线创建的 1,154 ms 也归零。最近三组实测（都是 diag 构建）：

| 构建 | 世界帧时间中位数 | 稳态标题栏 |
|---|---|---|
| fork（旧基线 `cd8dfc0`） | 515 ms | 1.9 fps / 514 ms |
| 纯 a-publier | 485.6 ms | 2 fps / 470 ms |
| fork rebase 到 a-publier | 503.1 ms | 2 fps / 474.6 ms |

三组差异都在场景波动范围内，说明 rebase 没带来性能回退。画面是真出图的：天空、楼房、成排电线杆、亮着的窗、路灯、树，HUD 也在。现在这台机器上更早撞到的是内存和显存，不是 wave64。

## 上游是什么

`Belobug/VIctory-Belobug-AMD` 是 VIctory 的一个分支。VIctory 本身是 Xbox 兼容层，目标是把 Xbox Series X 版的 GTA6 跑在 Windows 上。这个分支主要在 RX 9070 XT 上调，作者说他是从 `avatarmanz/VIctory-7900XTX` clone 下来的，我看到的 star 是 1,744。

作者自己机器（i9-12900K / 64G / 7900 XTX / 1440p / Series X 档位）的成绩：

| 场景 | 每帧 |
|---|---|
| 序章室内 | 50–75 ms |
| 首个开船任务 | 46–53 ms |
| 街头追车 | 100–165 ms |
| 营地步行 | 60–90 ms |
| 飞行 | 42–57 ms |

菜单是 30 fps，最长一次 41 分钟没崩，私有内存 40–46 GiB，所以建议 64G 内存。作者说他这套场景两天前还是 280 ms 一帧，现在是 63 ms 左右，过程记在 `docs/findings.md`：280 → 124 → 103 → 75 → 68 → ~63 ms。

已知毛病也是他写的：户外树和远处建筑会闪；不加 `-RayTracing` 时暗房间太黑；流式纹理来得晚；第一次跑驱动建管线会卡，`victory warm` 可以预热；在世界里录帧会触发 title 自己的 watchdog 退出。

光追方面，`VICTORY_BVH_BUILDER=1` 才有间接光，但每帧多 40 ms 左右，所以默认关，`VICTORY_AMBIENT=1` 是便宜的替代。有个没解决的问题：动态 BVH 结构会互相覆盖，light-10 里 65 个结构只有 8 个是好的，light-15 里 275 个只有 48 个。原因是 title 先问压缩后的大小、隔一两帧才来读，而我们的 submission 最多落后两帧，读到的就是旧 slot。

另有一批补丁以 issue 形式排着队，都是 11-26 12:40–14:09 UTC 提的，好几条注明 Codex 帮忙实现：#250 帧节奏、#251、#253、#255–#258、#260、#261、#263、#264。

## 我提的东西

比较完整的一件是上游 issue #104 的实现：`victory system`。它不加载 title、也不需要游戏文件，直接把本机能不能跑、会撞到什么打出来，这样测试报告能和具体的 build 对上。PR 在 [#268](https://github.com/Belobug/VIctory-Belobug-AMD/pull/268)。

主要动了这几处：`crates/victory-gpu/src/system.rs`（`Facts` / `Cpu` / `Memory` / `Gpu` 和阻塞项规则，9 个单测，用合成数据，不需要 GPU）、`system/gather.rs`（DXGI 枚举、每块卡建 `D3D12CreateDevice(FL_12_0)` 再 `CheckFeatureSupport` 问 waves / SM / mesh tier / binding tier / upload heap，按三档尺寸试 descriptor heap，加注册表里的 `CurrentBuild`+`UBR`、`ProcessorNameString`、`ntdll` 的 `wine_get_version`）、`apps/victory/src/main.rs`（子命令和带 commit 的 `--version`）、`apps/victory/build.rs`（从 `git rev-parse --short=7 HEAD` 生成版本号）。

跑过的：`cargo test -p victory-gpu --lib system::` 9 个通过，`cargo test -p victory` 2 个通过。clippy 1.98 下新增代码没告警，仓库里原有的 25 条 `manual_is_multiple_of` 跟这次无关。

之后跑真机又补了三次修改：

- `--version` 里的 commit 一直是旧的。`build.rs` 只盯 `.git/HEAD`，可提交之后那个文件内容不变，变的是 `.git/refs/heads/system`。现在也看分支文件和 `packed-refs`。
- 内存那条原来写成了判决，说低于 43 GiB 就会 1455。但我在 40.5 GiB 空闲时照样跑到了世界，说明这个门槛我测不出来。现在改成「标题工作集据称 40–46 GiB，长会话可能撞 1455」，数字保留。
- 加了 `VICTORY_PAD_LOG=1`，标题来要输入时把 pad 读数打出来，好区分「前端不反应」和「前端根本没来问」。本机没有 D3D12 调试层（`0x887A002D`），驱动消息拿不到。

fork 上现在比上游多 6 个提交：`12fc45e` `8d79a5d` `1bdbd8f` `033d902` `5d419fd` `579d17a`。rebase 前的旧哈希 `bb666a6` 那一串保存在 `backup-before-rebase2` 分支里。

## 这台机器

```
VIctory 0.1.0 (12fc45e), diag build（optimized + debuginfo）
Windows 11, build 26100.3624
CPU: AMD Ryzen 9 8945HX with Radeon Graphics, 32 threads, AVX2 yes
Memory: 31.8 GiB RAM (18.1 GiB free), commit 42.5 GiB free of 75.7 GiB
GPU (used): NVIDIA GeForce RTX 5060 Laptop GPU [10de:2d59], driver 32.0.15.9621, 7899 MiB dedicated, 16280 MiB shared
    shader model 6.7, mesh shaders yes, waves of 32 to 32 lanes, resource binding tier 3, view heap of 1000000 views, enough for the title's, GPU upload heap yes
Known blockers:
- Waves of 32 to 32 lanes: console wave64 compute programs are dropped where their cross-lane code cannot be split (#9)
- 42.5 GiB of commit free: the title's own working set is said to run 40-46 GiB, so a long session may meet 1455 (#15)
```

内存空闲量两次运行之间会差一两个 GiB，别当固定值看。

关于这台机器有四点值得说。32 lane 是 NVIDIA 的常态，能不能跑 compute 全看上游 #9 的 wave64 模拟。着色器模型这里踩过一个坑：`D3D_SHADER_MODEL_6_0` 是 `0x60` 不是 100，所以设备回的 `0x67` 就是 6.7；早先版本把本机报成 6.3，还顺手写了「标题的 shader 要 6.6」这条假阻塞，改完以后输出 6.7，运行时 mesh pipeline 也确实建得起来，两边对上了。commit 数字那条见上面。最后是 view heap：`victory system` 说 100 万个 `enough for the title's`，但真跑时标题要 124.5 万个，这句判断是错的，后面按实测改。

## 真机跑到哪

游戏文件在 `E:\GTA6.Xbox.v1.0.2.1-CYBERLEEK`，208.6 GB、110 个文件（`levels.rpf` 70.92 GB、`audio.rpf` 26.58 GB、`movies.rpf` 8.23 GB）。

三个环境变量必须设，因为 `C:\Users\Y\AppData\Local` 在本机不可写，默认缓存目录会直接失败：

```powershell
$env:VICTORY_CACHE_DIR='E:\Deep\victory-data\cache'
$env:VICTORY_DATA_DIR='E:\Deep\victory-data\data'
$env:VICTORY_GAME_DIR='E:\GTA6.Xbox.v1.0.2.1-CYBERLEEK'
```

标题画面是 Xbox 账号选择（`ACCOUNT PICKER (Y) / SCREEN NARRATION (OFF) (X) / PLAYER (A)`），30 fps、13 draws/frame。键盘能用，但窗口必须在最前：`SetForegroundWindow` 单独调会被拒，先敲一下 Alt 再调就成。按键映射在 `crates/victory-hle/src/modules/gameinput.rs`，Enter=A、Backspace=B、Esc=Menu、Tab=View、方向键=DPad。首次启动的语言、导航体验、法律声明、隐私政策和服务条款两个勾选、Confirm，这一串都能过去。

然后是世界流式加载，日志开始打开 `core_restofworld.rpf`、`story000_restofworld.rpf`。用 diag 构建最近一次的稳态：2 fps，470–515 ms 一帧，4,775–4,886 draws/frame；加载初期会到 1.5–1.9 秒一帧、5,000–10,796 draws/frame。掉帧 172–220/frame 来自 ray-tracing structure builder，另有 7 个 wave64 compute。私有内存 21.6–22.5 GB，系统只剩 0.9–1.5 GB 空闲；显存 in use 7,414 MB，预算 6,582 MB（8G 卡）。画面是完整的世界，不是黑屏，截图 `run8_b.png`。

## 现在卡在哪

**wave64。** 之前那条 `host pipeline refused error=E_INVALIDARG shaders=[compute 02384a60fda6f2d0]` 我一开始当成驱动或 PSO 故障，其实是 #9 在 PSO 创建这一步露头。查法是这样的：清空缓存用 `victory translate --warm` 重翻那个 shader，缓存里是 `VSH2` 包装（magic + 源长度 + source + stage + DXIL 长度 + DXIL），解出来的 DXIL 用 `dxv.exe` 校验是 `Validation succeeded`，说明字节码合法；再用 `dxc.exe -dumpbin` 看，`NumThreads=(128,1,1)`、`WaveSize=64`。本机 wave 只有 32 宽，`emit/lower.rs:1841-1852` 只在能被 32 半波切开时才降到 32，切不开就留着 64，`CreateComputePipelineState` 只能报参数错误。

我在 `pipeline/host.rs` 加了个判断：`victory_shader::dxbc::wave_size` 从 `PSV0` 读容器声明的宽度（`min == max` 才算硬声明），跟 `host_settings()[0]` 比，超过就直接 `return None`，打一行

```
no host pipeline: the compute program asks for wider waves than the host runs
    shaders=[compute 02384a60fda6f2d0] wave=64 host_wave=32
```

改完再跑，`host pipeline refused` 不再出现，改成 7 个不同的 compute 程序各打一行 `wider waves`（run13：`02384a60`、`369cbe90`、`2da4beb3`、`6f225b64`、`5dc3b259`、`926c46ba`、`6b82bc7d`），世界照常推进到 10,796 draws/frame。这个改动在 `12fc45e`，PR #268 下面补了复现步骤。

**ray-tracing stage 没翻。** 最近几次的日志是 `a stage of the ray-tracing structure builder, which is off`（`VICTORY_BVH_BUILDER=1` 才开），run11 是 220 drops/frame、run12 是 172；run8 早期一次量到 677.6 draws/frame（更早 1,548）。仍是世界内最大的单项掉帧。

**view heap 上限。** 启动时 `host view heap capped at 1000000; views past it read a null slot count=1245184`：标题要 124.5 万个 view，NVIDIA 的 1,000,000 上限差约 24.5 万个，读到的就是 null。`no free dynamic descriptor slots` 在大场景超 2^18 张表时也会出现，`VICTORY_DYNAMIC_SLOTS` 能调，但余量同样被这 100 万压死。

**内存和显存。** run13 私有内存 21.6 GB、系统剩 877 MB 空闲（run11 是 22.5 GB）；`host copies` 4.5–4.7 GB、`host textures` 4.4 GB、`shared buffers` 274,376 个共 7.5 GB。显存这边 a-publier 新加的统计会直接说超预算：`the card's own: budget 6582 MB, in use 7414 MB`。在这台 31.8 GiB / 8G 显存的机器上，这条比 RT 更早成为限制：run11 最后系统只剩 1.5 GB 空闲，进程随后消失，日志里没留下明确的原因行；run13 是我在只剩 877 MB 空闲时手动停掉的。

另外几个小的：`placed unordered texture view not mirrored`（run13 里 11 次）、按索引取的纹理在上传后变了（38 次）、`constant buffer not 256-byte aligned`（1 次）、`buffer view not on an element of its host copy`（1 次）、`a texture copied back could not be tiled`（1 次），还有 `CreatePipelineState` 被调 29 次全部返回 E_NOTIMPL。另有一次 `method not implemented object="command queue" slot=0xb8`，对应注释里的 Suspend。

还有 5 个 shadow-mask trace 程序翻不过：要从堆里按计算索引取 descriptor 再读结构地址，需要 host 按 slot 提供地址表。目前 title 没创建这些程序，收益是 0，属于先修好等着的类型。

到现在为止只是能渲染、能看到画面和 HUD，还没真正玩。

## 本机环境与跑法

没有 MSVC、不是管理员，用的是 mingw + rustup 的自包含工具链：

```powershell
# 1) Rust（gnu 目标，绕开 rust-toolchain.toml 里的 msvc）
$env:CARGO_HOME='E:\Deep\_toolchain\cargo'; $env:RUSTUP_HOME='E:\Deep\_toolchain\rustup'
$env:RUSTUP_DIST_SERVER='https://rsproxy.cn'
E:\Deep\_toolchain\rustup-init.exe -y --default-host x86_64-pc-windows-gnu --default-toolchain 1.98.1 --profile minimal --no-modify-path

# 2) mingw-w64（tuna msys2 ucrt64 包解到 E:\Deep\_toolchain\msys）
#    gcc 16.2.0 + binutils + gmp/isl/mpc/mpfr + zlib + zstd + gettext + winpthreads
$env:PATH='E:\Deep\_toolchain\cargo\bin;E:\Deep\_toolchain\msys\ucrt64\bin;' + $env:PATH
$env:RUSTUP_TOOLCHAIN='1.98.1-x86_64-pc-windows-gnu'
$env:CARGO_TARGET_X86_64_PC_WINDOWS_GNU_LINKER='E:\Deep\_toolchain\msys\ucrt64\bin\x86_64-w64-mingw32-gcc.exe'
$env:TMP='E:\Deep\_toolchain\tmp'; $env:TEMP=$env:TMP   # 系统 TEMP 不可写

# 3) 构建与运行
cd E:\Deep\VIctory-Belobug-AMD
cargo build -p victory                                   # 日常开发用，跑起来慢但编译快
cargo build --profile diag -p victory --features diagnostics   # 测性能/看掉帧原因用这个
.\target\debug\victory.exe system
.\target\diag\victory.exe system
```

测帧时间一定用 `diag`，`debug` 下工作区代码是 opt-level 0，同样的场景会慢一倍以上。`diag` 保留 diagnostics 和 debuginfo，掉帧原因、每帧统计都还在。

测试这边，`cargo test --workspace` 只有 `victory-loader --test load_probe` 会挂，原因是 GNU ld 不认 MSVC 的 `/DELAYLOAD:`，属于环境限制不是仓库 bug。其余全过，`victory-gpu` 411 个测试里有 278 个真跑在 D3D12 上，大约 6.5 分钟。

## 时间线

- 11-26 晚：实现 #104，开 PR #268。
- 11-27 凌晨：跑通首次启动流程到世界加载，修掉 shader model 解码、`--version` 的 commit、加 pad 日志。
- 11-27 上午：上游 force-push 到 `cd8dfc0`，rebase 跟上，世界画面出来；定位 wave64，`bb666a6` 让它报得清楚。
- 11-27 晚上：拉最新的 `a-publier`（`4eb6cfd`，比基线多 49 个提交），rebase `system` 到 `12fc45e`；改用 `diag` 优化构建，帧时间约减半；确认这台机器当前最早的墙是内存和显存。

## 12-02：换成 foxhound 分支，5 分钟一轮的稳定性实验

上游这两天换了主线：Belobug 的 `VIctory-Belobug-AMD` 现在 API 返回 404，实际在推进的是
`readmet3xt-lab/foxhound`（默认分支 `main`，3,049 星，最近一次推送 12-02 10:25 UTC）。本机现在跑的就是它。

### 修掉的一个真 bug：Series S 被当成 Series X

`apps/victory/src/run.rs` 里 `victory_hle::console::set()` 调得太晚——GPU 层取显存预算、Streamline 判断
能不能开 FSR 帧生成，都在它之前发生。于是 `--console series-s` 的跑法实际按 Series X 规划：给渲染目标留
3,072 MB 而不是 1,536 MB。8 GB 卡上这等于白扔 1.5 GB，五分钟里纹理队列问了 406 次「卡上没地方了」。

把 `console::set` 提到 `streamline::init` 之前，日志和 `victory system` 终于和命令行一致。提交
`e1da0b2`（只改这一个文件，9 行）。

修复后同一场景：targets 预留 1,200 MB，内部 1280x720 输出到 1920x1080，帧时间从 70 ms 中位降到 55-65 ms。

### FSR 帧生成：DLL 能加载，swap chain 建不起来

从本机 War Thunder 的 `win64` 里取到 AMD 签名的 `amd_fidelityfx_{loader,framegeneration,upscaler}_dx12.dll`
（版本 2.1.0 / 4.0.0 / 4.0.3），放进 `E:\Deep\_toolchain\fidelityfx`。日志确认签名校验通过、DLL 被加载，
但 `ffxCreateContextDescSwapchainDx12` 返回 `code=6`（参数错误），两个版本号都试过。结论：这组 DLL 的
`ffx_api` 版本和代码里用的结构对不上，帧生成本机暂时用不了，不是配置问题。

### 5 分钟一轮的对照实验（同一段开场过场，Series S，release）

每轮都是启动 → 过前端 → 进世界 → 采样 5 分钟，读窗口标题里的帧率和 draws，同时用日志里的每帧统计算 p90。

| 轮次 | 开关 | 中位 fps | 均值 | <15fps 占比 | 帧时间 p90 | >200ms 帧 |
|---|---|---|---|---|---|---|
| 基线 | 无 | 14 | 12.2 | 52% | 336 ms | 15/56 |
| placed | `PLACED_READS=1` | **18** | **15.5** | **28%** | **278 ms** | 9/62 |
| placed 复测 | `PLACED_READS=1` | 15 | 12.9 | 38% | 296 ms | 10/61 |
| 不等常驻 | `WAIT_RESIDENT=0` | 15 | 12.5 | 41% | 354 ms | 14/61 |
| 小显存预算 | `VRAM_BUDGET_MB=5200` | 14 | 12.0 | 62% | 331 ms | 11/60 |
| 限制纹理分期 | `TEXTURE_STAGE_MS=4 TEXSPK_PASS_MS=4` | 12 | 10.7 | 88% | — | — |

结论：

- `VICTORY_PLACED_READS=1`（把「读同一次提交里拷贝写过的常量」放到卡上做，不等约 30 ms）是目前唯一稳定
  有收益的开关：中位帧 70 → 55-65 ms，长帧明显变少。仓库 README 自己标了「实验性，4 次里 2 次会有人物皮肤
  噪点」，本机 6 次截图没看到，所以桌面快捷方式默认开着，出问题删那一行即可。
- 不等常驻、压显存、限制纹理分期都更差：卡上空间紧的时候让纹理等一等，比让帧等一等划算。
- 长帧的根因在标题自己：日志里 500 ms 那一帧的成分是「准备 75 ms（拷 142 MB）、纹理 202 MB、GPU 10 ms」，
  也就是一次场景切换把两百多兆纹理灌进来。这不是层能消掉的，只能摊薄。

### 桌面快捷方式

- `GTA VI (VIctory).lnk` → `E:\Deep\_toolchain\play-gta6.cmd`（Series S + `PLACED_READS=1`，窗口最小化启动）
- `Stop GTA VI.lnk` → 结束 `victory.exe` 和 `game_scarlett_master.exe`

### 还没解决

- 帧生成不可用（见上）；DLSS 需要 Streamline SDK，本机没装，也没从 GitHub 下下来（release 只有 samples，
  121 MB，两次断在 13 MB）。
- 32 宽 wave 下三个 compute（`02384a60fda6f2d0` 等）被按名字拒绝，属于 #9 的硬限制；日志现在会直说，
  不再假装是驱动报 `E_INVALIDARG`。
- 每帧仍有 240-270 个 draw 因为「没有 host pipeline」被丢，画面上对应的是缺失的小物件/特效。
---

## 七、12-05：DLSS 装上了、LOD 覆盖自己写了一份（本机实测）

这一天的两条线：一条是把**画面放大**接上（DLSS），一条是把**画多少**降下来（LOD 覆盖）。

### 1. DLSS 终于能用了

以前失败是因为 Streamline 只有 samples、没有 SDK。这次按 `Piggywu981/leowenya` 的
`get-nvidia-sdks.ps1` 直接去 NVIDIA 自己的 GitHub release 取：

```
https://github.com/NVIDIA-RTX/Streamline/releases/download/v2.14.16/streamline-sdk-v2.14.16.zip
```

解开后 `bin\x64` 里有 `sl.interposer.dll`、`sl.common.dll`、`sl.dlss.dll`、`sl.dlss_g.dll`、
`sl.reflex.dll`、`sl.pcl.dll`、`nvngx_dlss.dll`、`nvngx_dlssg.dll`（约 70 MB，**签名全部有效，
NVIDIA**），放到 `E:\Deep\_toolchain\nvidia-sdk\Streamline\bin\x64`，用
`VICTORY_STREAMLINE_DIR` 指过去即可。

启动日志确认两层都通了：

```
INFO victory_gpu::streamline: Streamline: DLSS Super Resolution is supported on this GPU ...
INFO victory_gpu::streamline: Streamline loaded (manual hooking, no downloads) library=...\bin
upscaling      DLSS on, frame generation off, scene at the performance scale (0.5)
display        the title's output, scene at 0.5 of it through its FidelityFX path (performance)
```

也就是 **540p 渲染 → 1080p 输出**，走的是标题自己的 FidelityFX 派发点，不需要改游戏。

同一天同一段过场的对照（每轮 5 分钟，中位帧率 / p10 / 小于 15 fps 的比例）：

| 配置 | 中位 fps | 均值 | <15fps | 备注 |
|---|---|---|---|---|
| 基线（无 DLSS、无 LOD） | 19 | 16.1 | 29/147 | 720p 内部分辨率 |
| LOD 0.35/2.5/0.5 | 19 | 15.3 | 36/147 | draws 4,3xx → 2,532（−41%） |
| **DLSS performance + LOD** | **21** | **17.5** | 31/147 | 540p 渲染，最高 23 |
| DLSS performance + LOD + 帧生成 | 见下 | | | |
| THIN=0 / JOIN_PARTS=0 / ASYNC_SUBMIT=1 / LATE_WAIT=3 | 18 | 14.5 | 35/147 | 无收益 |

**结论**：这一段牢房过场是 CPU 侧限制（每帧 15-33 ms 花在准备提交：拷贝 74-96 MB 上卡、
把 21.7 MB 拷回来），GPU 只占 2-22 ms，所以把内部渲染降到 540p（DLSS）只换来 +1~2 fps，
把 draw 数砍掉 41%（LOD）则一分不涨。要在这台 8 GB 笔记本上真正提速，得让 CPU 侧的拷贝少下来，
而不是让画面更小。

### 2. LOD 覆盖：自己写了一份（`VICTORY_LOD_SCALE` 等）

`Piggywu981/leowenya` 的 `crates/victory-loader/src/detail.rs` 是 Hydra 的 "Stage 14"：
标题在 `CSettingsManager::ApplySettings`（+0x22434a0）里把 `lodScale` / `smallCullThreshold` /
`vehicleLodBias` 从设置拷进三个全局，于是把**那三处拷贝指令就地改掉**，让它直接写我们要的值。

本机这份构建的地址与哈希（都验过，三处全部 `Done`）：

| 站点 | 偏移 | 长度 | BLAKE3 | 写入的全局 |
|---|---|---|---|---|
| world LOD scale | `0x224360a` | 16 | `c2ece5fd…38acbb` | `0xa15e200` |
| small-object cull | `0x2243651` | 16 | `55595c42…b05871` | `0x684984c` |
| vehicle LOD bias | `0x2243720` | 13 | `1e2d98e1…996a8c` | `0x8fe0850` |

启动日志（真机）：

```
INFO victory_loader::detail: detail: patched site=0x224360a what="world LOD scale" value="0.35 (382 m)"
INFO victory_loader::detail: detail: patched site=0x2243651 what="small-object cull threshold" value="2.5"
INFO victory_loader::detail: detail: patched site=0x2243720 what="vehicle LOD bias" value="0.5"
INFO victory_loader::detail: detail: put back to what was asked global=0xa15e200 was=1.0 now=0.3499999940395355
```

最后那行是重点：标题自己在启动约 40 秒后把 `lodScale` 写回 1.0，所以需要一条线程每秒回写两次，
否则只有开场几十秒是低 LOD。

**settings.xml 这条零代码路线在本 layer 上无效**：把 `lodScale` 改成 0.35 后跑 5 分钟，
draws 还是 4,3xx（标题的 console profile 会把它盖回 1.0），所以只能从代码里改。

### 3. 代码在哪

- `crates/victory-loader/src/detail.rs`（新，406 行）：三处指令 + 常量 + 回写线程 + 4 个单测
- `crates/victory-loader/src/frame_rate.rs`：新增 `change(base, size, at, len, hash, code)`，
  先 BLAKE3 比对再 `VirtualProtect` 写，供上面的模块复用
- `apps/victory/src/run.rs`：加载后、跑起来前调用 `detail::apply_asked`
- 已推到自己 fork 的 `foxhound-main`（提交 `cf83604*`，因为直连 GitHub 被断，是用 API 推的，
  内容树哈希与本地一致 `b7a161ad`）

### 4. 还没解决

- 帧生成（FrameGen）要看下一轮日志；`FSR` 那条路仍是 swap chain `code=6`。
- 上游已经重构成 title profile / patch group，我这份 `detail.rs` 是旧式的硬编码偏移；
  要提交上游得改写成 profile 条目。
- 每帧 240-270 个 draw 仍被丢（没有 host pipeline），画面上是缺的小物件。
- 32 宽 wave 的三个 compute 仍然被按名字拒绝（#9）。
## 八、附：同一结论的第二轮复测（数字表，结论见七节）

> 这一节是七节的复测记录：做法已在七节讲完，这里只留原始数字，不重复结论。

同一台机（RTX 5060 Laptop 8 GB / Ryzen 9 8945HX / 31.8 GB），Series S，1440p 窗口，同一段开场牢房过场，每轮 5 分钟，release 构建。

| 配置 | 中位 fps | 均值 | <15 fps 占比 | 备注 |
|---|---|---|---|---|
| 无 DLSS、无 LOD（基线） | 19 | 16.1 | 29/147 | 会掉到 3 fps |
| LOD 覆盖 0.35 / 2.5 / 0.5 | 19 | 15.3 | 36/147 | draws 4,3xx → 2,532（−41%），但这段过场不同步变快 |
| **DLSS Performance + LOD** | **21** | 17.5 | 31/147 | 目前最好 |
| 再加 `VICTORY_FRAMEGEN=1` | 14 | 11.8 | 147/147 | 帧生成在这台机上反而更差，别开 |
| 再加 `CARD_ROOM_FOR_TARGETS_MB=768` | 21 | 17.2 | 35/147 | 没区别 |
| 快捷方式实测（DLSS Perf + LOD + PLACED_READS） | 21 | 18.4 | 25/119 | 4 分钟采样 |

两件事值得写下来：

1. **DLSS 能在这台机上跑**。用 `Piggywu981/leowenya` 的 `get-nvidia-sdks.ps1` 从 `NVIDIA-RTX/Streamline` 的 v2.14.16 release 取 8 个 DLL（签名都有效），`VICTORY_STREAMLINE_DIR` 指向 `Streamline\bin\x64` 即可，日志会打印 `DLSS on ... scene at the performance scale (0.5)`。
2. **LOD 覆盖自己写了一份**。本 fork 的 `crates/victory-loader/src/detail.rs` 直接改写标题 `CSettingsManager::ApplySettings`(+0x22434a0) 里三处写全局的指令（+0x224360a / +0x2243651 / +0x2243720 → 全局 0xa15e200 / 0x684984c / 0x8fe0850），loader 线程每 500 ms 把被标题写回 1.0 的值压回去；`VICTORY_LOD_SCALE` / `VICTORY_SMALL_CULL` / `VICTORY_VEHICLE_LOD_BIAS`，实测 draws 从 4,3xx 降到 2,532。`settings.xml` 里改同名字段**无效**（这条路径不会被 console profile 读取）。

启动器上的一个坑：`play-foxhound.ps1` 用 `2>&1 | ForEach-Object` 接标题输出，如果调用方把 `$ErrorActionPreference` 设成 `Stop`，标题在 stderr 打第一条 WARN（加载 FidelityFX DLL 时那句 `a host DLL outside the host policy`）就会变成终止性错误，`finally` 里把游戏结束掉——表现是「刚启动就退出」。把调用方的 EAP 设回 `Continue` 即可。

桌面快捷方式（`C:\Users\Y\OneDrive\Desktop`）：`GTA VI (VIctory).lnk` 走 `E:\Deep\_toolchain\play-gta6.cmd` → `play-gta6.ps1`（Series S + DLSS Performance + LOD + PLACED_READS），`Stop GTA VI.lnk` 结束进程。
## 九、12-05 第二轮之后：又试了四种，只有一种值得记

同样 5 分钟一轮、同一段过场：

| 配置 | 中位 fps | <15fps | 结论 |
|---|---|---|---|
| DLSS Balanced + LOD | 19 | 41/147 | 比 Performance 差，画质没换回帧率 |
| `TEXTURES_IN_PC=1 TEXTURES_BACK=1`（leowenya 的那对） | 19 | 37/147 | 无收益 |
| `JOIN_PARTS=16 RELAY=4` | 10 | 148/148 | **明显变慢，别动这两个值** |
| 上游 5e44415（自建 release） | — | — | 能跑到世界（4,477 draws、22 fps 瞬时），但采样窗口只抓到 30 fps 的前端，不可比 |

顺手修了 launcher 的一个真 bug 并推上去（`ca8d503`）：`play-foxhound.ps1` 用 `2>&1 | ForEach-Object` 接标题输出，**调用方如果把 `$ErrorActionPreference` 设成 `Stop`**，标题在 stderr 打的第一条 WARN（加载 FidelityFX DLL 时那句 `a host DLL outside the host policy`）会变成终止性错误，`finally` 里把游戏结束掉——症状就是「刚启动就退出」。现在这段循环自己把 EAP 按 `Continue` 跑，退出前还原。桌面快捷方式在补丁后又验证过一遍：能起、DLSS Performance（0.5）、三条 `detail: patched` 齐全。

目前这台机器的推荐配置就是快捷方式那一套：Series S + DLSS Performance + `VICTORY_LOD_SCALE=0.35 / SMALL_CULL=2.5 / VEHICLE_LOD_BIAS=0.5` + `VICTORY_PLACED_READS=1`，中位 21 fps，其余开关保持 launcher 默认。
## 十、量法修正：先稳定 60 秒再采样，稳态是 19 fps 而不是 21

之前把「进入世界后立刻采样」的 5 分钟算作中位 21 fps；其实前十来秒还在灌资源（`textures picked by index ... 20842 waiting`、`dropped 977 without a host pipeline (1002 being made)`），把中位数抬高了。改成**进世界后先停 60 秒再采 5 分钟**，同一配置（Series S + DLSS Performance + LOD 0.35/2.5/0.5）两轮：

| 轮次 | 中位 | 均值 | p5 | <15fps | 备注 |
|---|---|---|---|---|---|
| steady-perf | 19 | 19.0 | 18 | 3/147 | 一次 3 fps 的坑 |
| steady-perf2（缓存已热） | 19 | 18.5 | 17 | 4/147 | 一次 2 fps 的坑 |

结论：**稳态就是 19–20 fps，p5 = 18**，不是「21 fps 但有大量掉帧」。缓存热了也不会更好——那一次深坑不是冷缓存造成的。

那一帧 528 ms 的构成：`53.9 preparing: copies 20.5 ms 97.2 MB, textures 4.1 ms 72.3 MB; 0.0 on the GPU; 14.4 copying back 21.6 MB`——准备段和拷贝加起来才 54 ms，剩下约 470 ms 是**在等**（显存满时的常驻等待/管线正在建，日志里同一帧有 `1002 being made`）。所以这类坑要修得动「等」，不是再压拷贝。
## 十一、把管线先建好有没有用？没有

`victory warm` 这次重编了 **88,555 条 host 管线**，1,500 秒（每条中位 28 ms、p99 5.2 s、最长 142 秒）。之所以要全量重编，是因为我跑过一次上游 5e44415——它和本仓库**共用同一个 `VICTORY_CACHE_DIR`**，会用自己的格式重写管线库。以后两个构建要分开缓存目录。

重编前后对比（同配置、同场景）：

| | 第一分钟中位 | 稳态中位 | 稳态 p5 |
|---|---|---|---|
| 重编前 | 3 fps | 19 fps | 18 |
| 重编后 | 3 fps | 19 fps | 13 |

结论：**第一分钟不是管线问题，是纹理流送**——同一批帧的日志里是 `20,842 waiting` 的纹理和只有 `~1,000 being made` 的管线。所以想让"进世界那段"变顺，得从纹理队列/第一波上传下手，不是预热。
## 十二、进世界的第一分钟：四个旋钮都推不动

专门用 `-SettleSec 0` 量"刚进世界那段"（每 2 秒采一次窗口标题里的 fps）：

| 配置 | 首次 ≥15 fps 出现在第几个样本 | 前 40 个样本里 <10 fps 的个数 |
|---|---|---|
| 基线（DLSS Performance + LOD） | 26（约 52 秒） | 30 |
| `TEXTURE_CATCHUP=1` | 36（72 秒） | 35 |
| `TEXTURE_STAGE_MS=32`+`TEXSPK_PASS_MS=16` | 继续 3 fps | 36 |
| 先预热 88,555 条管线 | 38（76 秒） | 36 |

同一批帧的日志：`20842 waiting` 的纹理、`1002 being made` 的管线、帧时间 300–350 ms。

**结论**：这段不是配置能救的，是标题一次把两万多张纹理和上千条管线灌进来。实际用法就是**等一分钟再操作**，不要在这段时间里按方向键硬试——它只会让等待更久。
## 十三、读了两处代码，两处都已经不是瓶颈

**纹理队列**（`crates/victory-gpu/src/descriptor/host.rs:6779` 的文档与 `the_texture_queue_serves_the_newest_writes_first` 测试）：它**已经**是"先服务这一帧真正被看到的槽，然后最新与最旧的交替，内存不在的按 1/2/4 帧退避"。也就是说"可见优先"这件事层里早就做了，进场那 20,842 张待传不是排序问题。

**加载页保持**（`crates/victory-gpu/src/pipeline.rs:488` `hold_present()`，`VICTORY_FIRST_HOLD` 默认开）：只要还有 ≥64 条 host 管线在建，就把上一张完整画面（加载页）留在屏幕上，最多 120 秒。本机每次运行 `library::cold_start()` 都为真，所以这个保持**一直在生效**（日志：`first start: the picture stays as it was ... waiting=28`），而第一分钟仍然 3 fps。

我顺手加了个开关让"后来的启动也保持加载页"（`VICTORY_HOLD_LATER=1`）做对照：中位 18、147 个样本里 36 个低于 15 fps，与基线一致 → 已回滚，工作树干净。

**结论**：那一分钟花在标题自己的纹理流送上，层里既没有排序问题，也不是管线在等。要再往下走只能动"每帧给纹理多少带宽/要不要丢一些当帧"这类有画质代价的策略，或者把标题的流送本身接管——不是调参的能量级。
## 十四、全部实验一览（同一段牢房过场，每组 5 分钟）

表里 `up544415b` 与 `up544415-settled` 两行是上游 5e44415 构建**停在前端**（锁 30 fps）时采到的，不是世界内数据，只作对照存在。
| 组 | 中位 fps | 平均 | p5 | 低于 15fps 的比例 |
|---|---|---|---|---|
| `up544415-settled` | 30 | 30 | 30 | 0% |
| `up544415b` | 30 | 30 | 30 | 0% |
| `dlss-perf` | 21 | 17.5 | 3 | 21% |
| `dlss-rooms` | 21 | 17.2 | 3 | 24% |
| `lod-hydra2` | 19 | 19.1 | 18 | 0% |
| `steady-perf` | 19 | 19 | 18 | 2% |
| `steady-rooms768` | 19 | 18.5 | 17 | 3% |
| `steady-perf2` | 19 | 18.5 | 17 | 3% |
| `steady-async` | 19 | 18 | 11 | 5% |
| `warm-steady` | 19 | 18.1 | 13 | 5% |
| `base-2` | 19 | 16.1 | 3 | 20% |
| `lod-patch` | 19 | 15.3 | 3 | 24% |
| `textpc` | 19 | 15 | 3 | 25% |
| `first-catchup` | 19 | 15.1 | 3 | 25% |
| `dlss-balanced` | 19 | 14.7 | 3 | 28% |
| `copies-profile` | 18 | 14.5 | 2 | 24% |
| `hold-later` | 18 | 15 | 3 | 24% |
| `first-stage32` | 18 | 14.9 | 3 | 25% |
| `warm-firstmin` | 18 | 14.6 | 3 | 26% |
| `placed-reads` | 18 | 15.5 | 3 | 28% |
| `placed2` | 15 | 12.9 | 3 | 38% |
| `no-wait-resident` | 15 | 12.5 | 3 | 41% |
| `base-seriesS` | 14 | 12.2 | 3 | 52% |
| `vram-5200` | 14 | 12 | 3 | 62% |
| `dlss-fg` | 14 | 11.8 | 3 | 100% |
| `stage-4ms` | 12 | 10.7 | 3 | 88% |
| `join16` | 10 | 8.5 | 2 | 100% |
读法：

- **稳态档是 `steady-perf` / `steady-perf2` / `steady-rooms768` / `steady-async` / `warm-steady`**——这几轮都是"进世界停 60 秒再采"，中位都是 19，但 p5 并不同：三轮是 17–18，`warm-steady` 13、`steady-async` 11；低于 15fps 占 2–5%。这是本机真实可玩的数字。
- `dlss-perf` / `dlss-rooms` 的中位 21 是**没等 60 秒**的跑法，均值只有 17.5、21% 的样本低于 15fps——那 21 被第一分钟的 3 fps 摊平了，不代表稳态更高。
- 明显更差的：`join16`（10 fps）、`stage-4ms`（12）、`vram-5200`（14）、`dlss-fg`（14，帧生成全程 100% 低于 15fps）、`base-seriesS`（14，这才是没开 DLSS/LOD 的原始档）。
- `placed-reads` / `placed2` / `no-wait-resident` 这几轮在 15–18 之间，但都是早期没有 settle 的量法，与后面的稳态档不可直接比较。

**最终推荐**（桌面快捷方式已按此配置）：

```
Series S + DLSS Performance + LOD 0.35 / 2.5 / 0.5
```

稳态 19–20 fps，进世界先等一分钟。
> 关于 `VICTORY_PLACED_READS=1`：它在 12-02 那批跑法里看着有收益（中位帧 70 → 55–65 ms），但 12-05 加了 settle 的稳态跑法分辨不出来（开与不开都是中位 19）。所以**快捷方式里不再带它**，只保留真正被量出来有效的 DLSS Performance 与 LOD。
## 十五、把 LOD 那条结论收回一半（2026-12-05 复核）

之前写"LOD 覆盖让 draws 从 4,3xx 降到 2,532（−41%）"。复核每轮 CSV 里的 draws 列后，这个说法**站不住**：

| 轮次 | draws 中位 | draws 最小 | draws 最大 |
|---|---|---|---|
| `base-2`（未开 LOD、未开 DLSS） | 4,378 | 756 | 5,893 |
| `lod-patch`（LOD 0.35/2.5/0.5、未开 DLSS） | 4,366 | 961 | 5,569 |

两个窗口的中位数几乎一模一样。之前那个 2,532 是**某一帧**的计数，被我当成了整段。再看帧率，两轮也分不出高低：`base-2` 中位 19 / 均值 16.1 / 低于 15fps 29 个样本，`lod-patch` 中位 19 / 均值 15.3 / 36 个样本——开了 LOD 反而略差。

所以现在：

- LOD 覆盖**不算已验证有效**，`play-gta6.ps1` 里改成需要 `-Lod` 才启用（默认不带），注释写明理由与数字；
- 快捷方式默认配置退回到 **Series S + DLSS Performance**（这是唯一被稳态跑法支持的项）；
- 另外把"第一分钟 3–4 fps 持续 60–75 秒"改成 **52–76 秒**（五次实测：52、70、72、72、76）。
## 十六、交付配置的帧预算：47 ms 花在哪（2026-12-05 复算）

把每轮保留的启动日志（`out\runs\*-launch.log`，每份约 67 条 `X fps, Y ms/frame (...)`）解析后取中位（脚本 `out\framesplit.py`）：

| 组成 | 交付配置（Series S + DLSS Performance） | 未开 DLSS（`base-seriesS`） | 第一分钟两旋钮（`first-stage32`） |
|---|---|---|---|
| 一帧 | **47.0 ms** | 66.4 ms | 53.7 ms |
| 准备（preparing） | 25.6 ms | 29.2 ms | 31.8 ms |
| ├ 拷贝上去 | 11.9 ms / 45.6 MB | 13.1 ms / 82.5 MB | 15.2 ms / 87.4 MB |
| └ 纹理 | 1.0 ms / 20.9 MB | 1.1 ms / 21.6 MB | 1.1 ms / 18.5 MB |
| 卡上（GPU） | 0.0 ms | 4.8 ms | 0.3 ms |
| 拷回来 | 7.2 ms / 1.1 MB | 10.4 ms / 21.6 MB | 11.7 ms / 21.6 MB |
| **等**（帧时间减去以上） | **14.2 ms** | 32.1 ms | 7.9 ms |

两点值得记住：

1. 开 DLSS 之后拷贝上去的量从 82.5 MB 掉到 45.6 MB、拷回来从 21.6 MB 掉到 1.1 MB——标题按 0.5 的场景尺寸准备数据，所以省的不只是像素，连 CPU 侧带宽也一起省了。这是 DLSS 在这台机器上真正的收益来源。
2. 交付配置里剩下最可疑的一块是 **14.2 ms 的「等」**（占 30%），以及 25.6 ms 的准备。下一轮要查的就是这 14.2 ms 等的是什么（管线还没建好、描述符、还是 fence）；在弄清楚之前不再乱动开关。
补一句 2026-12-05 的追查结果：这 14.2 ms **不是**日志里已经记过的那些等待。把 `dlss-perf-launch.log` 里所有 wait 类计数取出来，`new card memory waited for until it is mapped` 到 1,600 次累计只有 137.1 ms（每次最长 11.1 ms），`new memory waited for` 在 1,000 次时累计 199.6 ms——摊到每帧都不到 1 ms。也就是说 14.2 ms 花在**没有被记录的地方**，最可能是等上一批提交在卡上完成（fence / 队列）那一段，而这一层目前没有逐帧的等待计时。下一轮真正该做的不是调开关，而是先在提交边界上把这段等待量出来。
## 十七、那 14 ms 不在「提交之间」（2026-12-05 实测）

给 `copystat.rs` 加了一个由 `VICTORY_BETWEEN=1` 开关控制的计数器：把各提交线程累计的 `between`（上一次提交结束到下一次提交开始的间隙）求和，每 512 次提交打一行。用 `--features diagnostics` 的 release 构建跑了一轮 5 分钟（DLSS Performance），日志：

```
between submissions, since the start: 201 ms, 6 us a submission
between submissions, since the start: 63 ms, 1 us a submission
between submissions, since the start: 194 ms, 6 us a submission
```

**每次提交之间的间隙只有 1–6 微秒**，累计到跑完也就 200 ms 上下。所以那 14.2 ms 不在提交之间——它要么在提交内部（等上一批在卡上完成、等提交锁），要么在 present 里。

顺带一个必须记住的坑：`--features diagnostics` 这次跑出 **6.4 fps / 156.9 ms 一帧**，而同一配置的普通 release 是 47 ms。**带诊断特性的构建不能拿来比绝对帧率**，只能看比例和计数。