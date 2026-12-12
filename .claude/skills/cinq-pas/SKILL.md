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
- **Un texte** : en traditionnel ; donné en simplifié, le convertir et faire confirmer chaque caractère changé. Si une pièce de `content/` le porte, prendre son slug. Sinon, la commande exigeant une pièce qui existe, emprunter `lian-dan` : seul son texte est remplacé, et son titre, 煉丹, reste en tête de la page à l'écran, pas sur le papier. Le dire au calligraphe.

Retirer la ponctuation avant de compter. Un caractère répété garde une place par occurrence.

Fini quand chaque phrase est écrite en traditionnel, avec son nombre de caractères.

## 2. Choisir la disposition

Une feuille par phrase, N étant son nombre de caractères :

| Disposition | Format | Colonnes de `--texte` | Ce qu'elle montre |
| --- | --- | --- | --- |
| **Par caractère** (d'office) | `[(Nx5)]` | chaque caractère, répété 5 fois | un caractère à travers les cinq pas, de 楷書 en haut à 狂草 en bas |
| **Par pas** | `[(5xN)]` | la phrase entière, répétée 5 fois | l'élan de la phrase dans chaque pas, de 楷書 à droite à 狂草 à gauche |

Passer à **par pas** quand le calligraphe le demande, ou veut travailler l'enchaînement des caractères.

Le carreau, en mm, selon N :

| N             | 1 à 3 | 4    | 5   | 6 et 7 | 8    | 9    | 10   |
| ------------- | ----- | ---- | --- | ------ | ---- | ---- | ---- |
| Par caractère | 53,4  | 42,5 | 36  | 36     | 32,1 | 28,6 | 25,7 |
| Par pas       | 51,4  | 45   | 36  | 34     | 33,4 | 29,7 | 26,7 |

Sous 33 mm, couper la phrase sur plusieurs feuilles, là où elle respire.

Fini quand chaque feuille a sa phrase, sa disposition et un carreau d'au moins 33 mm.

## 3. Générer

Deux phrases par caractère, une feuille chacune, sur la pièce empruntée :

```sh
pnpm grilles lian-dan \
  --texte '行行行行行/住住住住住/坐坐坐坐坐/臥臥臥臥臥/傳傳傳傳傳/不不不不不/習習習習習/乎乎乎乎乎' \
  --format '[(4x5), (4x5)]' \
  --out grilles/xing-zhu-zuo-wo-5pas.html
```

Par pas sur plusieurs feuilles, les cinq colonnes de la première phrase viennent avant celles de la seconde.

- `--out` est toujours donné, en `grilles/<slug ou pinyin du texte>-5pas.html`, depuis la racine du checkout : sans lui, la page remplace la grille de la pièce.
- Comparer les deux dispositions demande deux pages, `-5pas-par-caractere` et `-5pas-par-pas` : `--texte` vaut pour tous les formats d'une page.

Fini quand le résumé dit que les colonnes « tombent une à une » et donne le carreau attendu pour chaque feuille.

## 4. Remettre

Remettre la page comme l'étape 4 de `grilles`, en y ajoutant :

- l'ordre des pas sur la feuille, selon la disposition ;
- le conseil d'écrire sur la grille seule, avec le 九宮格 au besoin : le modèle est toujours en 楷書, son calque n'aide que le premier pas. La page s'ouvre caractères affichés ; ajouter `?caracteres=masques` au lien `file://` l'ouvre sur la grille seule.

Fini quand le calligraphe a la commande qui ouvre chaque page et l'ordre des pas.
