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
<li>La <strong>taille</strong> est le nombre de nœuds. La <strong>hauteur</strong> compte les arêtes du plus long chemin de la racine à une feuille.</li>
<li>Un nœud seul a une hauteur <strong>0</strong> ; l'arbre vide, <strong>−1</strong>.</li>
<li>Une fonction sur un arbre est <strong>récursive</strong>, avec deux appels.</li>
<li>Dans un <strong>ABR</strong>, le parcours infixe donne les valeurs triées.</li>
</ol>
</section>

<section>
<h2>Le vocabulaire sur l'arbre A</h2>
<svg class="schema" viewBox="0 0 300 158" width="300" height="158" role="img" aria-label="L'arbre de référence. A est la racine. A a pour enfant gauche B et pour enfant droit C. B a pour enfants D et E. E a un enfant gauche, G. C a un enfant droit, F. Les feuilles D, G et F sont grisées. Un cadre en tirets entoure le sous-arbre gauche de A (B, D, E, G), un autre son sous-arbre droit (C, F). À gauche, la profondeur de chaque niveau, de 0 à 3, et une flèche : hauteur 3.">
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
<li>Une <strong>feuille</strong> n'a pas d'enfant : D, G, F. Les autres nœuds sont <strong>internes</strong>.</li>
<li>B est l'<strong>enfant gauche</strong> de A ; A est le <strong>parent</strong> de B.</li>
<li>La <strong>profondeur</strong> de E est 2 : deux arêtes la séparent de la racine.</li>
<li>La taille vaut 7. La hauteur vaut 3 : c'est le chemin A, B, E, G.</li>
<li>On range en arbre des dossiers ou une famille. Une expression comme (3 + 4) × 2 est un arbre binaire.</li>
<li><strong>Encadrement</strong> : <em>h</em> + 1 ≤ <em>n</em> ≤ 2<sup><em>h</em>+1</sup> − 1 (ici 4 ≤ 7 ≤ 15). Un arbre filiforme a <em>h</em> = <em>n</em> − 1 ; un arbre équilibré, <em>h</em> ≈ log<sub>2</sub>(<em>n</em>).</li>
</ul>
</section>

<section class="exemple">
<h2>Un arbre est récursif</h2>
<p>L'arbre vide est <code>None</code>. Un nœud est un objet <code>Noeud</code> (appelé <code>ArbreBinaire</code> dans certains TD).</p>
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

<p>Le code suit le même patron, avec <code>[]</code> pour l'arbre vide. L'infixe renvoie <code>g + [a.valeur] + d</code> ; la racine passe devant (préfixe) ou derrière (suffixe).</p>
<p><strong>En largeur</strong>, on utilise une file. On enfile la racine. Tant que la file n'est pas vide, on défile un nœud, on note sa valeur et on enfile ses sous-arbres non vides.</p>
</section>

<section>
<h2>Et si l'arbre est ordonné ? L'ABR</h2>
<svg class="schema" viewBox="0 0 170 74" width="170" height="74" role="img" aria-label="Un arbre binaire de recherche : racine 12 ; à gauche 5, qui a pour enfants 2 et 9 ; à droite 18, qui a pour enfant gauche 15. Le chemin 12, 5, 9 est en trait épais : c'est la recherche de 9.">
<g stroke="#306998" stroke-width="1.6"><line x1="85" y1="12" x2="140" y2="37"/><line x1="140" y1="37" x2="115" y2="62"/><line x1="40" y1="37" x2="15" y2="62"/></g>
<g stroke="#1f2328" stroke-width="3.4"><line x1="85" y1="12" x2="40" y2="37"/><line x1="40" y1="37" x2="65" y2="62"/></g>
<g fill="#fff" stroke="#306998" stroke-width="1.6"><circle cx="85" cy="12" r="11"/><circle cx="40" cy="37" r="11"/><circle cx="140" cy="37" r="11"/><circle cx="15" cy="62" r="11"/><circle cx="65" cy="62" r="11"/><circle cx="115" cy="62" r="11"/></g>
<g font-family="Lato, Arial, sans-serif" font-size="12" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="85" y="16">12</text><text x="40" y="41">5</text><text x="140" y="41">18</text><text x="15" y="66">2</text><text x="65" y="66">9</text><text x="115" y="66">15</text></g>
</svg>
<ul>
<li>Pour <strong>chaque</strong> nœud, les valeurs du sous-arbre gauche sont plus petites, celles du sous-arbre droit plus grandes.</li>
<li>Pour chercher 9 (en trait épais), on descend d'un seul côté : on visite au plus <em>h</em> + 1 nœuds. Code : <a href="https://babash.github.io/fiches-nsi/fiches/abr/">fiche des ABR</a>.</li>
</ul>
</section>

<section class="erreurs">
<h2>Erreurs fréquentes</h2>
<ul>
<li>Confondre la <strong>taille</strong> (7 nœuds) et la <strong>hauteur</strong> (3 arêtes).</li>
<li>Oublier le cas de base. Sur l'arbre vide, Python affiche <code>AttributeError: 'NoneType' object has no attribute 'gauche'</code>.</li>
<li>Garder la convention du cours quand le sujet compte les nœuds : la hauteur est décalée de 1.</li>
<li>Se tromper d'ordre : le nom dit où va la racine (<strong>pré</strong>, <strong>in</strong>, <strong>suf</strong>).</li>
</ul>
</section>

<section class="retenir">
<h2>À retenir</h2>
<ul>
<li>Toute fonction sur un arbre suit ce patron : cas de base, deux appels, on combine. La somme renvoie <code>0</code> pour l'arbre vide, sinon <code>a.valeur + g + d</code>.</li>
<li>Au bac, on dit aussi « fils », « SAG » et « SAD », « étiquette ». Une fonction peut être une méthode : on teste <code>self.sag != None</code> avant d'appeler <code>self.sag.niveau()</code>. Ou on reçoit une interface : <code>est_vide(arbre)</code>, <code>arbre_gauche(arbre)</code>.</li>
</ul>
</section>

<section class="eclair">
<h2>Je m'entraîne</h2>
<ol>
<li>ABR dessiné : déroule <code>hauteur</code> depuis les feuilles. Que renvoie-t-elle ?</li>
<li>Donne le parcours préfixe de cet ABR.</li>
<li>Où va 7 si on l'insère dans cet ABR ?</li>
<li>Si 9 devient 13, est-ce encore un ABR ?</li>
</ol>
<p><strong>Pour aller au bout</strong> (babash.github.io/Babash-NSI-SNT) : le <a href="https://babash.github.io/quizz-nsi/revision.html?cours=arbres-binaires">cours-quiz</a>, le <a href="https://babash.github.io/Babash-NSI-SNT/nsi-terminale/fichiers/arbres-binaires-exercices-terminale/arbre/">TD</a> et le <a href="https://babash.github.io/Babash-NSI-SNT/nsi-terminale/fichiers/td-bac-arbres/">TD type bac</a> « Arbres binaires ».</p>
<details class="reponse"><summary>Réponses</summary>
<div class="a-l-envers"><ol>
<li>Feuilles : 0. Nœuds 5 et 18 : 1. Racine : 1 + max(1, 1) = 2.</li>
<li>12 5 2 9 18 15.</li>
<li>7 &lt; 12, à gauche ; 7 &gt; 5, à droite ; 7 &lt; 9 : enfant gauche de 9.</li>
<li>Non : 13 &gt; 12, mais 13 serait dans le sous-arbre gauche de 12.</li>
</ol></div>
</details>
</section>
