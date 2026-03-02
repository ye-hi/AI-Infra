StormService 是 AIBrix 中专为 **大模型推理容器生命周期管理** 设计的核心组件，尤其针对 **Prefill/Decode 解耦架构** 和多种并行部署模式（TP/PP/单卡）提供统一编排能力。

| 层级  | 资源           | 职责                   | 关键特性                  |
| --- | ------------ | -------------------- | --------------------- |
| L1  | StormService | 服务单元顶层抽象             | 定义副本数、更新策略、RoleSet 模板 |
| L2  | RoleSet      | 角色集合（Prefill/Decode） | 包含多个角色，支持独立扩缩容        |
| L3  | Pods         | 实际推理容器               | 执行具体推理任务              |
💡 **分层优势**：

- **配置自上而下传播**：`StormService → RoleSet → Pods`
- **状态自下而上同步**：`Pods → RoleSet → StormService`
- **解耦管理逻辑**：各层有独立 reconciler，职责清晰


---

### 二、双模部署：自动适配业务场景

| 模式               | 触发条件         | 适用场景                 | 核心特性                                    |
| ---------------- | ------------ | -------------------- | --------------------------------------- |
| **Replica Mode** | replicas > 1 | 标准多副本服务              | • 独立 RoleSet 副本  <br>• 以 RoleSet 为单位扩缩容 |
| **Pooled Mode**  | replicas = 1 | 解耦架构（Prefill/Decode） | • 角色池化共享  <br>• **角色级独立扩缩容**（规划中）       |

---
### 三、智能更新策略：保障服务连续性

#### 1. **StormService 层更新**

| 策略                 | 适用模式         | 工作机制                                      | 优势                       |
| ------------------ | ------------ | ----------------------------------------- | ------------------------ |
| **Rolling Update** | Replica Mode | 逐步替换 RoleSet，遵守 `MaxUnavailable/MaxSurge` | ✅ 零中断升级  <br>✅ 资源可控      |
| **InPlace Update** | Pooled Mode  | 直接更新 RoleSet 配置，不重建 Pod                   | ✅ 无额外 GPU 开销  <br>✅ 快速生效 |
#### 2. **RoleSet 层滚动策略**
|策略|适用场景|行为|
|---|---|---|
|**Sequential**|状态敏感服务|逐个更新角色|
|**Parallel**|无状态服务|所有角色同时更新|
|**Interleaved**|复杂依赖场景|同步协调各角色更新进度|

---

### 四、状态管理：Stateful vs Stateless
stateful说明pod有状态，每个pod不一样，为了解决pd分离时的增删。

| 类型            | 同步器                   | Pod 特性                           | 适用场景           |
| ------------- | --------------------- | -------------------------------- | -------------- |
| **Stateful**  | `StatefulRoleSyncer`  | • 唯一稳定标识  <br>• 槽位固定  <br>• 顺序更新 | KV Cache 有状态服务 |
| **Stateless** | `StatelessRoleSyncer` | • 完全对等  <br>• 随机扩缩容  <br>• 池化管理  | 无状态推理服务        |


示例：
roleset是一组推理协作的集合，如下图2p4d。replicas对应roleset
```
StormService (1 个)
└── RoleSet (N 个副本，由 spec.replicas 控制)
    ├── Prefill 角色
    │   ├── Pod-0
    │   └── Pod-1
    └── Decode 角色
        ├── Pod-0
        ├── Pod-1
        ├── Pod-2
        └── Pod-3
```