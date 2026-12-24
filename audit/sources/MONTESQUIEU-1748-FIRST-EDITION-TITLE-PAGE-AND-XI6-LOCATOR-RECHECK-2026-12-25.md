# 孟德斯鸠1748年第一版第一卷原版扫描件核验：题名页、目录及XI.6定位

日期：2026-12-25
关联问题：SRC-0020、METH-0005
状态：第一卷扫描件题名页、出版者信息及XI.6目录位置已直接读取；XI.6正文页图尚未成功逐页读取。OCR/文本层对目标章正文的覆盖不完整。

## 一、扫描件身份：直接读取PDF题名页

本轮直接打开Wikimedia Commons所承载、来源标注为Gallica/BnF的1748年第一版第一卷PDF，并读取其文本层。

题名页/出版信息文本显示：
- 作品：DE L’ESPRIT DES LOIX；
- 卷次：TOME PREMIER；
- 出版地点：A GENEVE；
- 出版者：Chez BARRILLOT & FILS；
- PDF目录及扫描文件著录为1748年第一版第一卷。

因此，扫描件的题名页出版者拼写为 **BARRILLOT**（双r），而1749年后续印次/版本的书目记录常见 **Barillot**（单r）。该拼写差异本身不能单独判定印次，但应保留为版本识别线索。扫描件元数据与BNF的1748年第一版记录一致。

## 二、原版目录：XI.6的印刷页码得到直接确认

第一卷目录文本层直接显示：
- LIVRE ONZIEME：Des Lois qui forment la Liberté politique dans son rapport avec la Constitution；
- Chapitre VI：De la Constitution d’Angleterre；
- 起始印刷页码：244；
- Chapitre VII：Des Monarchies que nous connoissons；
- 起始印刷页码：261。

因此，XI.6在该扫描件中的印刷页码范围为244—260（下一章从261开始）。这与法国教育部EAI HGO 3文献所引用的1748年版pp.244—255一致。

## 三、正文页图/文本层读取状态

已打开的PDF解析文本层包含卷首、题名页、序言、全书目录及若干正文页。但对XI.6的关键正文语句（如“trois sortes de pouvoirs”“puissance exécutrice”等）进行全文检索，未能从当前解析文本层取得对应正文段落。

这意味着：
- 可以确认扫描件身份、题名页出版者、卷次及目录页码；
- 可以确认1748年官方原拼写摘录的引用页码与扫描件目录相符；
- 不能声称已经逐页读取或校勘1748年XI.6正文；
- 本轮截图工具无法访问该PDF，故没有完成对244—255页图像的人工视觉校验。

## 四、对既有分析的影响

METH-0005的核心判断仍得到以下证据支持：
1. 1748年版目录确认XI.6确实从印刷页244开始，下一章从261开始；
2. 法国教育部官方考试文献将其Document 2明确引自1748年日内瓦版pp.244—255，并声明按原始拼写转录；
3. 1777年Garnier版XI.6完整文本显示：司法权组织方式、复合立法机关、君主阻止权、立法机关审查法律执行方式等内容共同构成其政治平衡结构。

但证据层级必须严格分开：
- 1748扫描件：题名页、出版者、目录、页码直接读取；
- 1748正文：官方原拼写摘录核验，未直接逐页读图；
- 1777正文：可检索文本及已校订页面可读；
- 现代解释：仅作为解释史/二手研究，不替代原典。

因此，不能把1777版中“司法权近乎无形”或XI.6其他段落的全部细节直接宣称为1748初版已逐字核验。

## 五、来源

- 1748 first-edition first-volume scan, Gallica/BnF source, Commons PDF:
  https://upload.wikimedia.org/wikipedia/commons/1/12/Montesquieu%2C_De_l%27Esprit_des_loix_%281st_ed%2C_1748%2C_vol_1%29.pdf
- PDF text extraction: title page and imprint (Geneva, Chez BARRILLOT & FILS), lines 66-84; Book XI contents and chapter pagination, lines 548-566.
- French Ministry of Education EAI HGO 3, Document 2, XI.6 excerpts, Geneva 1748, pp.244-255, stated original spelling:
  https://www.devenirenseignant.gouv.fr/media/3092/download
- 1777 Garnier XI.6 text:
  https://fr.wikisource.org/wiki/Esprit_des_lois_%281777%29/L11/C6

## 六、下一步

1. 通过Gallica IIIF/ALTO或其他可下载镜像取得印刷页244—260对应图像与OCR；
2. 逐页确认第244页章标题、正文起始、各段落及第255页后续内容；
3. 与法国教育部官方摘录逐字对照；
4. 再与1777 Garnier版本逐段比较，标注增删、拼写、标点和结构变化；
5. 完成之前保持SRC-0020开放，不宣称1748年XI.6全章校勘通过。
