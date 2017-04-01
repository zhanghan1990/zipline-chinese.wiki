# zipline A 股文档
## 开始写策略

### 先写一个简单而完整的策略

```
import pandas as pd
from zipline import TradingAlgorithm
from zipline.api import order, sid,get_datetime
from zipline.data.loader import load_data
from zipline.api import order_target, record, symbol, history, add_history,symbol,set_commission,order_percent,set_long_only,get_open_orders
from zipline.finance.commission import OrderCost
from pylab import *
mpl.rcParams['font.sans-serif'] = ['SimHei']
mpl.rcParams['axes.unicode_minus'] = False

# 加载数据
input_data = load_data(
    stockList=['002057'],
    start="2000-11-04",
    end="2016-01-16"
)
# 处理分析结果函数
def analyze(context=None, results=None):
    import matplotlib.pyplot as plt
    ax1 = plt.subplot(211)
    results.algorithm_period_return.plot(ax=ax1,color='blue',legend=u'策略收益')
    ax1.set_ylabel(u'收益')
    results.benchmark_period_return.plot(ax=ax1,color='red',legend=u'基准收益')
    plt.gcf().set_size_inches(18, 8)
    plt.show()


#初始化函数
def initialize(context):
    context.has_ordered = False
    set_commission(OrderCost(open_tax=0,close_tax=0.001,open_commission=0.0003,close_commission=0.0003,close_today_commission=0,min_commission=5))
    set_long_only()

＃处理函数
def handle_data(context, data):
    if not context.has_ordered:
        for stock in data:
            closeprice=history(5,'1d','close')
            if closeprice[sid(stock)][1]>closeprice[sid(stock)][2] and closeprice[sid(stock)][2]>closeprice[sid(stock)][3]:
                order(stock, 300)
            elif closeprice[sid(stock)][1]<closeprice[sid(stock)][2] and closeprice[sid(stock)][2]<closeprice[sid(stock)][3]: 
                order(stock, -300)

algo = TradingAlgorithm(initialize=initialize, handle_data=handle_data,capital_base=10000)
results = algo.run(input_data)
analyze(results=results)
```

用户需要实现的几个函数：
- load_data(stockList,start,end)
```
input_data = load_data(
    stockList=['002057'],
    start="2000-11-04",
    end="2016-01-16"
)
````
stockList 为股票池，类型为List，start是回测起始时间，end是回测结束时间, 其中几个特殊的stockList列表：

+ 'hz300'：沪深300
+ 'zz500': 中证500
+ 'sz50': 上证50
+ 'all': 所有股票



- initialize(context),策略初始化函数，可以初始化一些变量，滑点和手续费模型需要在本函数中设置

- handle_data(context, data) 为策略执行函数，当前系统只支持日级别测试，因此本函数每天执行一次，执行时间为开盘时间,context为策略上下文，在context中可以定义