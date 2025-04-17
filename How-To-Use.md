Welcome to the NEXT-SCNUThesis wiki!

- 推荐使用 `Overleaf` ，编译器选 `LuaLaTex`
- 推荐使用 `\include{}` 引入章节
- 推荐使用 `zotero + better bibtex` 导出 `.bib`

## Overleaf

### 从在线模板复制（Recommend）

在线模板：[Overleaf Template | NEXT-SCNUThesis](https://www.overleaf.com/read/cztdbznzmfwm#891a33)

|Copy|Edit|
|-|-|
|![image](https://github.com/user-attachments/assets/d4b22f49-25be-45cf-9106-f435bd99e9d7)|![image](https://github.com/user-attachments/assets/fda2f90f-9dbb-4b32-a50c-e94ab783ce76)|

### 从压缩包导入

从 [Release](https://github.com/FaterYU/NEXT-SCNUThesis/releases/latest) 下载 `.zip` 压缩包，上传至 `Overleaf`

|Upload|Edit|
|-|-|
|![upload](https://github.com/user-attachments/assets/607581fa-bd6a-41a8-a431-8941ca117782)|![image](https://github.com/user-attachments/assets/fda2f90f-9dbb-4b32-a50c-e94ab783ce76)|

### 开始你的工作之前

- 快速浏览 [example.tex](https://github.com/FaterYU/NEXT-SCNUThesis/blob/main/example.tex) 了解常见用法
- 从 [main.tex](https://github.com/FaterYU/NEXT-SCNUThesis/blob/main/main.tex) 开始你的工作
- 推荐使用 `LuaLaTeX` 进行编译

## (local) 本地编译

TBD

## **必要注意事项**

1. 特别注意图表中的 `\caption` 位置，`figure` 的 `caption` 要在下方，`table` 的 `caption` 要在上方
2. 留意Github更新
3. 提交前务必给导师检查

## 从 Aberdeen 模板 `LaTeX` 迁移

> 耗时约 5 ~ 10 分钟

1. 复制文件，包括：图片（`.eps`/`.png`/`.jpg`/`.pdf`）、章节tex文件（如 `introduction.tex` , `conclusion.tex` ）、参考文献（`.bib`），建议确保文件相对结构一致以减少后续重复劳动
2. 引入额外宏包 `\usepackage{}`，一般不需要
3. 完成基本信息：论文题目 `\title{}`，指导老师 `\supervisor{}`，学生姓名 `\author{}`，学号 `\studentid{}`，学院 `\institute{}`，专业 `\major{}`，毕业时间 `\date{}`
4. 完成英文关键词 `\keywordsen{}` 和中文关键词 `\keywordszh{}`，中英文关键词相对应，英文使用 `;` 分隔，中文使用 `,` 分隔，末尾无符号
5. 完成英文摘要 `\begin{abstracten}` `\end{abstracten}`和中文摘要 `\begin{abstractzh}` `\end{abstractzh}`
6. 插入正文，推荐使用 `\include{xxx}` 分文件管理章节，不建议使用 `subsubsection` 级别
7. 修改参考文献文件名，如文件名为 `mybib.bib` ，则 `main.tex` 中修改为 `\reference{mybib}`
8. 修改附录，推荐使用 `\include{xxx}` 引入外部 `.tex`，在外部 `.tex` 中使用 `\appendix` 开始附录，使用 `\section{xxx}` 枚举
9. 插入致谢，推荐使用 `\include{xxx}` 引入外部 `.tex`，在外部 `.tex` 中使用 `\acknowledgements` 开始致谢
10. 全文检查

## 其他使用建议

### 字体

~~`LaTeX` 中的宋体为 `FandolSong` , 与中易宋体、华文宋体等视觉上有差异，但均为宋体~~

### 图片

推荐使用 `.eps`，在 Windows 中使用以下命令从 `.png` / `.jpg` 转换

```bash
bmeps -c .\image.png .\image.eps
```

### 表格

三线表横线：`\toprule` `\midrule` `\buttomrule`

多行多列：`\multirow` `\multicol`

非贯穿横线：`\cline{1-2}`

行距：`\renewcommand{\arraystretch}{1.5}`

表格中对比实验方法建议加 `\cite{}`

### 公式

多行对齐：`\begin{aligned}` `\end{aligned}`，使用 `&` 标识对齐位置

## 常见问题

### Q1: 公式没有编号

使用 `equation` 而非 `\[\]`

```tex
\begin{equation}
...
\end{equation}
```

### Q2: Overleaf 编译超时

> [ISSUE #2](https://github.com/FaterYU/NEXT-SCNUThesis/issues/2)

可以分段编译，先把后面章节的 `\include` 注释掉，再逐个段落取消注释并重新编译，最后就能编译全文了
