---
title: "Fiche NSI – La récursivité"
niveau: Tle
theme: "Langages et programmation"
programme: nsi-tle-2019.langages.recursivite
ordre: 30
remplie: true
resume: "Fonction récursive : cas de base, appel sur un problème plus petit, pile d'appels, trace, RecursionError ; deux appels sur un arbre binaire, avec l'arbre des appels déroulé."
mots_cles: [récursivité, récursif, fonction récursive, cas de base, appel récursif, pile d'appels, factorielle, RecursionError, terminaison, arbre binaire, taille, arbre des appels]
---

<section class="essentiel">
<h2>L'essentiel</h2>
<p>Une fonction <strong>récursive</strong> s'appelle elle-même. Elle a toujours deux parties :</p>
<ul>
<li>un <strong>cas de base</strong>, résolu directement, sans appel : il arrête la récursion ;</li>
<li>un <strong>appel récursif</strong> sur un problème <strong>plus petit</strong>, qui se rapproche du cas de base.</li>
</ul>
<p>Chaque appel a <strong>ses propres variables</strong>, comme une copie de la fonction. Les appels en attente sont rangés dans la <strong>pile d'appels</strong> : le dernier appelé est le premier à finir.</p>
<p>Exemples : factorielle, puissance, somme d'une liste, arbres, tri fusion.</p>
<p><strong>Pour l'écrire</strong> : le cas de base ; puis on suppose que l'appel sur le problème plus petit marche, et on s'en sert.</p>
<p>Une donnée <strong>récursive</strong> appelle une fonction récursive : un <strong>arbre binaire</strong> est vide, ou un nœud avec deux sous-arbres, qui sont des arbres.</p>
</section>

<section class="exemple">
<h2>Exemple : la factorielle</h2>
<p><em>n</em>! = 1 × 2 × … × <em>n</em>, et 0! = 1. Donc <em>n</em>! = <em>n</em> × (<em>n</em> − 1)!.</p>
<pre><code class="language-python">def factorielle(n):
    if n == 0:                       # cas de base
        return 1
    # appel sur un problème plus petit
    return n * factorielle(n - 1)

print(factorielle(4))
</code></pre>
<pre class="sortie"><code>24
</code></pre>
</section>

<section class="trace">
<h2>Trace : descente puis remontée</h2>
<table>
<thead><tr><th>Appel</th><th>attend</th><th>renvoie</th></tr></thead>
<tbody>
<tr><td><code>factorielle(4)</code></td><td><code>4 * factorielle(3)</code></td><td>4 × 6 = <strong>24</strong></td></tr>
<tr><td><code>factorielle(3)</code></td><td><code>3 * factorielle(2)</code></td><td>3 × 2 = 6</td></tr>
<tr><td><code>factorielle(2)</code></td><td><code>2 * factorielle(1)</code></td><td>2 × 1 = 2</td></tr>
<tr><td><code>factorielle(1)</code></td><td><code>1 * factorielle(0)</code></td><td>1 × 1 = 1</td></tr>
<tr><td><code>factorielle(0)</code></td><td>rien : cas de base</td><td>1</td></tr>
</tbody>
</table>
<p>On lit la colonne « attend » de haut en bas (la pile d'appels grandit), puis la colonne « renvoie » de bas en haut (la pile se vide).</p>
</section>

<section class="exemple">
<h2>Exemple : sur un arbre, deux appels</h2>
<p>Classe <code>Noeud</code> de la fiche <a href="../arbres/">« Les arbres binaires »</a>.</p>
<pre data-suite><code class="language-python">class Noeud:
    def __init__(self, valeur, g=None, d=None):
        self.valeur = valeur
        self.gauche = g
        self.droit = d
def taille(a):
    if a is None:          # cas de base
        return 0
    g = taille(a.gauche)   # appel à gauche
    d = taille(a.droit)    # appel à droite
    return 1 + g + d
print(taille(Noeud(5, Noeud(3), Noeud(8))))
</code></pre>
<pre class="sortie"><code>3
</code></pre>
</section>

<section class="trace">
<h2>Trace : l'arbre des appels</h2>
<pre class="sortie" data-titre="On descend, puis les résultats remontent"><code>taille(5)            -> 1 + 1 + 1 = 3
    taille(3)        -> 1 + 0 + 0 = 1
        taille(None) -> 0
        taille(None) -> 0
    taille(8)        -> 1 + 0 + 0 = 1
        taille(None) -> 0
        taille(None) -> 0
</code></pre>
<p>7 appels : 3 sur des nœuds, 4 sur l'arbre vide.</p>
</section>

<section class="exemple">
<h2>Exemple : sur un tableau</h2>
<pre data-suite><code class="language-python">def somme(t):
    if len(t) == 0:
        return 0
    # t[1:] : t sans son premier élément
    return t[0] + somme(t[1:])

print(somme([3, 8, 1]))
</code></pre>
<pre class="sortie"><code>12
</code></pre>
</section>

<section class="erreurs">
<h2>Erreurs fréquentes</h2>
<ul>
<li>Oublier le cas de base, ou s'en éloigner (<code>factorielle(n&#xa0;+&#xa0;1)</code>) : vers 1 000 appels en attente, Python s'arrête.</li>
<li>Oublier le <code>return</code> devant l'appel récursif : la fonction renvoie <code>None</code>.</li>
<li>Croire que les appels partagent la même variable <code>n</code> : chaque appel a la sienne.</li>
<li>Sortir du domaine : <code>factorielle(-1)</code> n'atteint jamais <code>n&#xa0;==&#xa0;0</code>.</li>
</ul>
<pre data-suite data-erreur><code class="language-python">print(factorielle(-1))
</code></pre>
<pre class="sortie"><code>RecursionError: maximum recursion depth exceeded
</code></pre>
</section>

<section class="retenir">
<h2>À retenir</h2>
<ul>
<li>Le cas de base en premier ; <code>return</code> devant l'appel récursif.</li>
<li>Chaque appel rapproche du cas de base : c'est la <strong>terminaison</strong>.</li>
<li>Pour comprendre, la trace : les appels descendent, les résultats remontent.</li>
<li>Sur un arbre : cas de base l'arbre vide, un appel par sous-arbre, puis on combine.</li>
</ul>
</section>

<section class="eclair">
<h2>Exercice éclair</h2>
<p>Que renvoie <code>mystere(2026)</code> ? Que calcule cette fonction ?</p>
<pre><code class="language-python">def mystere(n):
    if n &lt; 10:
        return 1
    return 1 + mystere(n // 10)
</code></pre>
<p><strong>Pour aller au bout</strong> : <a href="https://babash.github.io/quizz-nsi/revision.html?cours=recursivite">cours-quiz</a> et <a href="https://babash.github.io/Babash-NSI-SNT/nsi-terminale/fichiers/td-bac-recursivite/">TD type bac</a> « Récursivité » ; fiches <a href="../arbres/">arbres</a>, <a href="../abr/">ABR</a>.</p>
<details class="reponse"><summary>Réponse</summary>
<div class="a-l-envers"><code>4</code> : 2026, 202, 20, 2. La fonction compte les chiffres d'un entier positif.</div>
</details>
</section>
