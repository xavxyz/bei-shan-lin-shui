# Comment les pièces libres de 戈 composent déjà leur feuille

Note de recherche, décembre 2026, pour le ticket [#129](https://github.com/xavxyz/bei-shan-lin-shui/issues/129) de la carte [#127](https://github.com/xavxyz/bei-shan-lin-shui/issues/127).

**En bref.** Les pièces en style libre composent de trois façons : elles remplissent la grille imprimée, elles s'en servent comme d'un appui et posent le reste à côté, ou elles s'en passent. Le libre est d'abord dans le caractère ; la feuille, elle, garde presque toujours des colonnes droites. Le témoin `jing-xin-jing-yi-cheng-jian-jing`, noté « mixte », tient en fait exactement sur le module de sa grille. Ce que **Format** ne sait pas dire, c'est surtout la place : où un groupe se pose, à quelle hauteur il commence, et qu'un caractère en vaille deux.

**Comment c'est lu.** 27 pièces ont une variation `ziyou` (`grep -l 'script: ziyou' content/pieces/*/piece.md | wc -l`) ; 26 ont une image, `yi-jin-jing` n'en a pas. Les images regardées sont celles de `content/pieces/<slug>/images/`, commit `fa1ed4f` ; chaque nom de fichier cité est la source de ce qui en est dit. Les images `context` et `study` ne comptent pas comme feuilles, et ce qui transparaît de la feuille de dessous est ignoré.

**Toutes les proportions sont estimées à l'œil**, en fractions de la largeur (L) ou de la hauteur (H) de la feuille, à 0,02 ou 0,03 près, un peu moins bien sur les vues en perspective (`capture: photo`). Le texte décrit ce qui se voit. Ce qui interprète est marqué **[戈 ?]** : à confirmer par 戈.

## Tableau comparatif

Les huit pièces demandées, une ligne par feuille.

| Feuille | Axes | Tailles | Grand blanc | 款 et signature | Grille imprimée |
| --- | --- | --- | --- | --- | --- |
| `jing-xin…` | 3 colonnes droites : 款, 靜心淨, 意誠兼靜 | en hauteur, 款 1 : caractère 3 : 靜 6 | bande gauche, 0,18 L ; un carreau entre 款 et texte | **à droite**, sur toute la hauteur | gardée : tout tombe sur le module |
| `qi` | 上款, 起, vers, signature : 4 axes, têtes décalées | 起 0,37 L × 0,42 H, 8 fois le 上款 en hauteur | bas droit, 0,6 L × 0,4 H ; couloir central | 上款 en haut à droite, signature en bas à gauche | aucune ; une ligne d'axe sous le vers |
| `shen-yu-jie-er` | 2 colonnes + 1 à gauche | colonne gauche ≈ 1,6 fois les autres | couloir 0,18 L, bas gauche | ni signature ni date | 2x7 à droite, remplie ; la colonne gauche est dehors |
| `yi-song-wei-song` | 2 colonnes + 1 à gauche, qui glisse vers la droite | colonne gauche ≈ 1,3 fois | couloir 0,16 L, bas gauche 0,3 H | ni signature ni date | comme `shen-yu-jie-er` |
| `long-teng` 一 | 2 colonnes, têtes décalées | décroissantes à droite, jusqu'à la moitié | marge gauche 0,2 L | inscription sous la colonne gauche ; signature plus à gauche encore | aucune visible |
| `long-teng` 二 | 3 colonnes de 4, 2 et 1 | croissantes ; 龍 de gauche ≈ 1,5 fois le premier | bas gauche et bas centre | inscription sous le grand 龍, signature sous la colonne du milieu | aucune visible |
| `long-teng` 三 | 5 colonnes + un bloc | 龍 au sceau dans 3x5 carreaux | cases vides autour de 右逸聞 | signature rouge **à cheval sur les lignes** | gardée pour le texte et le sceau |
| `long-teng` 四 | 2 colonnes | croissantes vers le bas et vers la gauche, du simple au double | bas, autour des notes | signature sous la colonne droite, une flèche y mène | aucune visible |
| `long-teng` 五 | 2 colonnes ; la droite glisse de 0,05 L vers la gauche | presque égales | couloir central, 0,2 L | inscription puis signature, dans l'axe du 騰 de gauche | aucune visible |
| `long-teng` 六 | 2 colonnes | gauche ≈ 1,4 fois la droite | bas droit | l'inscription commence **entre les jambes** du 肉 ; signature sous le couloir | aucune visible |
| `hu-yue` 一 | 2 colonnes + un 虎 au milieu, dessous | proches, le cinquième un peu plus grand | bas gauche, 0,4 L × 0,55 H | note à droite, signature sous le 虎 central | aucune visible |
| `hu-yue` 二 | carré de 2 sur 2 | égales | tiers du bas | note dans l'axe du couloir, signature à droite | aucune visible |
| `hu-yue` 三 | 3 colonnes de 4, 3 et 2 | proches | **dans** la colonne gauche, 0,37 H entre ses deux 躍 | date, note et signature, une sous chaque colonne | aucune visible |
| `ning-ju…` ① | 1 colonne centrée | égales | deux côtés, 0,35 L chacun ; haut 0,28 H | signature sous la grille, dans l'axe | 3x6 au centre, gardée |
| `ning-ju…` ② | 1 colonne centrée | égales | deux côtés, 0,35 L chacun | aucun | 3x12, gardée |
| `tian-gan-liu` 13_01 | 2 colonnes autour d'un centre | 流 ≈ 2,5 fois 天 et 干 | aucun grand blanc : le 流 gris prend le centre | aux deux bords : 山山臨 et 戈澤宇 à droite, la date à gauche | 天干 dans la grille, 流 la déborde de tous côtés |
| `tian-gan-liu` 13_02, 13_03 | 5 colonnes de 3 | égales | aucun | aucun | 5x3, remplie ; un 流 déborde nettement |

## Les pièces, une à une

### `jing-xin-jing-yi-cheng-jian-jing` (`v1a.jpg`) : le témoin

La grille imprimée fait 9 colonnes de 12 petits carreaux. De droite à gauche, la feuille la remplit ainsi : 1 colonne de 款, 1 vide, 3 pour 靜心淨, 3 pour 意誠兼靜, 1 vide. En hauteur, 靜 prend 6 rangs, 心 et 淨 3 chacun, et les quatre caractères de gauche 3 chacun : 12 des deux côtés. 心淨 et 兼靜 se font donc face, et 靜 fait face à 意誠 à lui seul.

- **Axes** : trois, droits. Le 靜 libre s'ouvre en deux : 爭 à droite commence plus haut et descend plus bas que 青. Il glisse une boucle dans la colonne vide, vers le 款.
- **Blancs** : la colonne vide de droite sépare le 款 du texte. À l'intérieur de 靜, le long trait de 爭 ouvre un blanc haut et étroit. Les deux colonnes du texte se touchent presque, vers 誠 et 兼.
- **款** : en régulier, un caractère par carreau, à **droite** et sur toute la hauteur. On le lit donc en premier, à l'inverse de l'usage que donne la skill `grilles` (款 à gauche).
- **À vérifier** : `piece.md` dit « environ quatre carreaux doubles » pour 靜 et des « carreaux doubles » pour le reste. Je mesure 3 sur 6 carreaux pour 靜, et 3 sur 3 pour les autres. **[戈 ?]**

### `qi` (`v1a.jpg`, avec `v1a-02.jpg` pour voir la feuille entière)

- **Axes** : le 上款 suit le bord droit ; le vers est droit, tenu par une fine ligne d'axe ; la signature est dans l'angle bas gauche. Les têtes ne s'alignent pas : 上款 tout en haut, vers à 0,10 H, 起 à 0,17 H, signature à 0,65 H. Les groupes descendent ainsi de l'angle haut droit à l'angle bas gauche.
- **Tailles** : 起 est plus haut que large. Son rapport au 上款 est de 4 en largeur, mais de 8 en hauteur ; au vers, de 3 et de 4,5. Le format noté, `[(1x6/4, 1x1, 1x8/3, 1x6/4)]`, dit les largeurs. Dans le vers, le dernier 合 vaut deux caractères en hauteur.
- **Blancs** : un couloir de 0,23 L entre 起 et le vers, et tout le bas droit. Rien n'est écrit sous 起.
- **Lien** : le dernier trait de 起 remonte jusqu'à toucher presque le 當 du 上款. Le mot sujet et la dédicace se lisent comme une seule figure. **[戈 ?]**

### `shen-yu-jie-er` et `yi-song-wei-song` (`v1a.jpg` de chacune)

Même feuille, deux fois : même grille de 2 colonnes de 7 sur les 0,38 L de droite, même papier nu à gauche, même colonne de quatre caractères plus grands au milieu de ce nu. La disposition se reprend donc d'une pièce à l'autre, comme elle se reprend entre les feuilles de `gong-fu-sheng-gong-fu`, de `shi-ren-jin-ge` et de `tai-quan-zhu-shan-an`.

- **Axes** : le distique est d'aplomb dans ses cases. La colonne de gauche est centrée vers 0,3 L ; droite dans `shen-yu-jie-er`, elle glisse d'environ 0,08 L vers la droite en descendant dans `yi-song-wei-song`.
- **Hauteurs** : le distique occupe presque toute la feuille ; la colonne de gauche commence un peu plus bas et s'arrête vers 0,7 H.
- **Blanc** : le couloir vaut plus d'une colonne. Il sépare le distique du commentaire, et le bas gauche reste vide.
- **Débords** : minces. La fin de 始, en bas à droite, touche le bord de la grille.
- **款** : `piece.md` nomme 款 la colonne de gauche, et l'intention la nomme commentaire. Elle n'a ni nom ni date, et elle est plus grande que le texte : ce n'est pas le 款 de `GLOSSARY.md`, un « texte plus petit qui signe ». **[戈 ?]** Le 尔 au feutre sous 爾 barré est une correction.

### `long-teng` (`v1a-01.jpg` à `v1a-06.jpg`)

- **Axes** : des colonnes de longueurs inégales, jamais un bloc fermé. La droite est la plus longue ; les suivantes raccourcissent, et l'inscription puis la signature prennent la place laissée dessous.
- **Tailles** : elles changent dans la colonne, avec le passage du régulier à la cursive. Elles décroissent en 一, croissent en 二 et en 四. Le plus grand caractère est à gauche en 二, 四 et 六, donc en fin de lecture.
- **Ce qui se touche** : en 四, les deux colonnes s'emboîtent, la gauche de 騰 entrant dans la colonne voisine ; en 六, l'inscription commence à l'intérieur du 肉.
- **三, la feuille à grille** : le récit va un caractère par case. Le 龍 au sceau a un bloc de 3x5 carreaux, encadré de rouge, en bas des colonnes de gauche. La date et le nom, en rouge, prennent pour axes les **lignes** de la grille et non le milieu des cases.
- **Écart avec `piece.md`** : la feuille 一 montre **cinq** 龍 dans la colonne droite ; le format (`1x4`) et le texte en notent quatre. **[戈 ?]**

### `hu-yue` (`v1a-01.jpg` à `v1a-03.jpg`)

- **一** : quatre 虎 en deux colonnes écartées, et le cinquième dessous, dans l'axe du couloir. La signature le prolonge. L'ensemble dessine un triangle pointé vers le bas ; la note 橫竪履, à droite, en est l'écart.
- **二** : la plus carrée. Les grands verticaux de 乕, 書 et 书 marquent deux axes ; 格守履 descend dans le troisième, celui du couloir.
- **三** : trois colonnes dont les têtes s'alignent. Celle de gauche n'a que deux caractères, le premier en haut avec la colonne, le second à 0,57 H. Le vide entre eux a la place de deux 躍. **[戈 ?]** Saut voulu, pour 躍 (bondir) ?

### `ning-ju-ju-jing-hui-shen` (`v1a-01.jpg`, `v1a-02.jpg`)

Une colonne seule, au centre, chaque caractère dans un bloc de 3x3 petits carreaux. Deux caractères sur ① et quatre sur ②, au **même carreau** : c'est la hauteur de la colonne qui change, pas la taille. Rien ne sort de la grille, pas même 會 et 神, que `piece.md` dit libres. La signature de ① est sous la grille, dans l'axe ; ② n'en a pas.

### `tian-gan-liu` (`v1a-01.jpg` à `v1a-03.jpg`)

- **13_01, en paysage** : deux couches. 天干 en noir, dans une petite grille centrale ; dessous, un 流 à l'encre diluée, de 0,47 L sur 0,7 H, centré à peu près sur la même grille et qui la déborde partout. Deux colonnes étroites tiennent les bords. Le dernier trait de 流 remonte dans la colonne de droite, juste à hauteur du blanc entre 山山臨 et 戈澤宇. **[戈 ?]** Ce blanc a-t-il été laissé pour lui ?
- **13_02 et 13_03** : 5 colonnes de 3 cases au trait noir, remplies. Le seul grand débord est le 流 de 丙滲流, qui sort par le bas et passe sous la colonne voisine ; 辛 entre un peu dans la case du dessous.

## Les autres pièces, en bref

| Pièce | Ce que fait la feuille |
| --- | --- |
| `diao-shen` | 3x7 à droite ; 調身, au même corps, et la signature dans la bande nue de gauche, sur un même axe |
| `xu-xin-shi-fu` | même disposition : 3x7 à droite, remplie ; source et signature très petites dans la bande de gauche |
| `ge-ze-yu` | grille 3x6 au centre ; 戈, plus grand, posé au-dessus ; 宇 sort par le bas. Brouillon, triangle et cercle au crayon |
| `you-shou-he-zhang` | même grille ; 又手 au-dessus, plus grand ; 掌 sort par le bas |
| `shu-heng-zhuo-an` (v1) | même grille ; 山 au-dessus, plus **petit** ; 竪 et 橫, celui-ci couché, dans la grille ; signature dessous, dans l'axe |
| `shui-huo-tiao-ji` (`v1a-02.jpg`) | 1x4 au centre, dans sa grille ; 未 et 既, aux deux tiers de la taille, dehors, de part et d'autre, à mi-hauteur |
| `lian-dan` | ① deux caractères au centre, 丹 plus large que la grille ; ② 3x5 remplie, avec de petits débords |
| `xian-xian-ji` | 1x3 au centre ; 機 sort à droite ; signature emblème dessous |
| `tai-quan-zhu-shan-an` | six feuilles d'une colonne de deux caractères au centre ; même la cursive reste dans la grille |
| `gong-fu-sheng-gong-fu` | deux feuilles de 2x4, repères pâles ; signature en petite colonne, en bas à gauche, à la même place sur les deux |
| `shi-ren-jin-ge` | deux feuilles de 4x4, remplies ; signature dessous, au centre |
| `qi-bi-ji-he` | 4x4, remplie ; 合 seul sort par le bas ; signature dessous |
| `gui-she-xiang-jiao…` (v1b) | 4x4 ; hauteurs inégales dans la colonne, 中和 réunis en un seul signe, le bas gauche déborde |
| `zhu-yi-song-kua` | 4 colonnes de 4, aucune grille visible ; signature en bas à gauche |
| `ti-po-shan-si-hou-shan-yuan` | 7 colonnes de 10 cases ; signature comprise, un caractère par case |
| `xin-nian-kuai-le-ma-dao-cheng-gong` (v1) | 6x4 sur papier 米字格, une case par caractère |
| `yi-shou-yi-dian-jin-gang-qi` (`v1a-01.jpg`) | une colonne de 7, au centre ; de simples tirets pour repères |
| `long-teng-hu-yue` | aucune grille visible ; 龍騰虎躍 près du bord droit, une colonne de commentaire à 0,4 L qui commence à 0,3 H, la gauche vide |

## Ce qui revient d'une pièce à l'autre

1. **La colonne tient.** Toutes les feuilles se lisent en colonnes verticales, et presque toutes sont droites. Les écarts sont petits (0,05 à 0,08 L) et portent sur toute la colonne, qui glisse ; aucun caractère n'est jeté hors d'un axe. Les seuls placés hors d'une colonne le sont par symétrie : 虎 sous le couloir (`hu-yue` 一), 未 et 既 de part et d'autre (`shui-huo-tiao-ji`).
2. **Trois appuis sur la grille** : la remplir, en partir, s'en passer. Quand une partie est dehors, elle est le plus souvent d'un autre rôle (titre, commentaire, signature) ou d'une autre taille.
3. **Deux places pour la grille partielle** : au centre, avec un blanc égal de chaque côté (`ning-ju…`, `lian-dan` ①, `tai-quan…`, `xian-xian-ji`, `ge-ze-yu`…), ou poussée à droite, avec une bande nue à gauche (`diao-shen`, `xu-xin-shi-fu`, `shen-yu-jie-er`, `yi-song-wei-song`).
4. **Le plein à droite, le blanc à gauche et en bas.** La colonne droite est la plus longue et commence souvent le plus haut ; les suivantes raccourcissent. Exceptions : `long-teng` 四 et 六, où la gauche commence un peu plus haut, et `qi`, dont le grand blanc est en bas à droite.
5. **Le blanc sépare les rôles.** Un couloir plus large qu'entre deux colonnes du texte sépare le texte du commentaire, de la dédicace ou du 款.
6. **Le trait relie ce que le blanc sépare** : 起 et 當, 流 et la colonne du 款, l'inscription dans le 肉 de 騰. **[戈 ?]**
7. **Trois tailles au plus, souvent** : un caractère ou un texte grand, un texte moyen, un petit pour signer. L'inscription vaut du tiers à la moitié du texte, la signature du quart au tiers.
8. **La signature est en bas**, dans la moitié basse le plus souvent : sous une colonne dans son axe, sous le couloir, ou en petite colonne à gauche.
9. **La fin s'allonge.** Quand un seul caractère déborde, c'est en général le dernier de sa colonne, et par le bas : 合 (`qi`, `qi-bi-ji-he`), 宇, 掌, 流.

### Ce qui contredit l'idée que le libre quitte la grille

- `ti-po-shan-si-hou-shan-yuan`, `xin-nian…` v1, `shi-ren-jin-ge`, `xu-xin-shi-fu`, `ning-ju-ju-jing-hui-shen`, `tai-quan-zhu-shan-an`, `tian-gan-liu` 13_03 : le texte reste dans ses cases, à des débords de trait près. Le libre est dans le caractère, pas dans la feuille.
- `jing-xin-jing-yi-cheng-jian-jing` paraît hors grille et ne l'est pas : il en **regroupe** les carreaux, par 1, par 3 et par 6.
- À l'inverse, les feuilles sans grille visible (`hu-yue`, `long-teng`, `zhu-yi-song-kua`) gardent des colonnes, parfois presque un carré régulier.

### Les exceptions à garder en tête

- Le 款 à droite, en tête de lecture : `jing-xin…` ; la signature partagée entre les deux bords : `tian-gan-liu` 13_01.
- Le 款 au même corps que le texte, dans les cases : `ti-po-shan-si-hou-shan-yuan`.
- Le commentaire plus grand que le texte qu'il commente : `shen-yu-jie-er`, `yi-song-wei-song`.

## Ce que la notation de Format ne sait pas dire

Au regard de `parseFormat` (`packages/schema/src/format.ts`) et de la skill `grilles` :

| Ce qui se voit | Exemple | Ce que fait la notation |
| --- | --- | --- |
| La **place** d'un groupe sur la feuille | grille poussée à droite et bande nue, `diao-shen` | les groupes se suivent de droite à gauche, sans place propre |
| La **hauteur** où un groupe commence | signature de `qi` à 0,65 H | tous s'alignent en haut, ou sous le 橫批 |
| Un **caractère de plusieurs cases** dans une colonne | 靜 de `jing-xin…`, 合 de `qi` | un carreau par groupe, une case par caractère |
| Des tailles qui **croissent ou décroissent** | `long-teng` 四 | un seul rapport `/k` par groupe |
| Une proportion **non carrée** | 起, 4 fois en largeur et 8 en hauteur | `/k` vaut dans les deux sens |
| La **largeur d'un blanc**, entre groupes ou dans une colonne | couloir de `yi-song…`, saut de `hu-yue` 三 | toujours un demi-carreau entre groupes ; rien dans une colonne |
| La **superposition** et l'emboîtement | 流 sous 天干, inscription dans 肉 | les groupes se juxtaposent |
| Une partie **de côté**, centrée en hauteur | 未 et 既 | noté `[(1x1, 1x4, 1x1)]`, sans la hauteur ni la taille |
| **Dans ou hors** la grille imprimée | 山, 戈, 又手 au-dessus | `piece.md` le dit en commentaire |
| Le **rôle** d'un groupe | commentaire, inscription, 上款, signature, date | aucun nom ; l'ordre et la taille le laissent deviner |
| Deux caractères en **un signe**, un caractère **couché** | 中和, 又手 ; 橫 | un caractère, une case, droit |
| Un axe qui **glisse**, un trait qui **relie** | `yi-song…` ; `qi` | rien |

Les deux dernières lignes relèvent peut-être du pinceau plus que d'une notation. **[戈 ?]** Les premières suffiraient à dire la plupart des feuilles vues ici : un rôle, une taille en largeur et en hauteur, une place. Pour le témoin, il ne manque presque rien : `[(1x12/3, 2x4)]` en dit l'essentiel, sauf que 靜 prend deux cases et que le premier écart est d'un tiers de carreau au lieu d'un demi.

## À confirmer par 戈

1. `jing-xin…` : 靜 sur 3 carreaux de large et 6 de haut, et les autres sur 3x3 ? Le 款 à droite est-il un choix à refaire, ou propre à cette feuille ?
2. La colonne de gauche de `shen-yu-jie-er` et de `yi-song-wei-song` : 款, commentaire, ou un rôle qui n'a pas encore de nom ?
3. La grille poussée à droite avec sa bande nue : une disposition voulue, ou ce que la grille imprimée laissait ?
4. Les liens (起 vers 當, 流 vers le blanc du 款, l'inscription dans 肉) et le saut de `hu-yue` 三 : voulus ?
5. Les glissements d'axe : liberté recherchée, ou main sans ligne ?
6. `long-teng` 一 : cinq 龍 à droite sur le papier, quatre dans `piece.md`.
