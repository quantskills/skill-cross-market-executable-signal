<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E5%9B%9B%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=Duzey&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院四期（2026年11月）** · 编号 `LSY04-Q12` · 作者：**Duzey**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# 跨市场时间对齐研究

纽约原油昨晚涨了，研究上海原油时，能不能把这条信息用在今天的决策里？得先知道那份数据什么时候发布、什么时候能拿到。事后下载的历史表能看到完整价格，但如果当时还没公布，就不能把它算进那次决策。

这个工具把外盘信息、汇率和国内每次决策的时间对起来，比较只看国内行情和加上外盘信息的差别。每次决策用到了哪条信息，报告里都可以回查。它用来做历史研究，不连交易账户，也不下单。

## 第一次用，先跑一个示例

在 GitHub 点 **Code → Download ZIP**，解压后在能看到 `start.py` 的文件夹里打开 PowerShell。准备好 Python 3.11 或更新版本，然后依次运行下面三行。安装依赖通常需要联网，跑示例不用账号或密钥。

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python start.py --demo --output outputs/first-demo
```

用 macOS 或 Linux 时，把 `.venv\Scripts\python` 换成 `.venv/bin/python`。也可以运行 `.venv\Scripts\python start.py` 打开中文菜单，选 `2` 跑示例。重复运行时换一个新的输出目录。

## 晚一次决策才收到消息，还有用吗？

1. 打开 `outputs/first-demo/使用结果.md`。在 `1 倍` 费用下，「时间对齐模型」加入了外盘信息，累计收益是 1.07%；「国内滞后基线（同覆盖）」只用国内数据、看的是同一批决策时段，累计收益是 0.27%。
2. 再看同费用的「额外滞后一窗口」。它假设消息晚一次决策才到，累计收益变成 0.27%，示例里的差距消失了。这些是构造数据，用来练习判断结果有多依赖消息到达的时间。
3. 想追查某次决策，打开 `signals.csv`。用 `decision_at` 找到那次决策，`used_event_id` 告诉你用的是哪条消息，`used_external_available_at` 记录那条消息何时可用。时间如果只是估算的，先写明假设，再尝试加长延迟，看结论会不会变。

## 换成自己的行情

1. 复制 [`templates/input/`](templates/input/) 到 `我的输入`，保留表头，填入国内行情、外盘、汇率和研究设置。[填表说明](references/prepare-inputs.md)逐列解释怎么填、数据到哪里找；也可以打开[填好的演示](examples/synthetic/)对照。
2. 先检查缺项。少了哪份文件、哪一列，或哪行必填值为空，终端会直接指出。这一步不需要装第三方依赖，也不会生成报告。

```powershell
python start.py --check-input --input-dir "我的输入"
```

3. 补齐后，先用中文菜单选 `4`，或运行下面这行预览覆盖。打开 `覆盖预览.md` 看训练期和检验期各有多少决策能同时匹配外盘与汇率。用 `覆盖缺口.csv` 查具体日期和缺哪一项。

```powershell
.venv\Scripts\python start.py --preview-coverage --input-dir "我的输入" --output "outputs/覆盖预览"
```

4. 确认覆盖后，用中文菜单选 `3`，或另选一个输出目录运行正式分析。缺少历史发布时间时，只能在写明延迟假设后做研究，不把行情日期当成可用时间。

```powershell
.venv\Scripts\python start.py --run --input-dir "我的输入" --output "outputs/我的结果"
```

## 文件放在哪

日常从 [`start.py`](start.py) 进。手头已有平台导出数据时，先看[怎么转换](references/platform-inputs.md)。需要核对时间和费用的精确口径时，翻[数据协议](references/data-contract.md)。

[详细入门](references/getting-started.md) · [实际研究记录](references/validation-20261104.md) · [来源核对](references/evidence-status-20261105.md) · [软件复验记录](references/validation-20261105.md)

## 风险边界、社区声明与开源协议

- **数据来源**：Authorized foreign market events, FX series, and domestic tradable session bars provided by the caller (synthetic test fixtures included in `examples/synthetic/`).
- **核心假设**：Availability timestamps accurately reflect when overseas prices and FX rates become observable prior to domestic order placement.
- **关键参数**：Lag cutoffs, FX matching tolerances, domestic session calendars, transaction cost rates, and OOS split boundaries.
- **适用限制**：Historical research tool only; does not connect to live broker feeds, estimate real-time order-book queue priority, or trade overnight gaps.
- **风险边界**：Cross-market relationships break down during holiday closures, limit-locked sessions, or FX regime shifts; positive backtests do not ensure live fillability.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **Duzey** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
