# Chipyard一个简单的外设实例

在这个项目当中，我们自定义一个TileLink MMIO(Memory-Mapped I/O)加速器，加速器功能是求出输入的 $N \le 128$（且 $N$ 为 2 的幂）个 32 位无符号整数的平均值。加速器地址定义在 `0x4000`，空间 4KB。

## 系统设计

- MMIO寄存器表

| 偏移 | 名称 | 读写 | 说明 |
| --- | --- | --- | --- |
| 0x00 | STATUS | R | [0]=output_valid, [1]=input_ready, [2]=busy |
| 0x04 | DATA | W | 写入下一个32位向量元素 (带反压)|
| 0x08 | START | W | 写1触发计算完成，进入`s_done` |
| 0x0C | RESULT | R | 读取均值结果，同时触发内部清零复位 |

- 接口

数字电路当中为了保证数据不丢失，传输使用了`Decoupled`这个接口类型，包含了valid和ready信号。

其中valid信号是发送端说明当前的接口上数据已经准备好，ready信号是可以接收数据，如果不能接收数据则ready为0，发送端要保持之前的信号状态。

| 逻辑通道 | 物理接口 |
| :--- | :--- |
| `0x00` Status | busy(1-bit)<br>input_ready(1-bit)<br>output_valid(1-bit) | 
| `0x04` Data | input_bits(32-bit)<br>input_valid(1-bit)<br>input_ready(1-bit) |
| `0x08` START | start(1-bit) |
| `0x0C` Result | output_bits(32-bit)<br>output_valid(1-bit)<br>output_ready(1-bit) | 

- FSM状态

在`s_idle`状态下，每次进入一个数字就会更新累加器，输入过程就是累加计算的过程。

当前的设计当中，我们要求向量长度$N$是2的幂，不需要多周期的除法器。

因此FSM状态就两个：

- `s_idle`: 接收数据
- `s_done`: 当 `start` 之后进入 `s_done`，软件读走 `RESULT` 自动清零回到 `s_idle`

## 加速器的Chisel编码

如果我们要自定义一个硬件，通常有这么几个步骤。 

1. 通过Chisel定义我们的核心模块。  
2. 将硬件总线封装，将DecoupledIO映射成MMIO寄存器。  
3. 定义外设挂载Trait，并混入DigitalTop。  
4. 定义Config片段(`WithVectorAverager`)，在具体SoC Config中启用该外设。

这里为了方便沿用官方示例，我们通过复制对应目录中的`gcd.scala`作为我们的框架，新建文件`generators/chipyard/src/main/scala/example/VectorAverager.scala`。

### 定义核心模块

[核心逻辑部分代码](#full_core_code)
这里的核心模块就是要完成我们的硬件逻辑。

与verilog、systemverilog不同的是，外部接口不是通过定义作为参数传入的，而是通过具体的[IO类](#io_define)来定义的。

### 硬件总线封装

### 定义外设挂载Trait

### 定义Config片段

### 总结生成流程

实际上的生成流程:
SoC定义包含了某个Config片段->将对应的key从None修改成Config当中定义的Param->Trait实例化->查询key存在实例化对应硬件。

## 定义包含有我们创建外设的SOC系统

## 测试我们的加速器结果

## 总结






## 附录：代码

### 接口定义代码 {#io_define}
```scala
class VectorAveragerIO(val n: Int = 128, val w: Int = 32) extends Bundle {
  val input_ready: Bool = Output(Bool()) // 能接收下一个数
  val input_valid: Bool = Input(Bool()) // 系统发送了下一个数
  val input_bits: UInt = Input(UInt(w.W)) // 当前数字
  val start: Bool = Input(Bool()) // 128数字齐了开始计算
  val output_valid: Bool = Output(Bool()) // 结果有效 在外部扇出两个线
  val output_ready: Bool = Input(Bool()) // 软件来取
  val output_bits: UInt = Output(UInt(w.W)) // 输出数字
  val busy: Bool = Output(Bool())
}
```

注意这里仅有一个`output_valid`，但是我们可以在外部TileLink连线时将其连到不同的部分


### 核心逻辑部分代码 {#full_core_code}

```scala
class VectorAveragerCore(n: Int = 128, w: Int = 32) extends Module {
  require(isPow2(n), "max vector length n must be a power of 2")
  val io: VectorAveragerIO = IO(new VectorAveragerIO(n, w))
  val sumW: Int = w + log2Ceil(n)
  val sum: UInt = RegInit(0.U(sumW.W))
  val count: UInt = RegInit(0.U(log2Ceil(n + 1).W))
  val shift: UInt = PriorityEncoder(count)

  val s_idle :: s_done :: Nil = Enum(2)
  val state: UInt = RegInit(s_idle)

  io.input_ready := (state === s_idle) && (count < n.U)
  io.output_valid := state === s_done
  io.output_bits := (sum >> shift)(w - 1, 0)
  io.busy := (state =/= s_idle)

  switch(state) {
    is(s_idle) {
      when(io.input_valid && io.input_ready) {
        sum := sum + io.input_bits
        count := count + 1.U
      }
      when(io.start && count =/= 0.U) {   // 不考虑只有一个输入的边界条件
        state := s_done
      }
    }
    is(s_done) {
      when(io.output_ready) {
        sum := 0.U
        count := 0.U
        state := s_idle
      }
    }
  }
}
```
