---
title: "Fiche NSI – Les arbres binaires"
niveau: Tle
theme: "Structures de données"
programme: [nsi-tle-2019.structures-de-donnees.arbres, nsi-tle-2019.algorithmique.arbres-binaires]
ordre: 12
remplie: true
resume: "Définition récursive, vocabulaire sur un arbre dessiné (racine, feuille, sous-arbres, taille, hauteur, profondeur), taille et hauteur récursives déroulées, les quatre parcours, l'ABR en bref, et quatre automatismes corrigés."
mots_cles: [arbre, arbre binaire, nœud, racine, feuille, nœud interne, sous-arbre, enfant, parent, arête, taille, hauteur, profondeur, convention, encadrement, récursivité, récursif, cas de base, parcours, préfixe, infixe, suffixe, largeur, file, ABR, arbre binaire de recherche, Noeud, ArbreBinaire]
---

<section class="essentiel">
<h2>L'essentiel en 6 lignes</h2>
<ol>
<li>Un <strong>arbre binaire</strong> est <strong>vide</strong>, ou un <strong>nœud</strong> : une valeur et deux sous-arbres, eux-mêmes arbres binaires.</li>
<li><strong>Taille</strong> : nombre de nœuds. <strong>Hauteur</strong> : arêtes du plus long chemin racine-feuille.</li>
<li>Nœud seul : hauteur <strong>0</strong> ; arbre vide : <strong>−1</strong> (cours).</li>
<li><strong>Récursivité</strong> : cas de base l'arbre vide, puis deux appels.</li>
<li>Parcours <strong>préfixe</strong>, <strong>infixe</strong>, <strong>suffixe</strong> ; <strong>en largeur</strong> (une file).</li>
<li><strong>ABR</strong> : à gauche plus petit, à droite plus grand ; infixe trié.</li>
</ol>
</section>

<section>
<h2>Le vocabulaire sur un dessin</h2>
<svg class="schema" viewBox="0 0 300 158" width="300" height="158" role="img" aria-label="L'arbre de référence. A est la racine. A a pour enfant gauche B et pour enfant droit C. B a pour enfants D et E. E a un enfant gauche, G. C a un enfant droit, F. Les feuilles D, G et F sont grisées. Un cadre en tirets entoure le sous-arbre gauche de A (B, D, E, G), un autre son sous-arbre droit (C, F). À gauche, la profondeur de chaque niveau, de 0 à 3, et une flèche : hauteur 3.">
<g fill="none" stroke="#1f2328" stroke-width="1.1" stroke-dasharray="4 3"><rect x="58" y="40" width="114" height="102" rx="10"/><rect x="216" y="40" width="74" height="68" rx="10"/></g>
<g stroke="#306998" stroke-width="1.6"><line x1="170" y1="20" x2="106" y2="56"/><line x1="170" y1="20" x2="240" y2="56"/><line x1="106" y1="56" x2="80" y2="92"/><line x1="106" y1="56" x2="140" y2="92"/><line x1="140" y1="92" x2="115" y2="128"/><line x1="240" y1="56" x2="268" y2="92"/></g>
<g stroke="#306998" stroke-width="1.6"><circle cx="170" cy="20" r="11.5" fill="#fff"/><circle cx="106" cy="56" r="11.5" fill="#fff"/><circle cx="240" cy="56" r="11.5" fill="#fff"/><circle cx="140" cy="92" r="11.5" fill="#fff"/><circle cx="80" cy="92" r="11.5" fill="#d6d9de"/><circle cx="115" cy="128" r="11.5" fill="#d6d9de"/><circle cx="268" cy="92" r="11.5" fill="#d6d9de"/></g>
<g font-family="Lato, Arial, sans-serif" font-size="13" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="170" y="25">A</text><text x="106" y="61">B</text><text x="240" y="61">C</text><text x="80" y="97">D</text><text x="140" y="97">E</text><text x="115" y="133">G</text><text x="268" y="97">F</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="12" fill="#1f2328"><text x="186" y="17">racine</text><text x="207" y="34">arête</text><text x="130" y="132">feuille</text><text x="115" y="155" text-anchor="middle">sous-arbre gauche de A</text><text x="253" y="120" text-anchor="middle">sous-arbre</text><text x="253" y="132" text-anchor="middle">droit de A</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="11.5" text-anchor="middle" fill="#1f2328"><text x="10" y="24">0</text><text x="10" y="60">1</text><text x="10" y="96">2</text><text x="10" y="132">3</text><text x="12" y="155">prof.</text></g>
<g stroke="#1f2328" stroke-width="1.2" fill="none"><path d="M28 22 V126"/><path d="M24 28 L28 21 L32 28"/><path d="M24 120 L28 127 L32 120"/></g>
<text x="42" y="74" font-family="Lato, Arial, sans-serif" font-size="11.5" fill="#1f2328" text-anchor="middle" transform="rotate(-90 42 74)">hauteur 3</text>
</svg>
<ul>
<li><strong>Feuilles</strong> D, G, F ; <strong>nœuds internes</strong> A, B, C, E ; B : <strong>enfant gauche</strong> de A ; C : un seul enfant, droit. <strong>Taille</strong> 7 ; <strong>profondeur</strong> de E : 2 ; <strong>hauteur</strong> 3 (A, B, E, G ; 4 si le sujet compte les nœuds).</li>
<li>Usages : dossiers d'un disque, arbre généalogique, page web, expression (3 + 4) × 2.</li>
<li><strong>Encadrement</strong> : <em>h</em> + 1 ≤ <em>n</em> ≤ 2<sup><em>h</em>+1</sup> − 1 (ici 4 ≤ 7 ≤ 15). Filiforme : <em>h</em> = <em>n</em> − 1 ; équilibré : <em>h</em> ≈ log<sub>2</sub>(<em>n</em>).</li>
</ul>
</section>

<section class="exemple">
<h2>Un arbre est récursif</h2>
<p>Vide : <code>None</code> ; nœud : <code>Noeud</code> (ou <code>ArbreBinaire</code>).</p>
<pre><code class="language-python">class Noeud:
    def __init__(self, valeur, g=None, d=None):
        self.valeur = valeur
        self.gauche = g    # sous-arbre gauche
        self.droit = d     # sous-arbre droit

def taille(a):
    if a is None:          # cas de base
        return 0
    g = taille(a.gauche)   # appel à gauche
    d = taille(a.droit)    # appel à droite
    return 1 + g + d       # on combine

def hauteur(a):
    if a is None:
        return -1          # convention du cours
    g = hauteur(a.gauche)
    d = hauteur(a.droit)
    return 1 + max(g, d)

B = Noeud("B", Noeud("D"), Noeud("E", Noeud("G")))
a = Noeud("A", B, Noeud("C", None, Noeud("F")))
</code></pre>
<table>
<thead><tr><th>Nœud</th><th>taille = 1 + g + d</th><th>hauteur = 1 + max(g, d)</th></tr></thead>
<tbody>
<tr><td>D, G, F</td><td>1&#xa0;+&#xa0;0&#xa0;+&#xa0;0&#xa0;=&#xa0;1</td><td>1&#xa0;+ max(−1,−1)&#xa0;=&#xa0;0</td></tr>
<tr><td>E</td><td>1&#xa0;+&#xa0;1&#xa0;+&#xa0;0&#xa0;=&#xa0;2</td><td>1&#xa0;+ max(0,−1)&#xa0;=&#xa0;1</td></tr>
<tr><td>B</td><td>1&#xa0;+&#xa0;1&#xa0;+&#xa0;2&#xa0;=&#xa0;4</td><td>1&#xa0;+ max(0,1)&#xa0;=&#xa0;2</td></tr>
<tr><td>C</td><td>1&#xa0;+&#xa0;0&#xa0;+&#xa0;1&#xa0;=&#xa0;2</td><td>1&#xa0;+ max(−1,0)&#xa0;=&#xa0;1</td></tr>
<tr><td>A</td><td>1&#xa0;+&#xa0;4&#xa0;+&#xa0;2&#xa0;=&#xa0;<strong>7</strong></td><td>1&#xa0;+ max(2,1)&#xa0;=&#xa0;<strong>3</strong></td></tr>
</tbody>
</table>
</section>

<section class="exemple">
<h2>Les quatre parcours de l'arbre</h2>
<table>
<thead><tr><th>Parcours</th><th>Ordre</th><th>Résultat</th></tr></thead>
<tbody>
<tr><td>préfixe</td><td>racine, gauche, droit</td><td>A&#xa0;B&#xa0;D&#xa0;E&#xa0;G&#xa0;C&#xa0;F</td></tr>
<tr><td>infixe</td><td>gauche, racine, droit</td><td>D&#xa0;B&#xa0;G&#xa0;E&#xa0;A&#xa0;C&#xa0;F</td></tr>
<tr><td>suffixe</td><td>gauche, droit, racine</td><td>D&#xa0;G&#xa0;E&#xa0;B&#xa0;F&#xa0;C&#xa0;A</td></tr>
<tr><td>en largeur</td><td>niveau par niveau</td><td>A&#xa0;B&#xa0;C&#xa0;D&#xa0;E&#xa0;F&#xa0;G</td></tr>
</tbody>
</table>
<pre data-suite><code class="language-python">def infixe(a):
    if a is None:
        return []
    g = infixe(a.gauche)
    d = infixe(a.droit)
    return g + [a.valeur] + d
</code></pre>
<p>Préfixe : <code>[a.valeur] + g + d</code> ; suffixe : <code>g + d + [a.valeur]</code>. Largeur : une <strong>file</strong>.</p>
</section>

<section>
<h2>Et si l'arbre est ordonné ? L'ABR</h2>
<svg class="schema" viewBox="0 0 230 84" width="230" height="84" role="img" aria-label="Un arbre binaire de recherche : racine 12 ; à gauche 5, qui a pour enfants 2 et 9 ; à droite 18, qui a pour enfant gauche 15. Le chemin 12, 5, 9 est en trait épais : c'est la recherche de 9.">
<g stroke="#306998" stroke-width="1.6"><line x1="130" y1="14" x2="185" y2="42"/><line x1="185" y1="42" x2="160" y2="70"/><line x1="85" y1="42" x2="60" y2="70"/></g>
<g stroke="#1f2328" stroke-width="3.4"><line x1="130" y1="14" x2="85" y2="42"/><line x1="85" y1="42" x2="110" y2="70"/></g>
<g fill="#fff" stroke="#306998" stroke-width="1.6"><circle cx="130" cy="14" r="11.5"/><circle cx="85" cy="42" r="11.5"/><circle cx="185" cy="42" r="11.5"/><circle cx="60" cy="70" r="11.5"/><circle cx="110" cy="70" r="11.5"/><circle cx="160" cy="70" r="11.5"/></g>
<g font-family="Lato, Arial, sans-serif" font-size="12" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="130" y="18">12</text><text x="85" y="46">5</text><text x="185" y="46">18</text><text x="60" y="74">2</text><text x="110" y="74">9</text><text x="160" y="74">15</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="11.5" fill="#1f2328"><text x="2" y="14">chercher 9 :</text><text x="2" y="27">9 &lt; 12, à gauche</text><text x="2" y="53">9 &gt; 5,</text><text x="2" y="66">à droite</text></g>
</svg>
<ul>
<li>Pour <strong>chaque</strong> nœud : plus petit dans tout le sous-arbre gauche, plus grand dans tout le droit. Infixe : 2&#xa0;5&#xa0;9&#xa0;12&#xa0;15&#xa0;18.</li>
<li>Rechercher, insérer : un seul côté par nœud, au plus <em>h</em> + 1 comparaisons (filiforme : <em>n</em>). Code : <a href="../abr/">fiche ABR</a>.</li>
</ul>
</section>

<section class="erreurs">
<h2>Erreurs fréquentes</h2>
<ul>
<li>Confondre <strong>taille</strong> (nœuds : 7) et <strong>hauteur</strong> (arêtes : 3).</li>
<li>Oublier le cas de base : <code>AttributeError</code> sur <code>None</code>.</li>
<li>Mélanger les conventions : hauteur décalée de 1.</li>
<li>N'écrire qu'un appel : une partie de l'arbre n'est pas vue.</li>
<li>Ordre : racine avant (<strong>pré</strong>), au milieu (<strong>in</strong>), après (<strong>suf</strong>).</li>
</ul>
</section>

<section class="retenir">
<h2>À retenir : une fonction, trois temps</h2>
<table>
<thead><tr><th>Fonction</th><th>Vide</th><th>Sinon : on combine <code>g</code> et <code>d</code></th></tr></thead>
<tbody>
<tr><td><code>taille</code></td><td><code>0</code></td><td><code>1 + g + d</code></td></tr>
<tr><td><code>hauteur</code></td><td><code>-1</code></td><td><code>1 + max(g, d)</code></td></tr>
<tr><td><code>somme</code></td><td><code>0</code></td><td><code>a.valeur + g + d</code></td></tr>
<tr><td><code>infixe</code></td><td><code>[]</code></td><td><code>g + [a.valeur] + d</code></td></tr>
<tr><td><code>rechercher</code></td><td><code>False</code></td><td>ABR : un seul appel, d'un côté</td></tr>
</tbody>
</table>
</section>

<section class="eclair">
<h2>Je m'entraîne : 4 automatismes</h2>
<ol>
<li>ABR dessiné : taille, hauteur et feuilles ?</li>
<li>Où va 7 si on l'insère dans cet ABR ?</li>
<li>Si 9 devient 13, est-ce encore un ABR ?</li>
<li>Arbre A : parcours suffixe de son sous-arbre gauche ?</li>
</ol>
<p><strong>Pour aller au bout</strong> : <a href="https://babash.github.io/quizz-nsi/revision.html?cours=arbres-binaires">cours-quiz</a>, <a href="https://babash.github.io/Babash-NSI-SNT/nsi-terminale/fichiers/arbres-binaires-exercices-terminale/arbre/">TD</a> et <a href="https://babash.github.io/Babash-NSI-SNT/nsi-terminale/fichiers/td-bac-arbres/">TD type bac</a> « Arbres binaires » ; <a href="../recursivite/">fiche récursivité</a>.</p>
<details class="reponse"><summary>Réponses</summary>
<div class="a-l-envers"><ol>
<li>Taille 6, hauteur 2, feuilles 2, 9 et 15.</li>
<li>7 &lt; 12, à gauche ; 7 &gt; 5, à droite ; 7 &lt; 9 : enfant gauche de 9.</li>
<li>Non : 13 &gt; 12, mais il est dans le sous-arbre gauche de 12.</li>
<li>D G E B.</li>
</ol></div>
</details>
</section>
