# StateMachine (SMF)

一个按“单据”流转状态的迷你状态机：先用代码声明有哪些状态、哪些状态之间可以流转，之后就能按单据编号查询“能不能流转”并执行流转。

A small state-machine library for document workflows: you declare the states and the allowed transitions once, then check whether a transition is allowed and perform it for a given document.

## 用法

先继承 `StateMachineConfig`，声明一种单据的状态机：

```csharp
class 交易修改申请 : StateMachineConfig
{
    protected override void States()
    {
        this.AddCanbeBeginState("已提交申请");          // 起始状态
        this.AddAutoTransitToCompleteState("审核通过");   // 终结状态
        this.AddAutoTransitToCompleteState("审核拒绝");
        this.AddAutoTransitToCompleteState("取消");
    }

    protected override void Links()
    {
        this.LinkStates("已提交申请", "审核通过");         // 允许的流转
        this.LinkStates("已提交申请", "审核拒绝");
        this.LinkStates("已提交申请", "取消");
    }

    protected override string MachineType() => "交易修改申请";
}
```

然后按单据编号操作：

```csharp
string requestId = Guid.NewGuid().ToString();

bool can = SMF.Get<交易修改申请>(requestId).CanTransitToState("已提交申请");
SMF.Get<交易修改申请>(requestId).TransitToState("已提交申请");
SMF.Get<交易修改申请>(requestId).TransitToState("审核拒绝", () => Console.WriteLine("..."));
```

`TransitToState` 在当前状态不允许流转到目标状态时会抛出 `CannotTransitStateException`；第二个参数是在流转时执行的动作；第三个参数设为 `true` 时，动作会被包进 .NET 的事务范围。

## 状态存在哪里

状态通过 `IStateRepository` 存取，仓库里带了两种实现：

| 实现 | 说明 |
|---|---|
| `InMemoryStateRepositoryImpl` | 存在内存里，程序重启后丢失 |
| `SqlServerStateRepositoryImpl` | 存到 SQL Server |

## 怎么跑

用 Visual Studio 打开 `SMF/SMF.sln`，把 `ConsoleApplication1` 设为启动项目并运行。控制台示例演示了上面“交易修改申请”的流程。

## 目录结构

`SMF/SMF/` 是类库（`StateMachine`、`StateMachineConfig`、`State`、`Repositorys/`、`Exceptions/`），`SMF/ConsoleApplication1/` 是示例程序。

## 注意

- 状态用字符串名字表示，写错不会在编译时发现。
> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：仓库未声明许可证（默认保留所有权利），如需使用请先联系作者。
