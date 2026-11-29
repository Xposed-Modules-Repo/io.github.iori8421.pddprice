### 历史订单比价---------支持淘宝 + 拼多多双平台    


### 模块设计思路
把淘宝 / 拼多多的历史订单采成本地库，然后在任意商品页点悬浮球，直接列出「这件商品我以前买过几次、每次实付多少」。

### 功能
***建库***：悬浮球 → 建库，选开始/结束年月后自动跳订单页、自动手势翻页到底，采「商品 / 下单时间 / 实付金额 / 购买选项 / 订单号」，生成 PDD_ / TB_ 库文件  
***采集规则***：只采付过款的单；待付款、交易关闭、已取消不入库；闪购/外卖等无商品 ID 的单不入库，结束时提示「已剔除闪购 N 条（M 单）」  
***比价***：商品 ID 精确命中 + 标题 2-gram 模糊兜底，跨平台一起比；面板可改商品名、可拖「模糊匹配度」0~100%（默认 50%）；统计行给出购买次数、最低/最高实付、各平台条数  
***购买详情***：比价列表点一行 → 来源 / 购买时间 / 实际支付 / 购买选项 / 订单号  
***查库***：按名称、年月（2025-11）、序号（#3）搜索，可按来源筛（全部/拼多多/淘宝，带条数）  
***记录详情***：序号 / 来源 / 时间 / 实付 / 选项 / 订单号 / 商品 ID  
***库文件管理***：分平台设「当前库」、勾选合并成 MIX_ 库、删除  
***导出 Excel***：/sdcard/Download/PDD<时间戳>_历史订单.xlsx（序号/名称/时间/实付/数量/订单号）  

### 数据与隐私
全部本地：库文件放 /sdcard/Download/PDDPrice/pddlibs/，没有任何上传接口
INTERNET 权限只用于 127.0.0.1 回环（淘宝进程读不到模块进程的库，跨进程通道走本地 socket）
不改商品页、不改价格、不自动下单

### 使用前提
LSPosed（xposedminversion 82），作用域勾选 淘宝 + 拼多多，改完强制停止两个 App 再打开
授予「所有文件访问」权限
Android 8.0+

### 验证环境
Android 17 / HyperOS 2602BRT18C（小米），淘宝与拼多多 2026 年版本

### 界面
<img src="https://github.com/user-attachments/assets/f8194782-5051-4bcf-abae-f41fcb519010" alt="14959d7cff561075399a766ef4da6f40" width="300" />
<img alt="b846a182d4c78dae792b784a7ffe8768" src="https://github.com/user-attachments/assets/38d4d840-baf8-40db-ad73-3cc89a5ef811" width="300" />
<img alt="2249818e7638c83ac4454855f5dfb67b" src="https://github.com/user-attachments/assets/e4996bc6-8ce7-4be7-9dca-33cba7781e97" width="300" />
<img alt="b53843226ee38a98f3f99d901fca2edf" src="https://github.com/user-attachments/assets/e670d78f-726b-4718-86e8-17d46daaa099" width="300" />
<img alt="8062c1c736014bde56723542a7acbc65" src="https://github.com/user-attachments/assets/0095fe94-485a-490a-98d0-cdeb41cbf7e1" width="300" />
