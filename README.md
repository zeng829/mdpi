# Atmosphere 清单修订与核查

当前采用 `Atmosphere_Submission_Revised.docx` 及同名 PDF。在浮点精度修正版基础上，已按要求明确 CF、CM 和 r，补充 Table 4 附近的 FAR 公式、舍入规则、主集成与稳定性实验的种子关系，以及 Fig.7 非主定义独立拟合和阈值选择流程。Fig.6(c) 图题已改为 “Average precision (AP)”。文字修订可运行 `src/submission_text_revision.py`，其输入为上一版精度修正 Word，Fig.6 由 `src/restore_original_figures.py` 的 `figure6()` 导出。

精度修正详见[浮点精度修正说明](浮点精度修正说明.md)。已修正 CSV 默认解析导致的阈值等值样本丢失，重新生成 bootstrap 并同步 Table 3。`full/final/test_predictions.csv` 与原始主预测逐字节一致，所有概率 CSV 读取须使用 `float_precision='round_trip'`。下列早期交付说明保留供追溯。

**当前交付为完整重建版本。** 请先看[完成报告](完成报告.md)，采用`Atmosphere_Full_Revised.docx`和同名PDF，以及`full/`下的结果。已完成完整ERA5重提取、204项实验、8年滚动验证、逐样本来源追溯及Word13页检查。下文保留第一轮核查说明，仅作历史记录；其中“未完成”状态已由完成报告更新。

提交前逐项一致性状态见[一致性复核](一致性复核.md)。图3已补十等宽箱计数；正文和表格阈值指标由同一CSV生成；参考文献已区分中英文刊。复现ZIP仅为本地交付，尚未上传/关联投稿系统或公共仓库，不能把本地完成当成已完成投稿材料挂载。

完整版本复跑顺序：`src/full_rebuild.py` → `src/revised_training.py --full` → `src/full_suite.py` → `src/full_postprocess.py` → `src/verify_full.py` → `src/export_all_samples.py`。正文用随Codex提供的Python运行`src/build_full_manuscript.py`；`src/render_word.vbs`用于本机32位Word导出PDF。当前环境需要在沙盒外调用Word文档接口，普通沙盒调用失败不代表Word未安装。

原始项目：`../ri_causal_discovery`。本目录保留旧实验复算与新实验两个独立结果集，未覆盖原始代码、数据、论文。

- [逐项核查报告](核查报告.md)：结论、证据、限制和剩余事项。
- `Atmosphere_Audited.docx`：基于桌面原稿的核查副本；主文保留旧实验并修正已证实错误，附录明确列出新实验。
- `results/`：旧冻结预测复算、时间匹配、目标重建、固定阈值风暴 bootstrap。
- `rerun/`：改变训练设置后的独立 24 h 实验；包含模型权重、预处理器、校准器、校准/测试原始和校准概率。
- `figures/`：分别由旧/新冻结预测生成的 ROC、PR、可靠性及阈值成本图。
- `source_original/`：关键源代码和两个输入 Word 的快照。

## 运行

本机实验环境为 `C:\Users\123\anaconda3\python.exe`，Python 3.9.13、scikit-learn 1.0.2、PyTorch 2.7.1+cu118，CUDA 可用。不要用 PATH 中的 Python 3.8 环境。

```powershell
& 'C:\Users\123\anaconda3\python.exe' -u atmosphere_revision_20261219\src\audit.py
& 'C:\Users\123\anaconda3\python.exe' atmosphere_revision_20261219\src\test_revision.py
& 'C:\Users\123\anaconda3\python.exe' -u atmosphere_revision_20261219\src\revised_training.py
& 'C:\Users\123\anaconda3\python.exe' -u atmosphere_revision_20261219\src\finalize.py
```

按上述顺序执行，必须先完成源文件时间核查再训练。`audit.py --times-only` 只重算样本/指标/时间和来源清单，复用已经保存的 bootstrap/可靠性数据。`revised_training.py --evaluate-only` 从已训练权重重新计算概率，仍会更新本目录内相应输出。

新实验使用 2000–2017 拟合、2018–2019 MLP 早停、2020–2022 校准及阈值选择、2023–2025 测试；所有基线也在 2000–2017 拟合。保留原超参数及五个 seed，不按照新测试得分调参。其目的为方法修正敏感性分析，不能替代尚未完成的全源数据重提取及全部稳健性实验重跑。中间缓存特征的历史来源未完全验证。

文稿构建使用随 Codex 提供的 Python 与 python-docx：`src/update_document.py`。本机缺少 LibreOffice，文稿尚未完成逐页渲染核验。
