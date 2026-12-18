## TLB

TLB（Translation Lookaside Buffer）是[[页表]]项的高速缓存，用于加速[[虚拟内存空间]]到物理地址的转换。

### 本质
- **本质**：缓存最近使用的[[页表]]项（PTE），减少[[页表]]访问次数。
- 位置：通常集成在 CPU 内部，命中延迟极低。

### 命中/未命中流程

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

### 刷新与失效
- **进程切换**：需要切换地址空间，TLB 可能整体刷新。
- **页表更新**：修改页表项时，相关 TLB 需要失效（TLB shootdown）。
- **ASID/PCID**：通过地址空间标识减少全量刷新。

### 性能影响
- TLB miss 会带来多级页表访问，显著增加内存访问延迟。
- 大页（[[HugePages]]）可减少 TLB miss，提升吞吐。

### 生产场景
- 高并发服务与数据库对 TLB miss 极其敏感。
- 容器密度提升时，频繁上下文切换容易造成 TLB 失效。
