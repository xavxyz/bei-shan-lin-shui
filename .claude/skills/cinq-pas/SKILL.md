---
name: cinq-pas
description: Générer les feuilles A4 des cinq pas, où chaque caractère d'une pièce ou d'un court texte s'écrit cinq fois, du régulier à la cursive folle. À utiliser quand le calligraphe veut travailler les cinq pas (« 5 pas »).
argument-hint: "[slug ou texte] [par caractère | par pas]"
---

# Cinq pas

Des feuilles pour travailler **les cinq pas** (`GLOSSARY.md`) : 楷書, 行書, 行草, 草書, 狂草, dans cet ordre. La skill compose le texte et le format, `pnpm grilles` fait les feuilles. La notation, la lecture du résumé, l'ouverture de la page et l'impression sont dans la skill `grilles` (`.claude/skills/grilles/SKILL.md`) : la lire d'abord. Rien ne s'écrit dans `content/`.

## 1. Arrêter le texte

`$ARGUMENTS` donne un slug ou un texte.

- **Un slug** : les colonnes de la dernière version, sans le 款. D'une pièce longue, le calligraphe choisit la phrase.
- **Un texte** : en traditionnel ; donné en simplifié, le convertir et faire confirmer chaque caractère changé. La commande exige une pièce qui existe : prendre le slug de celle de `content/` qui porte tout le texte, sinon de celle qui porte la première phrase, sinon emprunter `lian-dan`. Seul le texte de la pièce est remplacé : son titre reste en tête de la page à l'écran, pas sur le papier. Le dire au calligraphe quand ce titre n'est pas celui du texte.

Retirer la ponctuation avant de compter. Dans une phrase, un caractère répété garde une place par occurrence. Mais une colonne faite d'un seul caractère, répété ou non, compte pour ce caractère ; les colonnes voisines de ce genre forment une phrase, où le même caractère de suite ne compte qu'une fois : 修修修修修 / 養養養養養 / 虛虛虛虛虛 donne 修養虛, 龍龍龍龍 / 龍龍 / 騰騰騰 donne 龍騰.

Fini quand chaque phrase est écrite en traditionnel, avec son nombre de caractères.

## 2. Choisir la disposition

Une feuille par phrase, N étant son nombre de caractères :

| Disposition | Format | Colonnes de `--texte` | Ce qu'elle montre |
| --- | --- | --- | --- |
| **Par caractère** (d'office) | `[(Nx5)]` | chaque caractère, répété 5 fois | un caractère à travers les cinq pas, de 楷書 en haut à 狂草 en bas |
| **Par pas** | `[(5xN)]` | la phrase entière, répétée 5 fois | l'élan de la phrase dans chaque pas, de 楷書 à droite à 狂草 à gauche |

Passer à **par pas** quand le calligraphe le demande, ou veut travailler l'enchaînement des caractères.

N va jusqu'à 7 dans la disposition par caractère, jusqu'à 8 par pas : au-delà, le carreau passe sous 33 mm. Couper alors la phrase sur plusieurs feuilles, là où elle respire.

Fini quand chaque feuille a sa phrase, sa disposition et un N dans cette limite.

## 3. Générer

Deux phrases par caractère, une feuille chacune, qu'aucune pièce ne porte :

```sh
pnpm grilles lian-dan \
  --texte '上上上上上/善善善善善/若若若若若/水水水水水/知知知知知/足足足足足/常常常常常/樂樂樂樂樂' \
  --format '[(4x5), (4x5)]' \
  --out grilles/shang-shan-ruo-shui-5pas.html
```

Par pas sur plusieurs feuilles, les cinq colonnes de la première phrase viennent avant celles de la seconde.

- `--out` est toujours donné, en `grilles/<slug, ou pinyin de la première phrase si la pièce est empruntée>-5pas.html`, depuis la racine du checkout : sans lui, la page remplace la grille de la pièce.
- Comparer les deux dispositions demande deux pages, `-5pas-par-caractere` et `-5pas-par-pas` : `--texte` vaut pour tous les formats d'une page.

Fini quand le résumé dit que les colonnes « tombent une à une » et donne à chaque feuille un carreau d'au moins 33 mm.

## 4. Remettre

Remettre la page comme l'étape 4 de `grilles`, en y ajoutant :

- l'ordre des pas sur la feuille, selon la disposition ;
- le conseil d'écrire sur la grille seule, avec le 九宮格 au besoin : le modèle est toujours en 楷書, son calque n'aide que le premier pas. Ajouter `?caracteres=masques` au lien `file://` l'ouvre caractères masqués.

Fini quand le calligraphe a la commande qui ouvre chaque page et l'ordre des pas.
