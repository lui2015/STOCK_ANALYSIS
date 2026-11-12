# STOCK_ANALYSIS_SKILL

输入一只股票的名字或代码，自动生成一份**可视化深度分析 HTML 报告**——包含 10 卡实时快照（含 ROE / EPS TTM）、近五年股价中位数、营收与净利润、近五年 ROE & 每股收益趋势、总股本与市值、近五年 PE/PB/PS 估值曲线（**共 6 张 Canvas 图**）、四派圆桌讨论、操作路线图；可另出 **6 幅内联 SVG** 版上传「股票精灵」平台。

## 目录结构

```
.
├── README.md
└── stock-analysis/                          # Skill 本体，直接放到 ~/.workbuddy/skills/ 下即可使用
    ├── SKILL.md                             # Skill 定义（触发条件、完整步骤含 5b/5c/5d、数据铁律、坑位、验收清单）
    ├── README.md                            # 使用说明
    └── templates/
        └── stock-analysis-template.html     # HTML 报告样式参考（深色主题；仅样式参考，图表数按 SKILL.md 的 6 张来）
```

## 安装

```bash
cp -r stock-analysis ~/.workbuddy/skills/
```

## 使用

```
@skill:stock-analysis 顺丰控股 002352
```

## 报告模块（10 大模块 + 4b 子模块）

头部 → **实时快照（2×5 = 10 卡，含 ROE / EPS TTM）** → 近五年股价中位数 → 近五年营收与净利润（含最新单季拆分）→ **4b 近五年 ROE & EPS 趋势** → 近五年总股本与市值 → 近五年 PE/PB/PS 曲线 → 宏观环境快扫 → 四派圆桌 → 总结（含操作路线图）→ 免责声明

**6 张 Canvas 图**：股价中位数 / 营收净利 / ROE & EPS / 股本市值 / PE-PB-PS 三面板 / 近 10 日走势。平台 SVG 版对应 6 幅内联 SVG，图表数量不能缩水。

## 2026-11-12 更新

- 修正过时结论：`risk` 命令 A 股实测可用；`quote` 不存在，PE 改用 `kline` 最新价 ÷ TTM EPS 反算
- 新增 Step 5d：前复权价还原现金分红、发行股份购买资产不除权、同一控制下企业合并的追溯重述口径断点、`institutionCnt=0` 字段缺失
- 固化用户反馈：快照 10 卡必须含 ROE(TTM) / 每股收益(TTM)；新增「近五年 ROE & EPS 趋势图」为第 6 张 Canvas
- 补齐：银行股财报 schema、财联社 404 兜底、上游 K 线缺口核对、双轴图绘制规范、盘中价冻结、数据铁律 7→11 条、坑位与验收清单

## License

MIT
