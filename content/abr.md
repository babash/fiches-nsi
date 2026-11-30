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
<p>Un <strong>arbre binaire de recherche</strong> (ABR) est un arbre binaire (fiche <a href="../arbres/">« Les arbres binaires »</a>) où, pour <strong>chaque</strong> nœud :</p>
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
<p>Conséquences : le <strong>parcours infixe</strong> donne les clés <strong>triées</strong> (2&#xa0;5&#xa0;9&#xa0;12&#xa0;15&#xa0;18) ; pour <strong>chercher</strong> ou <strong>insérer</strong>, on descend d'un seul côté à chaque nœud, sur <strong>un seul chemin</strong>.</p>
<p>C'est la recherche dichotomique, rangée dans un arbre.</p>
<p>Ici, clés toutes différentes (un sujet peut mettre les égales à droite).</p>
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
<p>Chercher 10 : 12, puis 5, puis 9, puis l'arbre vide : <code>False</code> en 3 comparaisons de clés.</p>
</section>

<section class="exemple">
<h2>Insérer, puis lire dans l'ordre</h2>
<pre data-suite><code class="language-python">def inserer(a, v):     # renvoie la racine
    if a is None:
        return Noeud(v)    # nouvelle feuille
    if v &lt; a.valeur:
        a.gauche = inserer(a.gauche, v)
    else:
        a.droit = inserer(a.droit, v)
    return a
def infixe(a):
    if a is None:
        return []
    g = infixe(a.gauche)
    d = infixe(a.droit)
    return g + [a.valeur] + d
abr = None
for v in [12, 5, 18, 2, 9, 15]:
    abr = inserer(abr, v)
print(rechercher(abr, 9), rechercher(abr, 10))
print(infixe(abr))
</code></pre>
<pre class="sortie"><code>True False
[2, 5, 9, 12, 15, 18]
</code></pre>
<p>La nouvelle clé devient toujours une <strong>feuille</strong>, là où la recherche s'arrête.</p>
</section>

<section class="exemple">
<h2>Minimum et maximum</h2>
<pre data-suite><code class="language-python">def minimum(a):        # a non vide
    if a.gauche is None:
        return a.valeur
    return minimum(a.gauche)

print(minimum(abr))
</code></pre>
<pre class="sortie"><code>2
</code></pre>
<p>Le minimum est tout à gauche ; le maximum, tout à droite (18).</p>
</section>

<section>
<h2>Le coût dépend de la hauteur</h2>
<svg class="schema" viewBox="0 0 250 92" width="250" height="92" role="img" aria-label="Deux ABR des clés 2, 5, 9, 12. À gauche, équilibré : 9 en haut, 5 et 12 dessous, 2 sous 5 ; hauteur 2. À droite, filiforme, les clés insérées triées : 2, puis 5 à droite, 9 à droite, 12 à droite ; hauteur 3.">
<g stroke="#306998" stroke-width="1.6"><line x1="60" y1="14" x2="32" y2="42"/><line x1="60" y1="14" x2="88" y2="42"/><line x1="32" y1="42" x2="16" y2="70"/><line x1="150" y1="12" x2="174" y2="34"/><line x1="174" y1="34" x2="198" y2="56"/><line x1="198" y1="56" x2="222" y2="78"/></g>
<g fill="#fff" stroke="#306998" stroke-width="1.6"><circle cx="60" cy="14" r="11"/><circle cx="32" cy="42" r="11"/><circle cx="88" cy="42" r="11"/><circle cx="16" cy="70" r="11"/><circle cx="150" cy="12" r="11"/><circle cx="174" cy="34" r="11"/><circle cx="198" cy="56" r="11"/><circle cx="222" cy="78" r="11"/></g>
<g font-family="Lato, Arial, sans-serif" font-size="12" font-weight="700" text-anchor="middle" fill="#1f2328"><text x="60" y="18">9</text><text x="32" y="46">5</text><text x="88" y="46">12</text><text x="16" y="74">2</text><text x="150" y="16">2</text><text x="174" y="38">5</text><text x="198" y="60">9</text><text x="222" y="82">12</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="11.5" fill="#1f2328"><text x="44" y="78">équilibré</text><text x="44" y="90">hauteur 2</text><text x="118" y="60">filiforme</text><text x="118" y="72">hauteur 3</text></g>
</svg>
<p>Rechercher ou insérer fait au plus <em>h</em> + 1 comparaisons (<em>h</em> : la hauteur, convention du cours). Les mêmes clés donnent des arbres différents selon l'ordre d'insertion :</p>
<ul>
<li><strong>équilibré</strong> : <em>h</em> ≈ log<sub>2</sub>(<em>n</em>) ; 1 000 000 de clés, environ 20 comparaisons ;</li>
<li><strong>filiforme</strong> (clés insérées triées) : <em>h</em> = <em>n</em> − 1, autant qu'un parcours séquentiel.</li>
</ul>
</section>

<section class="erreurs">
<h2>Erreurs fréquentes</h2>
<ul>
<li>Vérifier la propriété avec les seuls enfants directs : si 9 devenait 13, on aurait 13 &gt; 5, mais 13 serait dans le sous-arbre gauche de 12 : ce n'est plus un ABR.</li>
<li>Explorer les deux sous-arbres dans un ABR : c'est juste, mais on perd l'intérêt de l'ordre (au bac : « améliorer la fonction »).</li>
<li>Comparer <code>v</code> aux enfants au lieu du nœud : on compare toujours à <code>a.valeur</code>, puis on descend.</li>
<li>Écrire <code>inserer(abr, v)</code> au lieu de <code>abr = inserer(abr, v)</code> : l'arbre vide reste vide.</li>
</ul>
</section>

<section class="retenir">
<h2>À retenir</h2>
<ul>
<li>À gauche plus petit, à droite plus grand, pour <strong>tous</strong> les nœuds des sous-arbres.</li>
<li>Recherche et insertion récursives : cas de base l'arbre vide, puis <strong>un seul</strong> appel, à gauche ou à droite.</li>
<li>Coût : au plus hauteur + 1 comparaisons ; équilibré, logarithmique.</li>
<li>Parcours infixe = clés triées.</li>
</ul>
</section>

<section class="eclair">
<h2>Exercice éclair</h2>
<p>On insère 10, 4, 15, 2, 7, dans cet ordre, dans un ABR vide. Dessine l'arbre. Donne sa hauteur et son parcours infixe. Où va ensuite 8 ?</p>
<p><strong>Pour aller au bout</strong> : <a href="https://babash.github.io/quizz-nsi/revision.html?cours=abr">cours-quiz</a>, <a href="https://babash.github.io/Babash-NSI-SNT/nsi-terminale/fichiers/arbres-binaires-exercices-terminale/abr/">TD</a> et <a href="https://babash.github.io/Babash-NSI-SNT/nsi-terminale/fichiers/td-bac-abr/">TD type bac</a> « Arbres binaires de recherche ».</p>
<details class="reponse"><summary>Réponse</summary>
<div class="a-l-envers">10 en haut ; 4 à gauche (enfants 2 et 7), 15 à droite. Hauteur 2. Infixe : 2 4 7 10 15. Puis 8 &lt; 10, 8 &gt; 4, 8 &gt; 7 : 8 devient l'enfant droit de 7.</div>
</details>
</section>
