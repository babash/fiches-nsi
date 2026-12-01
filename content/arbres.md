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
<h2>L'essentiel</h2>
<ol>
<li>Un <strong>arbre binaire</strong> est <strong>vide</strong>, ou c'est un <strong>nœud</strong> : une valeur et deux sous-arbres, qui sont eux-mêmes des arbres binaires.</li>
<li>La <strong>taille</strong> est le nombre de nœuds. La <strong>hauteur</strong> compte les arêtes du plus long chemin de la racine à une feuille : <strong>0</strong> pour un nœud seul, <strong>−1</strong> pour l'arbre vide.</li>
<li>Taille, hauteur et parcours <strong>récursifs</strong> font deux appels.</li>
</ol>
</section>

<section>
<h2>Le vocabulaire sur l'arbre A</h2>
<svg class="schema" viewBox="0 0 300 158" width="276" height="145" role="img" aria-label="L'arbre de référence. A est la racine. A a pour enfant gauche B et pour enfant droit C. B a pour enfants D et E. E a un enfant gauche, G. C a un enfant droit, F. Les feuilles D, G et F sont grisées. Un cadre en tirets entoure le sous-arbre gauche de A (B, D, E, G), un autre son sous-arbre droit (C, F). À gauche, la profondeur de chaque niveau, de 0 à 3, et une flèche : hauteur 3.">
<g fill="none" stroke="#1f2328" stroke-width="1.1" stroke-dasharray="4 3"><rect x="58" y="40" width="114" height="102" rx="10"/><rect x="216" y="40" width="74" height="68" rx="10"/></g>
<g stroke="#306998" stroke-width="1.6"><line x1="170" y1="20" x2="106" y2="56"/><line x1="170" y1="20" x2="240" y2="56"/><line x1="106" y1="56" x2="80" y2="92"/><line x1="106" y1="56" x2="140" y2="92"/><line x1="140" y1="92" x2="115" y2="128"/><line x1="240" y1="56" x2="268" y2="92"/></g>
<g stroke="#306998" stroke-width="1.6"><circle cx="170" cy="20" r="11.5" fill="#fff"/><circle cx="106" cy="56" r="11.5" fill="#fff"/><circle cx="240" cy="56" r="11.5" fill="#fff"/><circle cx="140" cy="92" r="11.5" fill="#fff"/><circle cx="80" cy="92" r="11.5" fill="#d6d9de"/><circle cx="115" cy="128" r="11.5" fill="#d6d9de"/><circle cx="268" cy="92" r="11.5" fill="#d6d9de"/></g>
<g font-family="Lato, Arial, sans-serif" font-size="13" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="170" y="25">A</text><text x="106" y="61">B</text><text x="240" y="61">C</text><text x="80" y="97">D</text><text x="140" y="97">E</text><text x="115" y="133">G</text><text x="268" y="97">F</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="12" fill="#1f2328"><text x="186" y="17">racine</text><text x="207" y="34">arête</text><text x="130" y="132">feuille</text><text x="115" y="155" text-anchor="middle">sous-arbre gauche de A</text><text x="253" y="120" text-anchor="middle">sous-arbre</text><text x="253" y="132" text-anchor="middle">droit de A</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="11.5" text-anchor="middle" fill="#1f2328"><text x="18" y="24">0</text><text x="18" y="60">1</text><text x="18" y="96">2</text><text x="18" y="132">3</text></g>
<text x="9" y="78" font-family="Lato, Arial, sans-serif" font-size="11.5" fill="#1f2328" text-anchor="middle" transform="rotate(-90 9 78)">profondeur</text>
<g stroke="#1f2328" stroke-width="1.2" fill="none"><path d="M32 22 V126"/><path d="M28 28 L32 21 L36 28"/><path d="M28 120 L32 127 L36 120"/></g>
<text x="46" y="74" font-family="Lato, Arial, sans-serif" font-size="11.5" fill="#1f2328" text-anchor="middle" transform="rotate(-90 46 74)">hauteur 3</text>
</svg>
<ul>
<li>D, G et F n'ont pas d'enfant : ce sont les <strong>feuilles</strong>.</li>
<li>B est l'<strong>enfant gauche</strong> de A ; A est le <strong>parent</strong> de B.</li>
<li>La <strong>profondeur</strong> de E est 2 (deux arêtes depuis la racine).</li>
<li>L'expression (3 + 4) × 2 se représente par un arbre binaire.</li>
<li><strong>Encadrement</strong> : <em>h</em> + 1 ≤ <em>n</em> ≤ 2<sup><em>h</em>+1</sup> − 1 (ici 4 ≤ 7 ≤ 15).</li>
</ul>
</section>

<section class="exemple">
<h2>Un arbre est récursif</h2>
<p>L'arbre vide est <code>None</code> ; un nœud est un objet <code>Noeud</code> (ou <code>ArbreBinaire</code>). <code>Noeud(3)</code> est une feuille ; <code>Noeud(5, Noeud(3), Noeud(8))</code> a pour racine 5 et pour feuilles 3 et 8.</p>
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
</code></pre>
<p><strong>Déroulé</strong> (taille, hauteur), des feuilles à la racine : D, G, F : 1 et 0 ; E : 1&#xa0;+&#xa0;1&#xa0;+&#xa0;0&#xa0;=&#xa0;2 et 1&#xa0;+&#xa0;max(0,&#xa0;−1)&#xa0;=&#xa0;1 ; B : 4 et 2 ; C : 2 et 1 ; A : 1&#xa0;+&#xa0;4&#xa0;+&#xa0;2&#xa0;=&#xa0;7 et 1&#xa0;+&#xa0;max(2,&#xa0;1)&#xa0;=&#xa0;3.</p>
</section>

<section>
<h2>Et si l'arbre est ordonné ? L'ABR</h2>
<svg class="schema" viewBox="0 0 170 64" width="170" height="64" role="img" aria-label="Un arbre binaire de recherche : racine 12 ; à gauche 5, qui a pour enfants 2 et 9 ; à droite 18, qui a pour enfant gauche 15. Le chemin 12, 5, 9 est en trait épais : c'est la recherche de 9.">
<g stroke="#306998" stroke-width="1.6"><line x1="85" y1="11" x2="140" y2="32"/><line x1="140" y1="32" x2="115" y2="53"/><line x1="40" y1="32" x2="15" y2="53"/></g>
<g stroke="#1f2328" stroke-width="3.4"><line x1="85" y1="11" x2="40" y2="32"/><line x1="40" y1="32" x2="65" y2="53"/></g>
<g fill="#fff" stroke="#306998" stroke-width="1.6"><circle cx="85" cy="11" r="10"/><circle cx="40" cy="32" r="10"/><circle cx="140" cy="32" r="10"/><circle cx="15" cy="53" r="10"/><circle cx="65" cy="53" r="10"/><circle cx="115" cy="53" r="10"/></g>
<g font-family="Lato, Arial, sans-serif" font-size="12" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="85" y="15">12</text><text x="40" y="36">5</text><text x="140" y="36">18</text><text x="15" y="57">2</text><text x="65" y="57">9</text><text x="115" y="57">15</text></g>
</svg>
<ul>
<li>Pour <strong>chaque</strong> nœud, le sous-arbre gauche a des valeurs plus petites, le droit des plus grandes : l'infixe est trié.</li>
<li>Pour chercher 9 (trait épais), on descend d'un seul côté. Le code : voir la fiche des ABR.</li>
</ul>
</section>

<section class="exemple">
<h2>Les quatre parcours de l'arbre</h2>
<table>
<thead><tr><th>Parcours</th><th>Ordre</th><th>Résultat</th></tr></thead>
<tbody>
<tr><td>préfixe</td><td>racine, gauche, droit</td><td>A&#xa0;[B&#xa0;D&#xa0;E&#xa0;G]&#xa0;[C&#xa0;F]</td></tr>
<tr><td>infixe</td><td>gauche, racine, droit</td><td>[D&#xa0;B&#xa0;G&#xa0;E]&#xa0;A&#xa0;[C&#xa0;F]</td></tr>
<tr><td>suffixe</td><td>gauche, droit, racine</td><td>[D&#xa0;G&#xa0;E&#xa0;B]&#xa0;[F&#xa0;C]&#xa0;A</td></tr>
<tr><td>en largeur</td><td>niveau par niveau</td><td>A&#xa0;B&#xa0;C&#xa0;D&#xa0;E&#xa0;F&#xa0;G</td></tr>
</tbody>
</table>
<p>Un crochet est un sous-arbre, parcouru avec la même règle. <strong>Méthode des contours</strong> : on fait le tour de l'arbre par la gauche, depuis la racine.</p>
<svg class="schema" viewBox="0 0 290 162" width="260" height="145" role="img" aria-label="La méthode des contours sur l'arbre A : un trait en pointillés fléché part de la racine, fait le tour de l'arbre par la gauche et revient à droite de la racine. Il passe à gauche, dessous, puis à droite de chaque nœud, et aussi par le côté vide de C et de E. Sur le nœud B, les trois passages sont marqués : 1 à gauche (préfixe), 2 dessous (infixe), 3 à droite (suffixe).">
<defs><marker id="fleche-contour" viewBox="0 0 8 8" refX="4" refY="4" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0 L8 4 L0 8 z" fill="#1f2328"/></marker></defs>
<path d="M144 4 L130 22 L70 60 L38 98 L44 112 L58 118 L72 112 L78 98 L90 80 L102 98 L80 136 L86 150 L100 156 L114 150 L120 136 L122 118 L136 112 L142 98 L110 60 L150 42 L192 60 L198 74 L212 80 L224 98 L230 112 L244 118 L258 112 L264 98 L232 60 L170 22 L156 4" fill="none" stroke="#1f2328" stroke-width="1.2" stroke-dasharray="3 2.5" stroke-linejoin="round" marker-mid="url(#fleche-contour)" marker-end="url(#fleche-contour)"/>
<g stroke="#306998" stroke-width="1.6"><line x1="150" y1="22" x2="90" y2="60"/><line x1="150" y1="22" x2="212" y2="60"/><line x1="90" y1="60" x2="58" y2="98"/><line x1="90" y1="60" x2="122" y2="98"/><line x1="212" y1="60" x2="244" y2="98"/><line x1="122" y1="98" x2="100" y2="136"/></g>
<g fill="#fff" stroke="#306998" stroke-width="1.6"><circle cx="150" cy="22" r="11"/><circle cx="90" cy="60" r="11"/><circle cx="212" cy="60" r="11"/><circle cx="58" cy="98" r="11"/><circle cx="122" cy="98" r="11"/><circle cx="244" cy="98" r="11"/><circle cx="100" cy="136" r="11"/></g>
<g font-family="Lato, Arial, sans-serif" font-size="13" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="150" y="26.5">A</text><text x="90" y="64.5">B</text><text x="212" y="64.5">C</text><text x="58" y="102.5">D</text><text x="122" y="102.5">E</text><text x="244" y="102.5">F</text><text x="100" y="140.5">G</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="11.5" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="61" y="64">1</text><text x="90" y="97">2</text><text x="117" y="53">3</text></g>
</svg>
<p>On passe près de chaque nœud à sa gauche (1), dessous (2), à sa droite (3). Le préfixe le note au passage 1, l'infixe au 2, le suffixe au 3 ; pour une feuille, les trois se suivent. Si un enfant manque, comme à gauche de C, le contour passe quand même par ce côté vide : c'est là qu'on se trompe.</p>
<pre data-suite><code class="language-python">def infixe(a):
    if a is None:
        return []
    g = infixe(a.gauche)
    d = infixe(a.droit)
    return g + [a.valeur] + d
</code></pre>
<p>Le préfixe met <code>[a.valeur]</code> devant <code>g</code>, le suffixe derrière <code>d</code>.</p>
<p><strong>En largeur</strong> : on enfile la racine. Tant que la file n'est pas vide, on défile un nœud, on note sa valeur, on enfile ses enfants, le gauche d'abord. La file : [A], [B, C], [C, D, E], [D, E, F], [E, F], [F, G], [G].</p>
</section>

<section class="retenir">
<h2>À retenir</h2>
<ul>
<li>Sur le même patron, la somme des valeurs renvoie <code>0</code> pour l'arbre vide, sinon <code>a.valeur + g + d</code> (voir la fiche « La récursivité »).</li>
<li>Si un sujet compte les nœuds, la hauteur a 1 de plus.</li>
<li>Au bac, on lit aussi « fils », « SAG », « SAD », « étiquette ». Une méthode teste <code>self.sag&#xa0;!=&#xa0;None</code> avant <code>self.sag.niveau()</code> ; une interface donne <code>est_vide(arbre)</code>.</li>
</ul>
</section>

<section class="eclair">
<h2>Je m'entraîne</h2>
<ol>
<li>Déroule <code>hauteur</code> sur l'ABR dessiné. Que renvoie-t-elle ?</li>
<li>Donne le parcours préfixe de cet ABR.</li>
<li>Où va 7 si on l'insère dans cet ABR ?</li>
<li>Si 9 devient 13, est-ce encore un ABR ?</li>
</ol>
<details class="reponse"><summary>Réponses</summary>
<div class="a-l-envers"><ol>
<li>2 : feuilles 0 ; 5 et 18 : 1 ; racine 1 + max(1, 1) = 2.</li>
<li>12 5 2 9 18 15.</li>
<li>7 &lt; 12, à gauche ; 7 &gt; 5, à droite ; 7 &lt; 9 : enfant gauche de 9.</li>
<li>Non : 13 est plus grand que 12, mais il serait dans le sous-arbre gauche de 12.</li>
</ol></div>
</details>
</section>
