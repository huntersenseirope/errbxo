> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# DeltaLab

![DeltaLab](assets/banner.png)

[![Release](https://img.shields.io/github/v/release/Grefer/DeltaLab)](https://github.com/Grefer/DeltaLab/releases/latest)
[![Python](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Tests](https://github.com/Grefer/DeltaLab/actions/workflows/tests.yml/badge.svg)](https://github.com/Grefer/DeltaLab/actions/workflows/tests.yml)
[![Last Commit](https://img.shields.io/github/last-commit/Grefer/DeltaLab)](https://github.com/Grefer/DeltaLab/commits/master)
[![Issues](https://img.shields.io/github/issues/Grefer/DeltaLab)](https://github.com/Grefer/DeltaLab/issues)

> A Python / tkinter backtesting framework for dynamic option delta hedging. It covers a range of exotic options, multiple data sources, intraday rebalancing at several frequencies, and Monte Carlo analysis.

---

## ✨ Features

- **5 option families** — Vanilla, Decumulator, Asian, Airbag, Snowball, with 18 subtypes in total
- **3 data sources** — Monte Carlo simulation / CSV historical data / Wind API. One click generates a CSV market-data template; pick a file and the available price columns are listed straight from its header, so you never have to guess the format from the docs
- **3 hedge trigger modes** — daily close, a fixed time each day, and fixed price intervals (absolute price, relative price, and daily volatility σ, all three convertible against one another at the reference point), plus a global daily-close fallback switch
- **Smart bar granularity** — for real market data, the number of daily bars is derived automatically from the time index and trading session, and Wind request granularity is selected automatically per strategy. Coarsening by hand isn't offered, since it only silently drops intra-bar triggers and makes results look rosier than they are
- **Backtest result pool** — each run is kept on demand, saved locally, and still there after a restart; tick any combination to compare instantly, with a clear note of which variable differs
- **Strategy optimizer** — strictly continuous replay over real CSV / Wind history across five horizons, from recent weeks to several years, ranked by incremental return / incremental signal-to-noise ratio against a fixed daily-close baseline; winning parameters can be written back to the left panel in one click
- **Full visualization** — six-panel hedge chart, volatility analysis, Monte Carlo P&L distribution, structure scan; the daily detail view only displays and exports hedge trigger records
- **Real market data scaling** — in CSV / Wind mode, strikes, barrier prices, and payout amounts are scaled proportionally using the first day's price as the anchor, keeping the structure's relative consistency

## 🗺️ Workflow overview

![DeltaLab 工作流](assets/workflow.png)

## 🚀 Quick start

### Requirements

- **Python 3.10+** (it uses `match/case` and PEP 604 union syntax); 3.11 or newer is recommended
- The Wind data source is an optional dependency: it needs the Wind terminal plus the Python plugin (`WindPy`). Simulation and CSV modes don't require Wind

### Install and launch

```bash
pip install -r requirements.txt
```

```bash
python gui_app.py
```

The window defaults to 1600×1000 with a minimum of 1200×720, and the window icon under [assets/](assets/) loads automatically at startup.

### Your first backtest

1. **期权类型** → choose `香草期权 (Vanilla)`
2. **期权参数** → keep the defaults (ATM Call, 22 days, σ=0.18)
3. **回测设置** → set the data source to `模拟` and change the simulation path count to `500`
4. Click **▶ 运行回测**; results show up in the tabs on the right, such as `📋 回测摘要`
5. Click **＋ 保留当前结果到对比**, change the hedging strategy, run again, and keep that result too
6. Open **🆚 结果对比** and tick both snapshots to compare curves and metrics side by side

Expected results for each step are in [usage docs §5](docs/GUI_USAGE.md#5-一次完整回测的操作流程).

### 📦 Download a prebuilt release

Windows and macOS (Apple Silicon) users can download a no-install package straight from [Releases](https://github.com/Grefer/DeltaLab/releases) — no Python environment needed:

- `DeltaLab-vX.Y.Z-windows-x86_64.zip` — unzip, then double-click `DeltaLab.exe`
- `DeltaLab-vX.Y.Z-macos-arm64.zip` — Apple Silicon (M series)

> If macOS says "unidentified developer" on first launch, go to `访达 → 应用程序` and **right-click → Open**, or allow it under `系统设置 → 隐私与安全性`.
>
> Intel Mac users should run from source (see "Install and launch" above).
>
> Release packages produced by CI don't bundle WindPy (GitHub runners have no Wind terminal). Instead they **auto-discover a local Wind installation at runtime**: as long as the machine has the Wind financial terminal installed with its Python interface configured, selecting the Wind data source connects directly. If Wind lives in a non-standard location, point the `DELTALAB_WIND_DIR` environment variable at the directory containing `WindPy.py`. See [usage docs §1.3](docs/GUI_USAGE.md#13-可选依赖) for details.

## 📊 Supported option types

Click **📊 绘制结构图** to see an option's structure description and Greeks scan curves.

| Family | Subtypes | Pricing |
|---|---|---|
| 香草期权 (Vanilla) | 1 (European) | Closed-form Black-Scholes |
| 累计期权 (Decumulator) | 13 (two families: knock-out termination / zeroing / enhanced + circuit-breaker protection / circuit-breaker payout) | Monte Carlo |
| 亚式期权 (Asian) | 2 (Asian, enhanced Asian) | Monte Carlo |
| 气囊期权 (Airbag) | 1 (Airbag) | Monte Carlo |
| 雪球期权 (Snowball) | 1 (Snowball / reverse Snowball) | Monte Carlo |

The complete list of subtypes, along with their parameters and payoff formulas, is in [usage docs §4.1–4.2](docs/GUI_USAGE.md#41-期权类型).

## 🧭 Three ways to use it

| Page | Question it answers | Docs |
|---|---|---|
| Single backtest | What does this set of parameters produce | [§4](docs/GUI_USAGE.md#4-参数详解) · [§6.1–6.6](docs/GUI_USAGE.md#6-结果解读) |
| `🆚 结果对比` | Which variable differs between the results I have | [§6.7](docs/GUI_USAGE.md#67-回测结果对比) |
| `🎯 策略优选` | Which trigger mode pays off more on real history | [§6.8](docs/GUI_USAGE.md#68-策略优选) |

The last two follow different methodologies, so their results are never mixed: result comparison only reads completed snapshots and has no fixed baseline, while the strategy optimizer really re-runs the backtests, always against the daily-close C2C baseline.

## 📁 Project structure

```
DeltaLab/
├── gui_app.py              # GUI 入口 + 兼容 re-export (tkinter + matplotlib)
├── deltalab_ui/            # 界面层，按功能域拆分 (主题 / 表单 / 各结果页 / 落盘)
├── history_selection.py    # 策略优选纯逻辑 (候选空间 / 校验 / 排名与图表模型)
├── history_store.py        # 策略优选结果包的落盘存取
├── backtest_pool_store.py  # 回测结果池的落盘存取
├── history_bar_cache.py    # 分段 bar 级明细的内容寻址缓存
├── pricing/                # 核心定价与回测引擎 (期权类 / MC / HedgeBacktest / 择优)
├── tests/                  # pytest 用例 (需要真实窗口的带 gui marker)
├── data/                   # 交易日历、行情缓存与结果包 (运行时生成)
├── assets/                 # 图标 / banner / 工作流示意图
├── tools/                  # 资源生成与数据探针脚本
└── docs/GUI_USAGE.md       # 完整使用与口径文档
```

`data/` 下具体写了哪些东西、哪些能随便删，见 [使用文档 §1.6](docs/GUI_USAGE.md#16-数据与结果落在哪里)；`pricing/` 各文件的职责见使用文档末尾的「相关源码」。

`deltalab_ui/` 的拆分有两条硬规则：**依赖方向单向**（`gui_app` → `deltalab_ui`，包内模块一律不 import `gui_app`），**包级不做 re-export**（`__init__` 保持空壳，避免 `theme` 的 import 期副作用在意想不到的时机触发）。`gui_app.py` 保留为兼容入口，外部与测试继续写 `gui_app.XXX` 即可。

## 🔧 技术栈

**Python 3.10+** · **tkinter + ttk** (GUI) · **matplotlib** (图表) · **numpy / scipy** (定价) · **pandas / pyarrow** (数据) · **WindPy** (实时行情, 可选) · **ThreadPoolExecutor** (多路径 MC)

## 🧪 测试

```bash
pytest -m "not gui" -q
```

裸跑 `pytest` 即可跑全量。带 `gui` marker 的用例会构造真实 `tk.Tk` 根窗口，拿不到窗口服务器时 Tk 是整进程 abort 而非抛异常，因此无显示环境要用 `-m "not gui"` 排除，Linux 下用 `xvfb-run -a` 补跑那一批。CI 在 ubuntu × Python 3.10 / 3.13 上跑全量，见 [tests.yml](.github/workflows/tests.yml) 与 [使用文档 §1.7](docs/GUI_USAGE.md#17-跑测试)。

## 📖 详细文档

README 只讲这个工具是什么、怎么装、怎么跑起来。**每个参数的含义、单位、默认值，各页面的计算口径与取舍，以及常见报错的成因**，都在使用文档里：

👉 [**docs/GUI_USAGE.md**](docs/GUI_USAGE.md)

每个版本改了什么、有没有需要迁移的东西，见 [**CHANGELOG.md**](CHANGELOG.md)。

## 💬 反馈与贡献

发现 bug、想提需求或想贡献代码，欢迎开 [GitHub Issue](https://github.com/Grefer/DeltaLab/issues) 或直接提 PR。

## 📄 License

[MIT License](LICENSE) © Grefer


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
