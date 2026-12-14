# EasiCoin 分析大师下载 — MountAlpha 阿尔法峰比特币自动交易软件

面向 EasiCoin USDT 永续合约的 Windows 中文比特币自动交易软件。支持比特币（BTC）和以太坊（ETH），提供模拟账户、独立的实盘控制、持仓与订单记录、加密客服、公告和文件接收。

## [比特币、以太坊、BNB 和 DOGE 四币策略回测](https://hkv-ink.github.io/bitcoin-trading-bot-okx/bitcoin-ethereum-strategy-backtest/)

近六年 · 3 倍杠杆 · 2020 年 10 月 9 日至 2026 年 8 月 31 日（世界协调时间）

| 币种 | 累计收益率 | 复合年化收益率 | 最大回撤 |
| :--- | ---: | ---: | ---: |
| BTC | +3,199.05% | 80.96% | 45.46% |
| ETH | +7,932.90% | 110.45% | 51.45% |
| BNB | +3,747.91% | 85.75% | 47.78% |
| DOGE | +9,743.23% | 117.83% | 50.31% |
| 四币组合 | +6,155.77% | 101.71% | 30.71% |

每币初始 1,000 USDT，四币合计从 4,000 增至 250,230.81 USDT。各账户保证金独立，期间不再平衡。四币数据用于策略研究，本版软件支持 BTC 和 ETH。

以上为历史模拟，已扣交易手续费，未计资金费、额外滑点、市场冲击和强平。回测结果不代表实盘收益。

**分析大师能交易狗狗币、柴犬币或 PEPE 吗？** 目前只支持 BTC 和 ETH。 [查看 20 个币种的支持范围与回测对照](https://hkv-ink.github.io/bitcoin-trading-bot-okx/crypto-trading-bot-coin-support/)

**[使用前先读：策略如何盈利，什么时候容易亏损？](https://hkv-ink.github.io/bitcoin-trading-bot-okx/trend-following-strategy/)**

策略跟随上涨或下跌趋势，方向不利时用止损限制损失，走势延续时用移动止盈保留获利空间。价格反复掉头时可能连续止损。 BTC 和 ETH 在这段回测中的胜率分别为 44.42% 和 43.08%，最长分别连续亏损 9 笔和 7 笔。最大回撤从账户高点计算，个人盈亏取决于入场时间。

[策略收益与回撤说明](https://hkv-ink.github.io/bitcoin-trading-bot-okx/crypto-strategy-returns-drawdown/) · [电脑版模拟交易与软件选择指南](https://hkv-ink.github.io/bitcoin-trading-bot-okx/windows-crypto-paper-trading/)

## 下载 Windows 安装包

[下载 MountAlpha-EasiCoin-Setup.exe](https://github.com/hkv-ink/bitcoin-trading-bot-easicoin/releases/latest/download/MountAlpha-EasiCoin-Setup.exe) · [版本说明和 SHA-256 校验](https://github.com/hkv-ink/bitcoin-trading-bot-easicoin/releases/latest) · [中文安装说明](https://hkv-ink.github.io/bitcoin-trading-bot-okx/easicoin/)

需要 64 位 Windows。安装后从桌面「分析大师」进入，建议先使用模拟；模拟不需要交易所 API 或实盘授权。实盘需要有效设备授权、自己的 EasiCoin API 和手动启动。

已有分析大师文件传输版的用户，请在安全维护时段退出客户端及后台，再覆盖升级。**不要先卸载**：升级保留 API 设置、账本、授权和客服记录；卸载会清理运行和账户数据。安装器不会下单、平仓或撤单。

安装前可在 PowerShell 执行 `Get-FileHash -Algorithm SHA256 .\MountAlpha-EasiCoin-Setup.exe`，与发行页中的 `SHA256SUMS.txt` 对比。不要向他人发送 API 密钥、授权数据或整个已安装目录。

## EasiCoin 合约自动交易与模拟账户

分析大师适用于 Windows 64 位电脑，面向比特币、以太坊的 USDT 永续合约，不支持现货交易，也不是数字货币钱包。模拟账户与实盘控制相互独立；首次使用建议先了解模拟环境和安装说明。交易所账户与设备授权的要求仍以当前版本为准。使用前请确认所在地允许相关交易和软件用途。

## 其他交易所版本

[Binance 英文版](https://github.com/hkv-ink/bitcoin-trading-bot-binance) · [OKX 欧易中文版](https://github.com/hkv-ink/bitcoin-trading-bot-okx)。三版的交易所接口、账户设置及授权相互独立。

MountAlpha 是独立第三方软件，并非 EasiCoin 官方产品。杠杆交易可能造成重大损失，模拟和历史结果不代表未来收益。缺价、断网或退出程序时，不保证本地保护继续执行。

客户端使用的开源客服组件对应源码和许可证见[附带源码包](https://github.com/hkv-ink/bitcoin-trading-bot-easicoin/releases/latest/download/MountAlpha-EasiCoin-Support-Source.zip)；不包含私有策略源码或后台工作台。
