## 这是针对案件操作的状态机模型

### 基本概念
- 状态
    - 开始状态：事件发生前的状态
    - 结束状态：事件发生后的状态
- 事件
- 动作：状态转移发生时导致的一系列业务操作。
- 状态转移:代表状态转移的函数
    - (endstate, actions) = f(initstate, event)
    - 也可用四元组来表示(initstate, event, endstate, actions)
    - 表示为在状态initstate下发生事件event时，会跳转到endstate并调用动作actions

案件状态图如下：

![案件状态](https://github.com/marshalljj/state-machine/blob/master/Case%20State%20Machine%20Diagram.jpg)
- 在一次交互中，每个状态都可能是初始状态。
- 初始状态的值取决于db中case的state字段。
- 只支持中有的状态转移。若图中没有的转移（eg.<ditributed,审核通过>应抛`UnsupportedOperationException`）