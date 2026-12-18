# TLB 与地址翻译缓存

[首页](../README.md) / [课程目录](../CATALOG.md) / [02 Linux 进程与内存](../CATALOG.md#unit-02) · 第 13 课

> **学习目标**　区分 TLB 未命中与缺页中断。

<details>
<summary>本篇目录 · 5 节</summary>

- [01 · 本质](#s01)
- [02 · 命中/未命中流程](#s02)
- [03 · 刷新与失效](#s03)
- [04 · 性能影响](#s04)
- [05 · 生产场景](#s05)

</details>

TLB（Translation Lookaside Buffer）是[页表](页表.md)项的高速缓存，用于加速[虚拟内存空间](虚拟内存空间.md)到物理地址的转换。

<a id="s01"></a>

## 01 · 本质

- **本质**：缓存最近使用的[页表](页表.md)项（PTE），减少[页表](页表.md)访问次数。
- 位置：通常集成在 CPU 内部，命中延迟极低。

<a id="s02"></a>

## 02 · 命中/未命中流程

```mermaid
graph TD
    Start[CPU 访问虚拟地址] --> MMU[硬件 MMU 接收]
    MMU --> TLB_Check{检查 TLB 缓存}

    TLB_Check -->|命中 Hit| FastPath[极速路径：直接组合物理地址]
    TLB_Check -->|未命中 Miss| SlowPath[慢速路径：遍历多级页表]

    SlowPath --> UpdateTLB[将新页表项写入 TLB]
    UpdateTLB --> FastPath
    FastPath --> Access[读写物理内存]
```

- **命中**：直接得到物理页帧号，完成地址转换。
- **未命中**：触发页表遍历（可能多级），再把结果写入 TLB。

<a id="s03"></a>

## 03 · 刷新与失效

- **进程切换**：需要切换地址空间，TLB 可能整体刷新。
- **页表更新**：修改页表项时，相关 TLB 需要失效（TLB shootdown）。
- **ASID/PCID**：通过地址空间标识减少全量刷新。

<a id="s04"></a>

## 04 · 性能影响

- TLB miss 会带来多级页表访问，显著增加内存访问延迟。
- 大页（[HugePages](HugePages.md)）可减少 TLB miss，提升吞吐。

<a id="s05"></a>

## 05 · 生产场景

- 高并发服务与数据库对 TLB miss 极其敏感。
- 容器密度提升时，频繁上下文切换容易造成 TLB 失效。

---

[← 上一篇 · 页表与地址翻译](页表.md) · [本单元目录](../CATALOG.md#unit-02) · [下一篇 · 缺页中断与按需分配 →](缺页中断.md)
