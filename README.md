# G4 NV 量子辅助表征（服务线） · 千界花园


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-nv-char/commits/main) · **千界花园 G4 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

**验证 NV 色心测量能否可靠用于 G2/G3 器件**，并交付可复现的测量规程；不是「量子成像成功」的标题，而是误差预算先行。

**规范文档**：[`docs/立项说明书.md`](docs/立项说明书.md)、[`docs/专利立项论文.md`](docs/专利立项论文.md)、[`docs/结项报告.md`](docs/结项报告.md)。模板：`templates/`；纪律：`docs/数据纪律.md`；复用：`docs/复用矩阵.md`；台账：`ledger/ledger.csv`。

> `patents/` 下的专利说明书草案为**公开模板**（供任何人申请专利参考），本账号不申请专利、不持有相关权益。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | G4 NV 量子辅助表征：校准线→正向模型→伪影分离→不可测清单；为 G2/G3 提供测量服务 |
| 所属体系 | 千界花园 G4 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 17 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `garden-nv-char/` `ledger/` `patents/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `garden-nv-char/` | 工具子目录：`nv_forward.py`（毕奥-萨伐尔正向模型 + 双峰解耦） |
| `docs/` | 立项说明书、结项报告、专利立项论文、外协任务书 |
| `templates/` | 预注册模板、阶段门评审表 |
| `patents/` | 发明专利说明书草案 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |

## 复现命令

```bash
# 语法与台账自检（与 CI 一致）
python3 -m compileall -q .

# 不给输入文件时只打印公式与相图参数（不伪造数据）
python3 garden-nv-char/tools/nv_forward.py
```

**未在本机验证**：
- `--dual-csv` 需要实测的双峰频率 CSV（列 `x,f_plus,f_minus`），本机无该数据，**未验证**。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-vo2](https://github.com/YIMENGLAOSHI/garden-vo2) | 表征对象 |
| [garden-memristor](https://github.com/YIMENGLAOSHI/garden-memristor) | 表征对象 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
