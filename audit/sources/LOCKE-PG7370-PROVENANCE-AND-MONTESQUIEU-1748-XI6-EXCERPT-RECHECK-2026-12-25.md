# Locke与Montesquieu版本来源追加核验：PG元数据纠偏与1748年XI.6摘录证据

日期：2026-12-25
关联问题：SRC-0019、METH-0005、SRC-0020

## 一、洛克Library文件：发现来源说明中的明确不一致

审计对象：用户Library文件《洛克〈政府论〉第二篇·英文原文.md》（file id: file_00000000f39c81fa93b92fc15109896d）。

文件顶部底本说明称：
“正文据 Project Gutenberg eBook #7370 电子文本……（据1764年Hollis校订版重排；该版以作者生前最后校改本核校，并与他生前出版的前三版对校）。”

但Project Gutenberg #7370自己的数字化说明明确写道：
- Digitized by Dave Gowan；
- 电子文本从C. B. Macpherson编、1980年Hackett出版的《Second Treatise of Government》平装本恢复；
- PG说明其电子文本只包含洛克1690年文本的原文，不包含Macpherson的编者内容。

同一PG文件随后重现了标有1764 Editor's Note的前置材料，并显示一份题名页/再版信息。前置材料说明1764版曾与前三版对校并使用作者最后修订稿。这些材料证明1764版的历史版本信息被PG电子文本保留，不证明PG正文的直接数字化底本就是1764 Hollis版。

### 审计结论
Library文件把“PG #7370的数字化底本”写成“据1764 Hollis版重排”，证据不足且与PG自己的数字化说明不一致。应将其改为：
“正文据Project Gutenberg eBook #7370。PG数字化者Dave Gowan说明，该电子文本从C. B. Macpherson编、Hackett 1980年版恢复；PG同时保留了1764年版题名页及编者说明。PG正文与1764 Hollis版之间的直接底本传承关系尚未据原版逐页校勘确认。”

### 关于“拼写、标点、斜体一律沿用底本原貌”
该句也需要收窄。PG的来源说明证明它依据Macpherson 1980年版恢复文本，并非对1690原版或1764原版逐字进行外交式转录。Library文件目前又经过去换行、增加章节导航和节号Markdown标记。建议改为：
“正文保留PG #7370所提供的英文文本措辞和拼写形式；本文件仅调整换行、增加章节导航与Markdown节号标记。未经原版页图逐字校勘，不主张保留原版斜体、标点、大小写和版面特征。”

### 抽样正文比较边界
此前已对§§149、155的1690/1764数字化文本做抽样比较；§§168、211、243的Library文本与PG #7370、OLL 1764文本也做过抽样比较，均未发现改变核心论证的实质异文。当前未完成Library文件与PG #7370的全篇规范化diff，也未完成五段原版影印页逐字校验。

## 二、孟德斯鸠：1748年初版XI.6核心混合立法结构取得同期版本引文证据

新增来源：法国教育部考试网站发布的历史文献评析试题PDF：
https://www.devenirenseignant.gouv.fr/media/3092/download

该文件第3页（PDF页码标示为‒3‒）明确标注：
“Document 2. Extraits du livre XI, chapitre 6 : ‘De la constitution d’Angleterre’ de De l’Esprit des Lois de Montesquieu (1748).”
并给出来源版本：
“Genève, Barillot & fils, 1748, p. 244-255.”

该官方文件逐段摘录XI.6，包含：
1. 贵族作为独立政治群体的立法参与理由；
2. 贵族团体与人民代表机构分别组成两个立法部分，各自集会、讨论，并有独立利益；
3. 行政权对立法机关的阻止权；
4. 立法机关审查法律执行方式的权力；
5. 立法机关不应审判执行者本人，以避免破坏其职位作为防止立法机关专横的制度作用。

这为此前依据1777 Garnier版得出的“XI.6包含复合立法结构与相互制衡，不能简化为现代三权绝对分立公式”提供了1748初版同期版本摘录的强旁证。

### 证据限制
法国教育部文件是对1748版指定页码的正式摘录，不是1748年原版扫描页图本身。它足以证明1748版本的这些核心段落被该官方文献按原版页码引用，但仍不能替代对Gallica/BnF原版影印页244—255的逐页核验。此前关于司法权“近乎不存在”、君主阻止权的完整论证等其他部分，仍需继续直接核对初版页面。

### METH-0005 / SRC-0020处置
- METH-0005的实质整改得到1748版摘录的直接版本旁证：保留复合立法机关、两院独立利益、行政与立法相互制衡等内容。
- SRC-0020状态应由“1748初版已定位但XI.6摘录未核”调整为“1748版官方页码摘录已核，原版扫描页图校勘待完成”。
- 不得声称1748/1749/1777三版已完成逐字对校。

## 三、证据来源

### Locke
- Project Gutenberg #7370 digitization note and front matter:
  https://www.gutenberg.org/cache/epub/7370/pg7370-images.html
- User Library file:
  《洛克〈政府论〉第二篇·英文原文.md》

### Montesquieu
- French Ministry of Education, examination document, Document 2:
  https://www.devenirenseignant.gouv.fr/media/3092/download
- 1748 first edition volume 1 facsimile catalogue:
  https://commons.wikimedia.org/wiki/File:Montesquieu,_De_l%27Esprit_des_loix_(1st_ed,_1748,_vol_1).pdf
- BnF account of the manuscript and edition history:
  https://www.bnf.fr/fr/le-manuscrit-de-lesprit-des-lois-par-montesquieu

## 四、未完成事项
1. Locke: full normalized text diff of Library Markdown against PG #7370; original page-image collation for §§149,155,168,211,243.
2. Montesquieu: read original 1748 scan pages 244-255 directly; compare 1748 and 1777 texts paragraph by paragraph; check 1749 official second edition if scan accessible.
