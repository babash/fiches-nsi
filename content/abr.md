---
title: "Fiche NSI – Les arbres binaires de recherche"
niveau: Tle
theme: "Algorithmique"
programme: nsi-tle-2019.algorithmique.arbres-binaires
ordre: 50
remplie: true
resume: "La propriété d'un ABR, la recherche et l'insertion d'une clé écrites récursivement, le minimum, le parcours infixe trié, le coût lié à la hauteur et le cas filiforme."
mots_cles: [ABR, arbre binaire de recherche, clé, recherche, insertion, minimum, maximum, parcours infixe, récursivité, hauteur, équilibré, filiforme, coût, logarithmique]
---

<section class="essentiel">
<h2>L'essentiel</h2>
<p>Un <strong>arbre binaire de recherche</strong> (ABR) est un arbre binaire (voir la fiche « Les arbres binaires ») où, pour <strong>chaque</strong> nœud :</p>
<ul>
<li>toutes les clés du sous-arbre <strong>gauche</strong> sont <strong>plus petites</strong> que la sienne ;</li>
<li>toutes les clés du sous-arbre <strong>droit</strong> sont <strong>plus grandes</strong>.</li>
</ul>
<svg class="schema" viewBox="0 0 230 84" width="230" height="84" role="img" aria-label="Un arbre binaire de recherche : racine 12 ; à gauche 5, qui a pour enfants 2 et 9 ; à droite 18, qui a pour enfant gauche 15. Le chemin 12, 5, 9 est en trait épais : c'est la recherche de 9.">
<g stroke="#306998" stroke-width="1.6"><line x1="130" y1="14" x2="185" y2="42"/><line x1="185" y1="42" x2="160" y2="70"/><line x1="85" y1="42" x2="60" y2="70"/></g>
<g stroke="#1f2328" stroke-width="3.4"><line x1="130" y1="14" x2="85" y2="42"/><line x1="85" y1="42" x2="110" y2="70"/></g>
<g fill="#fff" stroke="#306998" stroke-width="1.6"><circle cx="130" cy="14" r="11.5"/><circle cx="85" cy="42" r="11.5"/><circle cx="185" cy="42" r="11.5"/><circle cx="60" cy="70" r="11.5"/><circle cx="110" cy="70" r="11.5"/><circle cx="160" cy="70" r="11.5"/></g>
<g font-family="Lato, Arial, sans-serif" font-size="12" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="130" y="18">12</text><text x="85" y="46">5</text><text x="185" y="46">18</text><text x="60" y="74">2</text><text x="110" y="74">9</text><text x="160" y="74">15</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="11.5" fill="#1f2328"><text x="2" y="14">chercher 9 :</text><text x="2" y="27">9 &lt; 12, à gauche</text><text x="2" y="53">9 &gt; 5,</text><text x="2" y="66">à droite</text></g>
</svg>
<p>Conséquences : le <strong>parcours infixe</strong> donne les clés <strong>triées</strong> ; chercher et insérer suivent <strong>un seul chemin</strong>.</p>
<p>C'est la recherche dichotomique, rangée dans un arbre.</p>
<p>La clé d'un nœud est son attribut <code>valeur</code>. Les clés sont ici toutes différentes ; un sujet peut mettre les égales à droite.</p>
</section>

<section>
<h2>Est-ce un ABR ?</h2>
<p>On vérifie, pour <strong>chaque</strong> nœud, <strong>toutes</strong> les clés de ses deux sous-arbres : ses seuls enfants ne suffisent pas.</p>
<p>Plus vite : un arbre binaire est un ABR si et seulement si son parcours infixe est <strong>strictement croissant</strong>. Si 9 devient 13, l'infixe 2 5 13 12 15 18 ne l'est pas : ce n'est plus un ABR.</p>
</section>

<section class="exemple">
<h2>Rechercher : un seul appel</h2>
<pre><code class="language-python">class Noeud:
    def __init__(self, valeur, g=None, d=None):
        self.valeur = valeur
        self.gauche = g    # sous-arbre gauche
        self.droit = d     # sous-arbre droit

def rechercher(a, v):
    if a is None:          # cas de base
        return False
    if v == a.valeur:
        return True
    if v &lt; a.valeur:       # un seul appel
        return rechercher(a.gauche, v)
    return rechercher(a.droit, v)
</code></pre>
<p>Chercher 10 : on visite 12, 5 et 9, puis on arrive à l'arbre vide : <code>False</code> après 3 nœuds visités. Une recherche qui explore les deux sous-arbres marche aussi, mais perd l'intérêt de l'ordre : au bac, on demande souvent de l'« améliorer ».</p>
</section>

<section class="exemple">
<h2>Insérer : la clé devient une feuille</h2>
<pre data-suite><code class="language-python">def inserer(a, v):     # renvoie la racine
    if a is None:
        return Noeud(v)    # nouvelle feuille
    if v &lt; a.valeur:
        a.gauche = inserer(a.gauche, v)
    else:
        a.droit = inserer(a.droit, v)
    return a

abr = None
for v in [12, 5, 18, 2, 9, 15]:
    abr = inserer(abr, v)
print(rechercher(abr, 9), rechercher(abr, 10))
</code></pre>
<pre class="sortie"><code>True False
</code></pre>
</section>

<section class="trace">
<h2>Insérer 7, pas à pas</h2>
<p><code>inserer</code> descend comme la recherche, puis crée <code>Noeud(7)</code> à la place vide, à gauche de 9 : une nouvelle <strong>feuille</strong>.</p>
<svg class="schema" viewBox="0 0 250 92" width="250" height="92" role="img" aria-label="L'ABR après l'insertion de 7 : la recherche descend de 12 à 5, puis à 9, en trait épais ; à gauche de 9, la place était vide : 7 y devient une nouvelle feuille, dessinée en double cercle.">
<g stroke="#306998" stroke-width="1.6"><line x1="110" y1="14" x2="165" y2="40"/><line x1="165" y1="40" x2="140" y2="66"/><line x1="65" y1="40" x2="40" y2="66"/></g>
<g stroke="#1f2328" stroke-width="3.4"><line x1="110" y1="14" x2="65" y2="40"/><line x1="65" y1="40" x2="90" y2="66"/><line x1="90" y1="66" x2="70" y2="80" stroke-dasharray="4 2.5"/></g>
<g fill="#fff" stroke="#306998" stroke-width="1.6"><circle cx="110" cy="14" r="11"/><circle cx="65" cy="40" r="11"/><circle cx="165" cy="40" r="11"/><circle cx="40" cy="66" r="11"/><circle cx="90" cy="66" r="11"/><circle cx="140" cy="66" r="11"/></g>
<circle cx="62" cy="82" r="11" fill="#fff" stroke="#1f2328" stroke-width="1.4"/><circle cx="62" cy="82" r="8" fill="none" stroke="#1f2328" stroke-width="1"/>
<g font-family="Lato, Arial, sans-serif" font-size="12" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="110" y="18">12</text><text x="65" y="44">5</text><text x="165" y="44">18</text><text x="40" y="70">2</text><text x="90" y="70">9</text><text x="140" y="70">15</text><text x="62" y="86">7</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="11.5" fill="#1f2328"><text x="182" y="74">7 &lt; 12, 7 &gt; 5,</text><text x="182" y="87">7 &lt; 9 : ici</text></g>
</svg>
<p>En remontant, chaque appel range le sous-arbre reçu (<code>a.gauche = …</code>) et renvoie <code>a</code>. Le premier appel renvoie la racine : on écrit donc <code>abr&#xa0;=&#xa0;inserer(abr,&#xa0;v)</code>. Sans <code>abr&#xa0;=</code>, un arbre vide resterait vide.</p>
<p>Au bac, lis la classe de l'énoncé : l'ordre des paramètres peut changer (<code>Noeud(g, v, d)</code>), et l'insertion peut renvoyer un nouveau nœud.</p>
</section>

<section class="exemple">
<h2>Minimum et maximum</h2>
<pre data-suite><code class="language-python">def minimum(a):        # a non vide
    if a.gauche is None:
        return a.valeur
    return minimum(a.gauche)
</code></pre>
<p><code>minimum(abr)</code> renvoie 2 : le minimum est tout à gauche. Le maximum est tout à droite : 18.</p>
</section>

<section>
<h2>Le coût dépend de la hauteur</h2>
<svg class="schema" viewBox="0 0 250 92" width="250" height="92" role="img" aria-label="Deux ABR des clés 2, 5, 9, 12. À gauche, équilibré : 9 en haut, 5 et 12 dessous, 2 sous 5 ; hauteur 2. À droite, filiforme, les clés insérées triées : 2, puis 5 à droite, 9 à droite, 12 à droite ; hauteur 3.">
<g stroke="#306998" stroke-width="1.6"><line x1="60" y1="14" x2="32" y2="42"/><line x1="60" y1="14" x2="88" y2="42"/><line x1="32" y1="42" x2="16" y2="70"/><line x1="150" y1="12" x2="174" y2="34"/><line x1="174" y1="34" x2="198" y2="56"/><line x1="198" y1="56" x2="222" y2="78"/></g>
<g fill="#fff" stroke="#306998" stroke-width="1.6"><circle cx="60" cy="14" r="11"/><circle cx="32" cy="42" r="11"/><circle cx="88" cy="42" r="11"/><circle cx="16" cy="70" r="11"/><circle cx="150" cy="12" r="11"/><circle cx="174" cy="34" r="11"/><circle cx="198" cy="56" r="11"/><circle cx="222" cy="78" r="11"/></g>
<g font-family="Lato, Arial, sans-serif" font-size="12" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="60" y="18">9</text><text x="32" y="46">5</text><text x="88" y="46">12</text><text x="16" y="74">2</text><text x="150" y="16">2</text><text x="174" y="38">5</text><text x="198" y="60">9</text><text x="222" y="82">12</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="11.5" fill="#1f2328"><text x="44" y="78">équilibré</text><text x="44" y="90">hauteur 2</text><text x="118" y="60">filiforme</text><text x="118" y="72">hauteur 3</text></g>
</svg>
<p>Rechercher ou insérer visite au plus <em>h</em> + 1 nœuds (<em>h</em> : la hauteur). L'ordre d'insertion change l'arbre :</p>
<ul>
<li><strong>équilibré</strong> : <em>h</em> ≈ log<sub>2</sub>(<em>n</em>) ; avec 1 000 000 de clés, on visite environ 20 nœuds ;</li>
<li><strong>filiforme</strong> (clés insérées triées) : <em>h</em> = <em>n</em> − 1, comme une liste.</li>
</ul>
</section>

<section class="retenir">
<h2>À retenir</h2>
<ul>
<li>Recherche et insertion sont récursives : cas de base l'arbre vide, puis <strong>un seul</strong> appel, à gauche ou à droite.</li>
<li>On visite au plus hauteur + 1 nœuds : le coût est logarithmique si l'arbre est équilibré.</li>
</ul>
</section>

<section class="eclair">
<h2>Je m'entraîne</h2>
<p>On insère 10, 4, 15, 2 puis 7 dans un ABR vide. Dessine-le.</p>
<ol>
<li>Quelle est sa hauteur ?</li>
<li>Donne son parcours infixe.</li>
<li>Où va ensuite 8 ?</li>
<li>Combien de nœuds visite la recherche de 6 ?</li>
</ol>
<details class="reponse"><summary>Réponses</summary>
<div class="a-l-envers"><p>Le dessin : 10 en haut ; 4 à gauche, avec 2 et 7 ; 15 à droite.</p><ol>
<li>2.</li>
<li>2 4 7 10 15.</li>
<li>8 &lt; 10, 8 &gt; 4, 8 &gt; 7 : 8 devient l'enfant droit de 7.</li>
<li>3 nœuds : 10, 4, 7, puis l'arbre vide.</li>
</ol></div>
</details>
</section>
