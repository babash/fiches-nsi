# Guide de rédaction d'une fiche (gabarit commun)

Toutes les fiches suivent le même gabarit : une page A4, deux colonnes, les mêmes encadrés dans le même ordre. Un modèle à copier est dans [exemple-affichage.md](exemple-affichage.md) ; `npm test` vérifie le gabarit et exécute les exemples de code.

## L'en-tête (front matter)

| Champ | Obligatoire | Rôle |
|---|---|---|
| `title` | oui | « Fiche NSI – Le titre » ; « Fiche NSI – » n'est pas affiché sur la fiche |
| `niveau` | oui | `SNT`, `1re` ou `Tle`, ou une liste (`[SNT, 1re]`) : la fiche est rangée sous le premier |
| `theme` | oui | le thème du programme, affiché sur l'accueil et en haut de la fiche ; reprendre exactement celui des autres fiches du même thème |
| `ordre` | oui | la place dans le niveau (progression du programme), unique dans un niveau |
| `resume` | oui | une phrase, affichée sur l'accueil et utilisée par la recherche |
| `mots_cles` | non | des mots pour la recherche (synonymes, mots du code, termes anglais) |
| `programme` | non | les identifiants des contenus du programme (référentiel du site Ressources NSI et SNT) |

## Les encadrés, dans cet ordre

Chaque encadré est un `<section>` avec un titre `<h2>`. Les encadrés obligatoires (essentiel, à retenir, exercice) ont une classe, comme l'encadré facultatif des erreurs ; leur titre écrit et leur style de trait les distinguent aussi en noir et blanc.

1. `<section class="essentiel">` **L'essentiel** : la définition courte et le vocabulaire du programme.
2. `<section>` les opérations ou la syntaxe (un tableau court), si utile.
3. `<section class="exemple">` **Exemple** : un code, puis son affichage (voir plus bas).
4. `<section class="trace">` **Trace**, quand elle aide : un tableau tour par tour.
5. `<section class="erreurs">` **Erreurs fréquentes**, facultatif (règle de l'enseignant du 1/12/2026) : seulement une erreur de Python vraiment très fréquente pour la notion (par exemple `IndexError` sur les tableaux), avec son message exact. Sinon, la place sert à détailler le cœur de la fiche ; une erreur qui sert le cours (comme `RecursionError` pour le cas de base) s'écrit là où elle arrive dans le cours.
6. `<section class="retenir">` **À retenir** : 4 à 6 phrases courtes.
7. `<section class="eclair">` **Exercice éclair** : une question, et sa réponse, écrite à l'envers :

```html
<details class="reponse"><summary>Réponse</summary>
<div class="a-l-envers">La réponse, avec une phrase d'explication.</div>
</details>
```

La fiche s'écrit toujours ainsi, mais la génération (`src/fiches.js`) en fait un bloc toujours visible, titré « Réponse (à l'envers) » et écrit à l'envers en bas de la fiche, à l'écran comme sur papier : rien à déplier (règle de l'enseignant du 1/12/2026 : la fiche se lit sur papier).

Variante en usage dans les fiches des arbres binaires, des ABR et de la récursivité (30/11/2026) : le même `<section class="eclair">` s'intitule **Je m'entraîne** et pose quatre questions numérotées (`<ol>`) ; la réponse s'intitule « Réponses » et les reprend dans le même ordre (`<div class="a-l-envers"><ol>…</ol></div>`).

## Le code et son affichage

```html
<pre><code class="language-python">print(7 // 2)
</code></pre>
<pre class="sortie"><code>3
</code></pre>
```

- Le bloc `sortie` qui suit un code est **l'affichage réel** du programme : `npm test` exécute le code et compare.
- Attributs du `<pre>` du code : `data-suite` (reprend les variables des blocs précédents de la fiche), `data-erreur` (le code doit lever une erreur : finir l'affichage par la dernière ligne du message), `data-entree="15"` (ce que l'élève tape), `data-pas-execute`.
- SQL : `<pre data-base="lycee"><code class="language-sql">`, exécuté sur `tests/bases/lycee.sql` ; affichage : les noms de colonnes, puis une ligne par résultat, séparés par « | ». `data-titre="Résultat"` sur le bloc `sortie` change son étiquette.
- Pas d'émoji (invisibles dans les PDF), 4 espaces d'indentation.
- Une ligne de code ne dépasse pas **46 caractères environ**, indentation comprise : plus longue, elle passerait à la ligne sur papier, et la fin d'un commentaire ressemblerait à du code. La génération mesure chaque ligne et s'arrête sur une ligne trop longue. Mettre un commentaire long sur la ligne d'avant ; couper une liste ou un appel après une virgule. (Les blocs d'affichage peuvent passer à la ligne : ce sont les vrais messages de Python.)
- Écrire `&lt;` pour `<` dans le code.

## Tenir sur une page

- Le texte du PDF est en 9,75 pt (9,5 pt pour une fiche « remplie ») et le code des blocs en 8,25 pt (11 px) : on ne réduit pas la police, on raccourcit le texte. La génération affiche la hauteur de chaque fiche ; une fiche trop haute est signalée, et une fiche qui déborde arrête la publication.
- **Deux sortes de fiches.** La génération affiche le taux de remplissage de chaque colonne de chaque fiche (`[REMPLISSAGE] fiche : gauche …, droite …`).
  - **Fiche ordinaire** (le cas par défaut) : marges de 7, 8 et 17 mm, texte en 9,75 pt (tableaux en 8,6 pt), la colonne de gauche est remplie en premier, le reste va à droite. 400 à 550 mots de texte et 2 ou 3 blocs de code environ.
  - **Fiche remplie** (`remplie: true` dans l'en-tête ; modèle : la fiche des piles et des files, 600 mots environ et 4 à 5 blocs de code ; aussi les fiches des arbres binaires, des ABR et de la récursivité) : elle occupe exactement la page. Ce qui change : marges de 6, 7 et 15 mm (la mention reste à 10 mm du bord) ; texte en 9,5 pt, tableaux compris, interligne 1,25 ; code en 8,25 pt, interligne 1,2 ; encadrés plus serrés ; les deux colonnes sont équilibrées (la suite des encadrés est coupée là où elles sont le plus proches) ; à partir de 95 % de remplissage dans les deux colonnes, les encadrés s'étirent jusqu'au bas de la page.
  - Pour rendre une fiche « remplie » : ajouter `remplie: true`, puis viser 98 à 100 % dans chaque colonne, à 2 % près, en ajoutant ou en retirant une ligne dans la colonne trop courte ou trop longue, ou en découpant un grand encadré en deux (comme « Rechercher : un seul appel » et « Insérer : la clé devient une feuille » dans la fiche des ABR).
  - Seule la mesure du workflow de publication fait foi : il fabrique les PDF avec le Chromium de Puppeteer 5.5 (Chromium 88). Un Chromium récent donne des hauteurs un peu différentes : le 30/11/2026, il réduisait à 98 ou 99 % des fiches qui tiennent sans réduction à la publication.

## Écriture

- Phrases courtes, vocabulaire du programme expliqué, termes anglais traduits (*string*, *stack*).
- Consignes courtes, au tutoiement (« Donne le parcours préfixe de cet ABR. ») ou en question (« Qu'affiche ce programme ? ») ; langage inclusif (« élèves », « Admis·e »).
- Aucun lien dans le corps d'une fiche (règle de l'enseignant du 1/12/2026 : la fiche se lit sur papier) : un renvoi s'écrit en mots (« voir la fiche des ABR »). Un lien qui reviendrait s'écrirait en adresse complète (`https://babash.github.io/fiches-nsi/fiches/abr/`), jamais en chemin relatif (`../abr/`) : les PDF sont fabriqués par un serveur local, où un lien relatif deviendrait `http://localhost:3001/…`, mort dans le PDF publié.
- Contextes de Mayotte quand ils viennent naturellement (communes, barge, pluie), sans cliché ; données fictives signalées.
- Schémas : SVG écrits à la main, dans la fiche, avec `class="schema"`, `role="img"` et un `aria-label` qui les décrit. Aucune image d'origine inconnue.
