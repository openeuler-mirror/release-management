# Version Info
openEuler 24.03 LTS SP5 是基于6.6内核的LTS版本（参见[版本生命周期](https://www.openeuler.org/zh/other/lifecycle/)），面向服务器、云、边缘计算和嵌入式场景，提供更多新特性和功能，给开发者和用户带来全新的体验，服务更多的领域和更多的用户。<br>


# Release Plan
注意：为保障Next拉取24.03-LTS-SP5分支后，Next分支特性不遗漏，本次24.03-LTS-SP5拉取时间延后至2026/12/03代码冻结后，2026/12/04启动24.03-LTS-SP5拉取和构建。
| Stage Name                  | Deadline for PR | Begin Time | End Time   | Days |     Notes                                        |
|-----------------------------|-----------------|------------|------------|------|-------------------------------------------       |
| Collect key features        | -               | 2026/9/1   | 2026/10/30 | 60   | 版本需求收集                                      |
| Change Review 1             | -               | 2026/10/1  | 2026/11/6  | 37   | Review 软件包变更（升级）SP版本尽可能保持版本不变   |
| Herited features            | -               | 2026/10/1  | 2026/10/29 | 29   | 继承特性合入（Branch前完成合入）                   |
| Develop                     | -               | 2026/10/1  | 2026/12/4  | 65   | 新特性开发，合入24.03 LTS Next                    |
| Kernel freezing             | -               | 2026/10/1  | 2026/11/5  | 36   | 内核冻结，KABI稳定                                |
| Next Build                  | -               | 2026/10/1  | 2026/10/15 | 15   | 启动新版本构建，新开发特性合入                      |
| Alpha                       |                 | 2026/10/16 | 2026/10/22 | 7    | Alpha版本发布，24.03 LTS Next开发者测试             |
| Test round 1                | 2026/10/22 12:00 | 2026/10/23 | 2026/10/29 | 7    | 24.03 LTS Next模块测试                             |
| Test round 2                | 2026/10/29 12:00 | 2026/10/30 | 2026/11/5  | 7    | 24.03 LTS Next模块测试                            |
| Change Review 2             |                  | 2026/11/2  | 2026/11/5  | 4    | 发起软件包淘汰评审                                 |
| Test round 3 (Beta Version) | 2026/11/5 12:00  | 2026/11/6  | 2026/11/12 | 7    | 24.03 LTS Next Beta版本发布，24.03 LTS SP5 模块测试 |
| Test round 4                | 2026/11/12 12:00 | 2026/11/13 | 2026/11/19 | 7    | 24.03 LTS Next 模块测试                            |
| Test round 5                | 2026/11/19 12:00 | 2026/11/20 | 2026/11/26 | 7    | 24.03 LTS Next 模块测试                            |
| Test round 6                | 2026/11/26 12:00 | 2026/11/27 | 2026/12/3  | 7    | 24.03 LTS Next 模块测试                            |
| Change Review 3             |                  | 2026/12/1  | 2026/12/3  | 3    | 确定软件包发布范围                                 |
| Test round 7                | 2026/12/3 12:00  | 2026/12/4  | 2026/12/10 | 7    | 全量验证(全量SIT，分支冻结，只允许bugfix)          |
| Branch                      | -                | 2026/12/4  | 2026/12/8  | 5    | **24.03 LTS Next 拉取 24.03 LTS SP5 分支**        |
| Test round 8                | 2026/12/10 12:00 | 2026/12/11 | 2026/12/17 | 7    | 回归测试（基于24.03-LTS-SP5）                      |
| Test round 9                | 2026/12/17 12:00 | 2026/12/18 | 2026/12/24 | 7    | 回归测试 (基于24.03-LTS-SP5,bugfix也冻结)          |
| Release Review              | -               | 2026/12/24 | 2026/12/25 | 2    | 版本发布决策/ Go or No Go                         |
| Release preparation         | -               | 2026/12/20 | 2026/12/29 | 10   | 发布前准备阶段，发布件系统梳理                      |
| Release                     | -               | 2026/12/30 | 2026/12/31 | 2    | 社区Release评审通过正式发布                        |


# 代码合入说明
创新版本代码继承master分支 <br>
// 新特性代码请及时合入版本&自验证，跟随整体计划赶在第一轮转测试


# Feature list
状态说明：Discussion(方案讨论，需求未接受)、 Developing(开发中)、 Testing(测试中)、 Accepted(已验收) <br>
发布方式：ISO、Everything、EPOL、oepkgs、独立发布等

|no|feature|status|sig|owner|发布方式|涉及软件包列表|
|:----|:---|:---|:--|:----|:----|:----|
|[2607](https://atomgit.com/openeuler/release-management/issues/2607)|提升lz4 riscv架构的压缩速度|Testing|sig-Base-service|[@zhengziyang_z](https://atomgit.com/zhengziyang_z)|ISO|lz4|
|[2608](https://atomgit.com/openeuler/release-management/issues/2608)|提升snappy riscv架构的压缩和解压缩速度|Testing|sig-Base-service|[@zhengziyang_z](https://atomgit.com/zhengziyang_z)|ISO|snappy|
|[2609](https://atomgit.com/openeuler/release-management/issues/2609)|优化redis riscv架构下的性能|Testing|sig-DB|[@zhengziyang_z](https://atomgit.com/zhengziyang_z)|ISO|redis|
|[2610](https://atomgit.com/openeuler/release-management/issues/2610)|zstd 增加 RISC-V 64 位架构检测，启用 64 位优化代码路径|Testing|sig-Base-service|[@zhengziyang_z](https://atomgit.com/zhengziyang_z)|ISO|zstd|
|[2611](https://atomgit.com/openeuler/release-management/issues/2611)|x264库：RISC-V架构的系列优化|Testing|sig-Desktop|[@zhengziyang_z](https://atomgit.com/zhengziyang_z)|ISO|x264|
|[2612](https://atomgit.com/openeuler/release-management/issues/2612)|ffmpeg库：RISC-V架构优化|Testing|sig-Desktop|[@zhengziyang_z](https://atomgit.com/zhengziyang_z)|ISO|ffmpeg|
|[2613](https://atomgit.com/openeuler/release-management/issues/2613)|openssl库：RISC-V架构的系列优化|Testing|sig-security-facility|[@zhengziyang_z](https://atomgit.com/zhengziyang_z)| ISO      |openssl|
|[2614](https://atomgit.com/openeuler/release-management/issues/2614)|isa-l库：CRC算法和adler算法在RISC-V架构的优化|Testing|sig-dev-utils|[@zhengziyang_z](https://atomgit.com/zhengziyang_z)|ISO|isa-l|
|[2634](https://gitcode.com/openeuler/release-management/issues/2634)|内生国密核心组件|Developing|sig-confidential-computing|[@gongchangsui](https://gitcode.com/gongchangsui)|ISO|itrustee_client,itrustee_tzdriver,vtz_proxy,vtzdriver|
|[2635](https://atomgit.com/openeuler/release-management/issues/2635)|非临时存储（Non-temporal Store，NT Store）优化拓展|Testing|sig-Compiler|[@optivex](https://atomgit.com/optivex)|ISO|gcc|
|[2636](https://atomgit.com/openeuler/release-management/issues/2636)|回移 Cache Aware Scheduling（CAS）特性|Developing|sig-Kernel|[@xrace](https://atomgit.com/xrace)|ISO|kernel|
|[2637](https://atomgit.com/openeuler/release-management/issues/2637)|GCC: 海光C86-4G-M4/6/7/8架构支持|Accepted|sig-Compiler|[@jedilyn](https://atomgit.com/jedilyn)|ISO|gcc|
|[2639](https://atomgit.com/openeuler/release-management/issues/2639)|GCC：向量化以及IRA等优化backport与正确性修复同步|Developing|sig-Compiler|[@haibaoo](https://atomgit.com/haibaoo)|ISO|gcc|
|[2638](https://atomgit.com/openeuler/release-management/issues/2638)|支持hygon CSV3 热迁移|Developing|sig-Kernel|[@nileilei](https://atomgit.com/nileilei)|ISO|kernel|
|[2640](https://atomgit.com/openeuler/release-management/issues/2640)|支持用户态VMM直接管理CSV3虚拟机的加密内存和非加密内存|Developing|sig-Kernel|[@nileilei](https://atomgit.com/nileilei)|ISO|kernel|
|[2641](https://atomgit.com/openeuler/release-management/issues/2641)|vTKM支持CSV3虚拟机|Developing|sig-Kernel|[@xisme](https://atomgit.com/xisme)|ISO|kernel|
|[2642](https://atomgit.com/openeuler/release-management/issues/2642)|zlib：海光C86-4G/H平台zlib性能优化|Developing|sig-Base-service|[@zhuchao576991830](https://atomgit.com/zhuchao576991830)|ISO|zlib|
|[2643](https://atomgit.com/openeuler/release-management/issues/2643)|gzip：海光C86-4G/H平台gzip性能优化|Developing|sig-Base-service|[@zhuchao576991830](https://atomgit.com/zhuchao576991830)|ISO|gzip|
|[2648](https://atomgit.com/openeuler/release-management/issues/2648)|基于海光平台的snappy压缩库性能优化|Accepted|sig-Base-service|[@MaMaodi](https://atomgit.com/MaMaodi)|ISO|snappy|
|[2649](https://atomgit.com/openeuler/release-management/issues/2649)|基于海光平台的zstd压缩库性能优化|Testing|sig-Base-service|[@MaMaodi](https://atomgit.com/MaMaodi)|ISO|zstd|
|[2677](https://atomgit.com/openeuler/release-management/issues/2677)|引入 syskits 3.3.13-2 基础命令工具集及结构化数据管线能力|Testing|sig-MCP-Tools-Ecosystem|[@chr2301137125](https://atomgit.com/chr2301137125)|Everything|syskits|
|[2660](https://atomgit.com/openeuler/release-management/issues/2660)|【openEuler 24.03 LTS SP5】支持鲲鹏超节点千级节点百TB级内存池高性能KVCache访问|Developing|sig-yuanrong|[@ougongchang](https://atomgit.com/ougongchang)|EPOL|yuanrong-datasystem|
|[2661](https://atomgit.com/openeuler/release-management/issues/2661)|【openEuler 24.03 LTS SP5】RAM-A支持Agent语义映射与KVC协同调度|Developing|sig-Intelligence|[@xtchen](https://atomgit.com/xtchen),[@vanient9gap](https://atomgit.com/vanient9gap)|EPOL|RAM-A|
|[2662](https://atomgit.com/openeuler/release-management/issues/2662)|【openEuler 24.03 LTS SP5】openEuler兼容oGMemory记忆系统，支持动态图谱与混合检索；支持数据引用与按需引入|Developing|openGauss|[@Jonathan666](https://atomgit.com/Jonathan666)|社区协同|oGMemory|
|[2663](https://atomgit.com/openeuler/release-management/issues/2663)|【openEuler 24.03 LTS SP5】可观测系统框架：构建基于进程/文件/网络等系统接口的Agent旁路可观测系统，导出标准OpenTelemetry接口到管理面对接普罗等运维系统使用，并支持内核态治理管控、动态更新|Developing|sig-intelligence|[@yaozhenhe](https://atomgit.com/yaozhenhe)|EPOL|AcTrail|
|[2664](https://atomgit.com/openeuler/release-management/issues/2664)|【openEuler 24.03 LTS SP5】AgentMoss全链路行为监控|Developing|sig-intelligence|[@kenhkl](https://atomgit.com/kenhkl),[@smartwangwang](https://atomgit.com/smartwangwang)|EPOL|AgentMoss,AgentSecurity|
|[2665](https://atomgit.com/openeuler/release-management/issues/2665)|【openEuler 24.03 LTS SP5】AgentCensor 安全护栏和隐私保护|Developing|sig-DevStation|[@coco12373](https://atomgit.com/coco12373)|EPOL|AgentCensor|
|[2666](https://atomgit.com/openeuler/release-management/issues/2666)|【openEuler 24.03 LTS SP5】支持Agent亲和的文件系统可回滚能力|Developing|sig-kernel|[@yubo-liu1](https://atomgit.com/yubo-liu1),[@mingrui-liu](https://atomgit.com/mingrui-liu)|EPOL|kernel|
|[2682](https://atomgit.com/openeuler/release-management/issues/2682)|【openEuler 24.03 LTS SP5】【虚拟化】24.03LTS的host使用22.03LTS的Guest，支持热调整规格|Developing|sig-virt|[@LSS5773](https://atomgit.com/LSS5773)|Everything|qemu|
|[2683](https://atomgit.com/openeuler/release-management/issues/2683)|【openEuler 24.03 LTS SP5】虚拟化支持memlink回收Guest内的pagecache和Guest内空闲内存规整能力|Developing|sig-long|[@leizongkun](https://atomgit.com/leizongkun)|Everything|memlinkd,kernel,qemu,libvirt|
|[2684](https://atomgit.com/openeuler/release-management/issues/2684)|【openEuler 24.03 LTS SP5】【编译器】首发毕昇JDK25，基础性能提升10%|Developing|Compiler SIG|[@xiejf2020](https://atomgit.com/xiejf2020)|Everything|bishengjdk-25|
|[2685](https://atomgit.com/openeuler/release-management/issues/2685)|【openEuler 24.03 LTS SP5】llvm-bolt 18支持golang应用二进制反馈优化|Developing|Compiler SIG|[@rfwang07](https://atomgit.com/rfwang07)|Everything|llvm-project,golang|
|[2686](https://atomgit.com/openeuler/release-management/issues/2686)|【openEuler 24.03 LTS SP5】在GCC14副版本，对SPECCPU2017场景性能提升|Developing|Compiler SIG|[@CutieDeng](https://atomgit.com/CutieDeng)|Everything|gcc-14,gcc|
|[2702](https://atomgit.com/openeuler/release-management/issues/2702)|【openEuler 24.03 LTS SP5】GCC4oE 鲲鹏950亲和特性和内存优化，数据库RocksDB性能↑5%|Developing|Compiler SIG|[@yly97](https://atomgit.com/yly97)|ISO|gcc|
|[2687](https://atomgit.com/openeuler/release-management/issues/2687)|【openEuler 24.03 LTS SP5】【AI】【智能诊断】vmcore 宕机问题小时级分析定位|Developing|sig Intelligence|[@zxstty](https://atomgit.com/zxstty)|EPOL|witty-agents|
|[2688](https://atomgit.com/openeuler/release-management/issues/2688)|【openEuler 24.03 LTS SP5】虚拟机与物理机场景支持UVB over UB message 通信方式|Developing|sig-kernel|[@Morax_Zhongli](https://atomgit.com/Morax_Zhongli)|ISO|kernel|
|[2689](https://atomgit.com/openeuler/release-management/issues/2689)|【openEuler 24.03 LTS SP5】OBMM预留内存池支持设置调整单节点借出上限|Developing|sig-kernel|[@yuhao_zhang](https://atomgit.com/yuhao_zhang)|ISO|kernel|
|[2690](https://atomgit.com/openeuler/release-management/issues/2690)|【openEuler 24.03 LTS SP5】qemu支持UVB通道信息上报需求描述|Developing|sig-virt|[@caojinhuahw](https://atomgit.com/caojinhuahw)|Everything|qemu|
|[2691](https://atomgit.com/openeuler/release-management/issues/2691)|【openEuler 24.03 LTS SP5】支持弹性内存技术|Developing|sig-kernel|[@gesefudiao](https://atomgit.com/gesefudiao)|ISO|kernel|
|[2692](https://atomgit.com/openeuler/release-management/issues/2692)|【openEuler 24.03 LTS SP5】【AI】【推理加速】通智算资源动态隔离，降低智算服务性能影响|Developing|sig-kernel|[@zqiao216](https://atomgit.com/zqiao216)|ISO|kernel|
|[2693](https://atomgit.com/openeuler/release-management/issues/2693)|【openEuler 24.03 LTS SP5】多类运行时兼容：新增shim组件，对接K8S，兼容Runc/Kata运行时|Developing|sig-CloudNative|[@zhourenjianz](https://atomgit.com/zhourenjianz)|EPOL|KASandbox|
|[2694](https://atomgit.com/openeuler/release-management/issues/2694)|【openEuler 24.03 LTS SP5】Conch沙箱管理引擎和StratoVirt虚拟化运行时，支持安全沙箱能力|Developing|sig-CloudNative|[@hu-zhangying](https://atomgit.com/hu-zhangying)|EPOL|stratovirt,conch|
|[2695](https://atomgit.com/openeuler/release-management/issues/2695)|【openEuler 24.03 LTS SP5】E2B支持安卓沙箱类型|Developing|sig-CloudNative,sig-Virt|[@feijianqiang](https://atomgit.com/feijianqiang),[@kevinzhu1](https://atomgit.com/kevinzhu1)|EPOL|KASandbox|
|[2696](https://atomgit.com/openeuler/release-management/issues/2696)|【openEuler 24.03 LTS SP5】【嵌入式】实时容器运行时（MicRun）|Developing|sig-Embedded|[@wanminghu](https://atomgit.com/wanminghu),[@aixxxx1](https://atomgit.com/aixxxx1)|Everything|mcs,yocto-meta-openeuler|
|[2697](https://atomgit.com/openeuler/release-management/issues/2697)|【openEuler 24.03 LTS SP5】【灵衢】【部署运维】超节点故障定界工具定界能力增强和性能优化，减少问题定界时长|Developing|sig-intelligence|[@yukizhao](https://atomgit.com/yukizhao),[@li-yuanrong1](https://atomgit.com/li-yuanrong),[@Eusford_0526](https://atomgit.com/Eusford_0526),[@hongyu-shi](https://atomgit.com/hongyu-shi)|Everything|witty-ub|
|[2698](https://atomgit.com/openeuler/release-management/issues/2698)|【openEuler 24.03 LTS SP5】【嵌入式】软实时调优|Developing|sig-Embedded|[@fanglinxu2025](https://atomgit.com/fanglinxu2025)|Everything|src-kernel,yocto-meta-openeuler|
|[2699](https://atomgit.com/openeuler/release-management/issues/2699)|【openEuler 24.03 LTS SP5】KubeOS裸金属部署：Live ISO镜像安装；OS原子升级(支持只准备、不立刻重启)；常规重启和系统升级自定义执行脚本；首次启动本地配置|Developing|sig-CloudNative|[@li-yuanrong](https://atomgit.com/li-yuanrong),[@NEARU](https://atomgit.com/NEARU),[@ddcc111](https://atomgit.com/ddcc111)|Everything|KubeOS|
|[2700](https://atomgit.com/openeuler/release-management/issues/2700)|【openEuler 24.03 LTS SP5】鲲鹏亲和沙箱 Checkpoint 与跨节点 Fork 快速克隆恢复|Developing|sig-CloudNative|[@zhourenjianz](https://atomgit.com/zhourenjianz)|EPOL|KASandbox|
|[2701](https://atomgit.com/openeuler/release-management/issues/2701)|【openEuler 24.03 LTS SP5】快启高并发：提升单机沙箱并发启动效率，提升集群沙箱的并发启动效率|Developing|sig-CloudNative|[@zouziqiang](https://atomgit.com/zouziqiang),[@zhoudong01](https://atomgit.com/zhoudong01),[@XiaoluPaul](https://atomgit.com/XiaoluPaul)|EPOL|KASandbox|
|[2703](https://atomgit.com/openeuler/release-management/issues/2703)|【openEuler 24.03 LTS SP5】openEuler CCA DA特性加固并支持UB设备直通|Developing|sig-kernel,sig-virt|[@bob_1211](https://atomgit.com/bob_1211),[@hjx_gitff](https://atomgit.com/hjx_gitff)|ISO|kernel,qemu|
|[2704](https://atomgit.com/openeuler/release-management/issues/2704)|【openEuler 24.03 LTS SP5】E2B 沙箱启动与快照性能全面优化|Developing|sig-CloudNative|[@fqy_Sandbox](https://atomgit.com/fqy_Sandbox)|EPOL|KASandbox|
|[2705](https://atomgit.com/openeuler/release-management/issues/2705)|【openEuler 24.03 LTS SP5】Firecracker 双版本分支维护与 openEuler 生态适配|Developing|sig-CloudNative|[@houhc7](https://atomgit.com/houhc7)|EPOL|KASandbox|
|[2706](https://atomgit.com/openeuler/release-management/issues/2706)|鲲鹏支持PV spinlock，提升虚拟机超分部署下的业务性能不下降|Developing|sig-Virt|[@gcw_dHdTuzmg](https://atomgit.com/gcw_dHdTuzmg)|Everything|kernel,qemu,libvirt|
|[2707](https://atomgit.com/openeuler/release-management/issues/2707)|【openEuler 24.03 LTS SP5】LLVM使能编译优化特性，提升数据压缩zlib、数据库levelDB应用性能|Developing|Compiler SIG|[@eastb233](https://atomgit.com/eastb233)|Everything|llvm-project|
|[2708](https://atomgit.com/openeuler/release-management/issues/2708)|【openEuler 24.03 LTS SP5】LLVM支持鲲鹏950 HBC指令，并自动实现高偏置指令到HBC指令的转换，提升应用性能|Developing|Compiler SIG|[@eastb233](https://atomgit.com/eastb233)|Everything|llvm-project|
|[2709](https://atomgit.com/openeuler/release-management/issues/2709)|【openEuler 24.03 LTS SP5】发布Rust for oE接入LLVM for oE，使能LLVM for oE优化能力，在Rust Benchmark上获得性能提升|Developing|Compiler SIG|[@eastb233](https://atomgit.com/eastb233)|Everything|llvm-project,rust|
|[2710](https://atomgit.com/openeuler/release-management/issues/2710)|【openEuler 24.03 LTS SP5】提供高性能版Triton-CPU编译器，提升FlagGems典型算子性能|Developing|Compiler SIG|[@eastb233](https://atomgit.com/eastb233)|Everything|llvm-project,triton-cpu|
|[2711](https://atomgit.com/openeuler/release-management/issues/2711)|【openEuler 24.03 LTS SP5】优化算子下发性能，提升CPU侧性能|Developing|Compiler SIG|[@linjiyuan](https://atomgit.com/linjiyuan)|EPOL|cinderx|
|[2712](https://atomgit.com/openeuler/release-management/issues/2712)|【openEuler 24.03 LTS SP5】通过CPython插件式JIT优化，提升CPython解释器执行效率|Developing|Compiler SIG|[@linjiyuan](https://atomgit.com/linjiyuan)|EPOL|cinderx|
|[2713](https://atomgit.com/openeuler/release-management/issues/2713)|【编译器】突破双卡表等GC算法优化、SVE向量化指令优化等技术，Java微服务↑5~10%|Developing|Compiler SIG|[@xiejf2020](https://atomgit.com/xiejf2020)|Everything|bishengjdk-21|
|[2714](https://atomgit.com/openeuler/release-management/issues/2714)|【openEuler 24.03 LTS SP5】ANNC支持TF1.15/ORT 1.26|Developing|Compiler SIG|[@yly97](https://atomgit.com/yly97)|Everything|ANNC|
|[2715](https://atomgit.com/openeuler/release-management/issues/2715)|【openEuler 24.03 LTS SP5】AI图编译器ANNC自动图融合优化，领先开源XLA性能20%|Developing|Compiler SIG|[@yuyufeng](https://atomgit.com/yuyufeng)|Everything|ANNC|
|[2716](https://atomgit.com/openeuler/release-management/issues/2716)|【openEuler 24.03 LTS SP5】Go内存分配/GC亲和加速，提升微服务场景性能|Developing|Compiler SIG|[@rfwang07](https://atomgit.com/rfwang07)|Everything|golang|
|[2717](https://atomgit.com/openeuler/release-management/issues/2717)|【openEuler 24.03 LTS SP5】鲲鹏950上，SPECCPU2026场景，通过编译器优化，提升性能|Developing|Compiler SIG|[@huang-xiaoquan](https://atomgit.com/huang-xiaoquan)|Everything|gcc-14,gcc|
|[2718](https://atomgit.com/openeuler/release-management/issues/2718)|【openEuler 24.03 LTS SP5】更新openEuler安全配置规范条目，并适配OpenSCAP扫描工具|Developing|sig-security-facility|[@zhengxiaoxiaoGitee](https://atomgit.com/zhengxiaoxiaoGitee)|Everything|scap-security-guide,security-configuration-benchmark|
|[2663](https://atomgit.com/openeuler/release-management/issues/2663)|【openEuler 24.03 LTS SP5】可观测系统框架：构建基于进程/文件/网络等系统接口的Agent旁路可观测系统，导出标准OpenTelemetry接口到管理面对接普罗等运维系统使用，并支持内核态治理管控、动态更新|Developing|sig-intelligence|[@yaozhenhe](https://atomgit.com/yaozhenhe)|EPOL|AcTrail|
|[2732](https://atomgit.com/openeuler/release-management/issues/2732)|【openEuler 24.03 LTS SP5】openEuler OS提供开箱即用的AI Infra和Agent Infra基础软件包和工具集|Developing|sig-intelligence|[@fulaonainaitiaowu](https://atomgit.com/fulaonainaitiaowu),[@zxstty](https://atomgit.com/zxstty)|独立发布|ai-cluster-recipes,openeuler-docker-images|
|[2734](https://atomgit.com/openeuler/release-management/issues/2734)|【openEuler 24.03 LTS SP5】南向-推理镜像：基于xlite、核隔离和npu时分复用等特性，打造一体机推理加速镜像|Developing|sig-intelligence|[@zxstty](https://atomgit.com/zxstty)|EPOL,ISO|openeuler-docker-images|
|[2733](https://atomgit.com/openeuler/release-management/issues/2733)|【openEuler 24.03 LTS SP5】革新openEuler官网兼容性专区，增加AI算力板块|Developing|sig-intelligence|[@fulaonainaitiaowu ](https://atomgit.com/fulaonainaitiaowu )|独立发布|compute-cards,openEuler-portal,cve-sa-backend|
|[2719](https://atomgit.com/openeuler/release-management/issues/2719)|【openEuler 24.03 LTS SP5】鲲鹏沙箱镜像构建流水线支持|Developing|sig-CloudNative|[@xhmlja ](https://atomgit.com/xhmlja )|EPOL|KASandbox|
|[2720](https://atomgit.com/openeuler/release-management/issues/2720)|【openEuler 24.03 LTS SP5】沙箱模板存储压缩支持|Developing|sig-CloudNative|[@xhmlja ](https://atomgit.com/xhmlja )|EPOL|KASandbox|
|[2721](https://atomgit.com/openeuler/release-management/issues/2721)|【openEuler 24.03 LTS SP5】基于 OverlayFS 增量快照的沙箱 Checkpoint/Restore 的性能优化|Developing|sig-CloudNative|[@fly_1997](https://atomgit.com/fly_1997 )|EPOL|KASandbox|
|[2722](https://atomgit.com/openeuler/release-management/issues/2722)|【openEuler 24.03 LTS SP5】Sandbox-runtime 统一适配层对接多沙箱生态需求|Developing|sig-CloudNative|[@zouziqiang](https://atomgit.com/zouziqiang),[@zhoudong01](https://atomgit.com/zhoudong01),[@XiaoluPaul](https://atomgit.com/XiaoluPaul)|EPOL|KASandbox|
|[2723](https://atomgit.com/openeuler/release-management/issues/2723)|【openEuler 24.03 LTS SP5】支持Windows沙箱|Developing|sig-CloudNative,sig-Virt|[@feijianqiang](https://atomgit.com/feijianqiang),[@kevinzhu1](https://atomgit.com/kevinzhu1)|EPOL|KASandbox|
|[2724](https://atomgit.com/openeuler/release-management/issues/2724)|【openEuler 24.03 LTS SP5】【混部】在离线混部相关特性支持CGroupV2|Developing|sig-kernel|[@zqiao216](https://atomgit.com/zqiao216)|ISO|kernel|
|[2725](https://atomgit.com/openeuler/release-management/issues/2725)|【openEuler 24.03 LTS SP5】鲲鹏支持嵌套虚拟化PVM|Developing|sig-virt|[@yangqx123](https://atomgit.com/yangqx123),[@did-you-collect-the-wool-today](https://atomgit.com/did-you-collect-the-wool-today)|ISO|kernel|
|[2726](https://atomgit.com/openeuler/release-management/issues/2726)|【openEuler 24.03 LTS SP5】【NPU存储直通】 实现NPU显存和NVMe SSD之间的数据搬移，消除Host DDR的中转|Developing|sig-Kernel|[@htforge](https://atomgit.com/htforge),[@qq_40119486](https://atomgit.com/qq_40119486)|ISO|kernel|
|[2727](https://atomgit.com/openeuler/release-management/issues/2727)|【openEuler 24.03 LTS SP5】用户态调度sched_ext支持Java微服务优化策略|Developing|sig-Kernel|[@MS_555](https://atomgit.com/MS_555)|EPOL|scx|
|[2728](https://atomgit.com/openeuler/release-management/issues/2728)|【openEuler 24.03 LTS SP5】网络中断线程化调度|Developing|sig-Kernel|[@airsola0711](https://atomgit.com/airsola0711)|ISO|kernel|
|[2729](https://atomgit.com/openeuler/release-management/issues/2729)|【openEuler 24.03 LTS SP5】数据库共享内存数据无感回迁|Developing|sig-Kernel,sig-loong|[@TrueAI](https://atomgit.com/TrueAI),[@hazenoeasy](https://atomgit.com/hazenoeasy),[@gao-tianxiong](https://atomgit.com/gao-tianxiong)|ISO|kernel,obmm|
|[2730](https://atomgit.com/openeuler/release-management/issues/2730)|【openEuler 24.03 LTS SP5】Page Offline特性优化需求描述|Developing|sig-Kernel|[@hewanhan](https://atomgit.com/hewanhan)|ISO|kernel|
|[2731](https://atomgit.com/openeuler/release-management/issues/2731)|【openEuler 24.03 LTS SP5】匿名内存支持压缩去重|Developing|sig-Kernel|[@gesefudiao](https://atomgit.com/gesefudiao)|ISO|kernel|


# 需求/特性反馈基本流程 <br />
1、开发者/sig在本贴的表格中填写要合入该版本的需求/特性，并同时填写需求issue及链接 （请在收集截止时间前提交）      <br>
2、申请在版本release management sig例会上评审需求 （owner或者SIG maintainer参会）
<br><br>
