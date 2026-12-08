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



# 需求/特性反馈基本流程 <br />
1、开发者/sig在本贴的表格中填写要合入该版本的需求/特性，并同时填写需求issue及链接 （请在收集截止时间前提交）      <br>
2、申请在版本release management sig例会上评审需求 （owner或者SIG maintainer参会）
<br><br>
