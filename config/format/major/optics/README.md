# 光电科学与工程学院本科开题材料

适用于本科生文献综述和开题报告。依据光电学院 2023 级[通知 4](http://opt.zju.edu.cn/2026/1202/c72726a3233426/page.htm)附件 1、2 和[通知 5](http://opt.zju.edu.cn/2026/1203/c72726a3233924/page.htm)整理。其他年级请核对当届要求。此配置不定制毕业论文、合订版或研究生文档。

## 启用配置

在根目录 `zjuthesis.tex` 的文档类选项中替换以下字段，其余选项保留。填写自己的年级（只填数字）、专业、学院、姓名、学号、导师和题目。题目用于奇数页页眉。

```latex
Degree        = undergraduate,
MajorFormat   = optics,
Type          = thesis,
Period        = proposal,
TwoSide       = true,
TrueBlankPage = false,
```

沿用仓库的 XeLaTeX、Biber 和字体要求，另用 TeX Live 的 pict2e 绘图和 emptypage 清空补白页。无需安装华文行楷。在项目根目录运行 `latexmk -xelatex zjuthesis.tex`，输出为 `out/zjuthesis.pdf`。在 Overleaf 中选择上述主文件和 XeLaTeX。切换配置后建议清理编译缓存。

## 替换示例

从 `body/undergraduate/major/optics/proposal/` 开始。通用入口按顺序载入下列四篇，学院目录缺少的文件沿用通用版。保留各文件的章标题，综述和开题各自保留 refsection 环境及末尾的分页和文献输出。

| 文件 | 内容 |
| --- | --- |
| `review/review.tex` | 文献综述，含公式示例 |
| `proposal/proposal.tex` | 开题报告，含跨篇引用、图表和进度安排 |
| `translation/translation.tex` | 用 `\\OpticsTranslationInfo{译文题目}{原文题目}{原文来源}` 给出书目信息，随后填写译文 |
| `original/original.tex` | 原文标题页和全文插入逻辑 |
| `examples.bib` | 两条排版示例，可用自己的条目替换，也可继续使用通用的 `body/ref.bib`。两个库的键须互异 |

将英文文章放到项目内，在主文件的 `\\documentclass` 之后、`\\begin{document}` 之前设置路径。默认展示自编双语短例。指定文件后，模板在原文标题页之后插入全部页面，按纸张的 80% 缩放并添加外层页眉页码。

```latex
\\renewcommand{\\OpticsOriginalPDF}{figure/article.pdf}
```

示例仅供排版检查。2023 级要求综述至少 3000 字、开题至少 3500 字，两篇分别列出 10 篇以上参考文献（外文不少于 5 篇），按出现顺序引用。至少完整翻译一篇英文文章，中文译文不少于 3000 字，翻译英文书籍则不少于 5000 字。模板不自动核查这些指标。

## 电子提交与纸质存档

默认 `\\OpticsArchivefalse`，电子稿排除指导要求和考核材料。纸质归档时可在同一导言区加入下列设置，路径相对项目根目录，包含扩展名。存档表单按原页序逐张单面排放，请使用未预先插入空白背页的 PDF。

```latex
\\OpticsArchivetrue
\\renewcommand{\\OpticsRequirementsPDF}{figure/requirements.pdf}
\\renewcommand{\\OpticsEvaluationPDF}{figure/evaluation.pdf}
```

未指定指导要求时使用通用签字页。未指定考核表时给出警告并跳过，需另附教务系统下载的正式表单。补白页保留物理页序，不显示页眉页码。

左右正文边距 31.75 mm，上下 25.4 mm，页眉页脚置于正文外。奇页题目按单行排版，请检查实际题目能否放下。小四号正文沿用上游行距，基线间距约 23.4 磅，段前段后为零。五号参考文献按学院 Word 模板的单倍行距排版，基线间距为 15.6 磅。公式编号采用分篇序号和篇内序号，例如（1.1）。

## 回归检查

分别编译默认电子稿、仅开启存档开关的版本以及指定三份多页 PDF 的版本。检查封面字段、目录罗马页码、各篇右页起排、两份带编号的参考文献另起页并独立编号。确认外文原文首尾页均显示，表单背面空白。检查日志中的缺字、未解析引用和版心溢出。使用真实字体和题目复核页眉长度及分页。
