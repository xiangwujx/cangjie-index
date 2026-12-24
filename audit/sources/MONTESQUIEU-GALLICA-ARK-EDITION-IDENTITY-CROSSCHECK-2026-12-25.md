# 孟德斯鸠Gallica扫描件版本身份交叉核验：1748官方记录与1824二手引文冲突

日期：2026-12-25
关联问题：SRC-0020、METH-0005
状态：官方目录与BNF专题页面支持1748年初版身份；部分二手文献将同一ARK误引为1824年版。扫描页逐页校勘仍未完成。

## 一、纠正上一轮的初步判断

在继续追查Gallica ARK bpt6k9691133s时，检索到两条二手文献将该ARK写成1824年Mme Veuve Dabo版：
- 一篇2023年大学论文参考文献写作“Montesquieu (1824), De l'esprit des lois, Tome 1, Chez Mme Veuve Dabo”，后附该ARK；
- 一篇学术论文的参考文献将1748作品、1824出版信息混合在同一条目中，并链接该ARK。

这些引文造成版本身份疑点，但不能据此推翻BNF自己的馆藏记录。

## 二、权威记录核验

1. BnF Catalogue général检索结果在《L'esprit des lois》相关版本列表中明确列出一条1748年记录，标注“Consultable sur Gallica”。这是机构目录层面的版本著录。
2. BnF专题页面“De l'Esprit des lois — Montesquieu 1ère éd. 1748”直接链接到Gallica ARK bpt6k9691133s.thumbnail。
3. Wikimedia Commons对应的PDF文件页面将同一数字化文件著录为1748年第一版、第一卷、Genève、Chez Barrillot & Fils，593页，并注明来源为Gallica/BnF；PDF元数据短标题亦包含“1748”。这为该扫描件的版本身份提供了额外交叉支持。
4. BnF官方专题文章说明1748年初版印刷过程中存在作者不断发来的修订和勘误，1749年官方第二版又经过另一轮修订。故即使扫描件确为1748初版，也不能用后版文本代替其版本状态。

## 三、目前结论与证据等级

当前最稳妥判断：
- ARK bpt6k9691133s对应的Gallica扫描件，按BNF专题页面与BNF目录记录、Commons文件元数据，应归入1748年《论法的精神》第一版第一卷。
- “1824”说法来自二手文献引用，存在误引或书目混淆，不能视为该ARK的可靠版本证明。
- 仍未从Gallica扫描页本身读取题名页、出版者页及XI.6第244—255页，故尚未完成直接页图确认。
- 1748年XI.6的法国教育部官方原拼写摘录（明确引用1748年页244—255）继续作为文本内容的独立旁证，但不代替扫描页校勘。

## 四、版本学上的必要区分

必须区分：
1. 作品初版：1748年日内瓦Barrillot & Fils；
2. 初版印刷过程中的不同状态/印次及勘误；
3. 1749年官方第二版；
4. 1750、1753、1757—1758等后续版本；
5. 1824年Mme Veuve Dabo版。

即使同一作品题名和卷册相同，也不能把1824版与1748版的文字状态等同。

## 五、后续操作

1. 直接从Gallica/BnF取得该ARK的IIIF manifest、题名页及XI.6对应页图/ALTO OCR；
2. 核验页码244—255究竟对应哪些扫描视图，避免把印刷页码当成扫描view number；
3. 将1748页图、法国教育部原拼写转录和1777 Garnier文本逐段对校；
4. 如有1749官方第二版数字化件，再做版本异文比较；
5. 若直接页图与BNF目录著录冲突，以实物题名页、出版者信息和馆藏权威元数据重新裁决。

## 六、来源

- BnF Catalogue général, “L'esprit des lois”, work/edition records; 1748 edition listed as consultable on Gallica:
  https://catalogue.bnf.fr/ark:/12148/cb120107535
- BnF Patrimoines Partagés, “De l'Esprit des lois — Montesquieu 1ère éd. 1748”, linking to ARK bpt6k9691133s:
  https://heritage.bnf.fr/france-chine/lesprit-lois-montesquieu-1ere-ed-1748
- Wikimedia Commons scan metadata, “Montesquieu, De l'Esprit des loix (1st ed, 1748, vol 1).pdf”, 593 pages, source Gallica/BnF:
  https://commons.wikimedia.org/wiki/File:Montesquieu,_De_l%27Esprit_des_loix_(1st_ed,_1748,_vol_1).pdf
- BnF institutional account of the 1748 first edition's errors and the 1749 official second edition:
  https://www.bnf.fr/fr/le-manuscrit-de-lesprit-des-lois-par-montesquieu
- French Ministry of Education EAI HGO 3, Document 2, XI.6 excerpt, Geneva 1748, pp.244-255:
  https://www.devenirenseignant.gouv.fr/media/3092/download
- Conflicting secondary citation examples:
  https://publication-theses.unistra.fr/public/memoires/2023/INSPE/2023_BOLLENDER_Rachel.pdf
  https://revistaprincipios.emnuvens.com.br/principios/article/view/474
