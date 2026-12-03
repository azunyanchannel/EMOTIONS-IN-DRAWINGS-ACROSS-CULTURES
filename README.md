# EMOTIONS-IN-DRAWINGS-ACROSS-CULTURES

本仓库记录学术论文 **Communicating Emotion Through Drawings Across Cultures**（Fang et al., 2026）从英文原文提取、英译中与审校排版、到制作组会汇报 PPT 的完整工作流程与产物。

---

## 仓库文件结构

| 文件 / 目录 | 说明 |
| --- | --- |
| `2026-fang-emotion-drawing-culture.pdf` | 英文原论文 PDF（共 52 页） |
| `2026-fang-emotion-drawing-culture.md` | 从英文原档逐词提取、保留原文全部内容的 Markdown 文档 |
| `2026-fang-emotion-drawing-culture_zh.md` | 中文完整翻译初版（Markdown） |
| `2026-fang-emotion-drawing-culture_zh.pdf` | 中文翻译初版导出的 PDF |
| `2026-fang-emotion-drawing-culture_zh_revised.md` | 核对英文原档后形成的中文修订版（Markdown） |
| `2026-fang-emotion-drawing-culture_zh_revised.pdf` | 中文修订版导出的 PDF（组会阅读主文档） |
| `xx组会presentation.pptx` | 组会汇报 PPT（共 23 页） |
| `.ppt_assets/` | 从英文原档提取的原始图表素材（`figure1_original.png`–`figure3_original.png`、`table1_original.png`–`table4_original.png`） |

---

## 全流程记录：从英译中到制作 PPT

### 1. 中文初译与排版（`*_zh.md` / `*_zh.pdf`）
- 基于英文原论文 `2026-fang-emotion-drawing-culture.pdf`，完成全文（基本信息、摘要、引言、六项研究方法与结果、总讨论、局限性与致谢/参考文献）的中文翻译，整理为 `2026-fang-emotion-drawing-culture_zh.md`。
- 将中文 Markdown 渲染并导出为便于阅读的 PDF 文档 `2026-fang-emotion-drawing-culture_zh.pdf`。

### 2. 英文原档逐词提取与对照核验（`2026-fang-emotion-drawing-culture.md`）
- 使用 macOS `PDFKit` 提取英文原论文全部 52 页文本及版面坐标/字体属性，去除分页页眉（`EMOTIONS IN DRAWINGS ACROSS CULTURES <页码>`），将跨行与跨页断行还原为完整段落、APA 多级标题、Markdown 表格（Table 1–4）、图注（Figure 1–3）、References 与 Notes。
- 通过脚本与 PDF 原始提取文本进行逐词比对，确保 `2026-fang-emotion-drawing-culture.md` 与英文原档在用词、数值和标点上完全一致，作为后续校对与引用的基准文本。

### 3. 中文修订与终版 PDF（`*_zh_revised.md` / `*_zh_revised.pdf`）
- 对照英文原档逐段审校中文译文，统一术语（如 **emotion-dialect account / 情绪方言假说**、**historical-heterogeneity account / 历史异质性假说**、**ingroup advantage / 内群体优势** 等）并补充/核对统计细节，形成 `2026-fang-emotion-drawing-culture_zh_revised.md` 与 `2026-fang-emotion-drawing-culture_zh_revised.pdf`。

### 4. 图表素材提取与组会 PPT 制作（`xx组会presentation.pptx`）
- 从英文原论文中截取并保存 7 张原始图表至 `.ppt_assets/`（Figure 1–3 与 Table 1–4）。
- 围绕“问题提出 → 理论对比 → 研究设计与样本 → Study 1 产出特征 → Study 2 本土与跨文化识别 → Study 3 印度第三方检验 → 特征与识别相关性 → 理论对照、局限性与应用启示”的主线，制作共 23 页的中文组会汇报 `xx组会presentation.pptx`：
  - **Slide 1–4**：论文标题、关键词、研究问题与两大理论假说对比
  - **Slide 5–6**：六项研究的“生成—识别”总体设计与 2,086 幅画作样本规模
  - **Slide 7–10**：Study 1a & 1b 绘画任务、Figure 1 原始示例与三项视觉特征组间差异（含 Figure 2）
  - **Slide 11–14**：Study 2a & 2b 加拿大与中国观者识别结果及文化匹配交互效应（含 Figure 3）
  - **Slide 15–17**：Study 3a & 3b 印度观者第三方检验与特征—识别探索性相关分析
  - **Slide 18–23**：总体结论、假说对照、颜文字文化线索延伸、研究局限性（Table 4）与应用启示
