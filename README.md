# IndexCompute

一个用于 A 股指数估值回测的 Java 小工具：读取指数的 PE-TTM（滚动市盈率）历史数据，按简单的「波峰波谷」策略模拟买卖点，观察基于估值做波段择时的效果。

> 这是一个个人实验性质的项目，用于学习和验证想法，不构成任何投资建议。

## 功能

- 递归读取指定目录下的所有 CSV 文件，逐行映射为指数数据对象
- 维护 125 个交易日（约半年）的滚动窗口，跟踪区间内的 PE-TTM 高点
- 识别估值趋势的上升 / 下降，在谷底回升并接近前期高点时模拟买入，在冲高回落时模拟卖出
- 输出每笔模拟交易的买入日期、卖出日期和点位差

## 数据字段

每条记录（对应 `IndexModel`）包含：

| 字段 | 含义 |
| --- | --- |
| `time` | 日期时间 |
| `closingLevel` | 收盘点位 |
| `marketValue` | 总市值 |
| `marketValueOfCirculation` | 流通市值 |
| `peTtmWeightAvg` | PE-TTM 加权平均值 |
| `peTtmQuantileWeightAvg` | PE-TTM 分位点（加权平均） |
| `peTtmDangerWeightAvg` | PE-TTM 危险值（加权平均） |
| `peTtmMedianWeightAvg` | PE-TTM 中位值（加权平均） |
| `peTtmOpportunityWeightAvg` | PE-TTM 机会值（加权平均） |

## 回测策略

核心逻辑在 `CsvReader.readWithCsvBeanReader`：

1. 用长度为 125 的队列维护半年窗口，窗口内的 PE-TTM 最大值作为「前期高峰」`feng`。
2. 下跌转为上涨、且当前值回升到接近前期高峰（误差 0.5 以内）时，视为买入信号。
3. 持有期间，若估值无法继续突破高峰并连续回落，视为卖出信号。
4. 打印买入时间、卖出时间和两点之间的 PE-TTM 差值（即代码中的「收入」）。

## 项目结构

```
src/main/java/com/zuul/
├── Main.java                      # 程序入口
├── model/IndexModel.java          # 指数数据模型
├── reader/CsvReader.java          # CSV 读取与回测策略（核心逻辑）
└── programme/Programme1For50.java # 预留：针对上证 50 的策略（当前为空）
```

## 运行

项目基于 Java 8 + Maven，依赖通过 `pom.xml` 管理（super-csv、Jackson、Fastjson、Lombok、Joda-Time）。

1. 将指数 PE-TTM 历史数据整理为 CSV，列顺序与上文「数据字段」一致。
2. 修改 `Main.java` 中的路径，指向 CSV 所在的目录（当前为作者本地路径 `E:\神秘の地\股票\指数\PE_TTM指数3年数据`）。
3. 编译并运行：

```bash
mvn compile
mvn exec:java -Dexec.mainClass=com.zuul.Main
```

也可直接用 IDE 导入为 Maven 项目后运行 `Main.main`。
