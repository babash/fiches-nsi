---
title: "Fiche NSI – La récursivité"
niveau: Tle
theme: "Langages et programmation"
programme: nsi-tle-2019.langages.recursivite
ordre: 30
remplie: true
resume: "Fonction récursive : cas de base, appel sur un problème plus petit, pile d'appels, trace, prévoir les affichages, récursif ou boucle, RecursionError ; deux appels sur un arbre binaire."
mots_cles: [récursivité, récursif, fonction récursive, cas de base, appel récursif, pile d'appels, factorielle, fact, compte à rebours, boucle, itératif, RecursionError, terminaison, arbre binaire, taille, arbre des appels]
---

<section class="essentiel">
<h2>L'essentiel</h2>
<p>Une fonction <strong>récursive</strong> s'appelle elle-même. Elle a toujours deux parties :</p>
<ul>
<li>un <strong>cas de base</strong>, résolu sans appel : il arrête la récursion ;</li>
<li>un <strong>appel récursif</strong> sur un problème <strong>plus petit</strong>.</li>
</ul>
<p>Chaque appel a <strong>ses propres variables</strong>. Les appels en attente sont rangés dans la <strong>pile d'appels</strong> : le dernier appelé est le premier à finir.</p>
<p><strong>Pour l'écrire</strong>, on traite le cas de base. Puis on suppose que l'appel sur le problème plus petit marche, et on s'en sert.</p>
<p>Elle sert pour la factorielle, le tri fusion et les arbres.</p>
</section>

<section class="exemple">
<h2>Exemple : la factorielle</h2>
<p><em>n</em>! = 1 × 2 × … × <em>n</em>, et 0! = 1. Donc <em>n</em>! = <em>n</em> × (<em>n</em> − 1)!.</p>
<pre><code class="language-python">def fact(n):
    if n == 0:             # cas de base
        return 1
    return n * fact(n - 1) # appel récursif

print(fact(4))
</code></pre>
<pre class="sortie"><code>24
</code></pre>
</section>

<section class="trace">
<h2>Trace : descente puis remontée</h2>
<table>
<thead><tr><th>Appel</th><th>attend</th><th>renvoie</th></tr></thead>
<tbody>
<tr><td><code>fact(4)</code></td><td><code>4 * fact(3)</code></td><td>4&#xa0;×&#xa0;6&#xa0;=&#xa0;<strong>24</strong></td></tr>
<tr><td><code>fact(3)</code></td><td><code>3 * fact(2)</code></td><td>3&#xa0;×&#xa0;2&#xa0;=&#xa0;6</td></tr>
<tr><td><code>fact(2)</code></td><td><code>2 * fact(1)</code></td><td>2&#xa0;×&#xa0;1&#xa0;=&#xa0;2</td></tr>
<tr><td><code>fact(1)</code></td><td><code>1 * fact(0)</code></td><td>1&#xa0;×&#xa0;1&#xa0;=&#xa0;1</td></tr>
<tr><td><code>fact(0)</code></td><td>rien : cas de base</td><td>1</td></tr>
</tbody>
</table>
<p>On lit « attend » de haut en bas : la pile grandit. Puis on lit « renvoie » de bas en haut : la pile se vide.</p>
</section>

<section class="exemple">
<h2>Prévoir les affichages</h2>
<pre data-suite><code class="language-python">def compte_rebours(n):
    if n &gt;= 0:
        print(n)
        compte_rebours(n - 1)

compte_rebours(2)
</code></pre>
<pre class="sortie"><code>2
1
0
</code></pre>
<p>Le <code>print</code> vient avant l'appel : il s'exécute à la descente. Pour <code>n&#xa0;&lt;&#xa0;0</code>, la fonction ne fait rien : c'est le cas de base.</p>
</section>

<section class="exemple">
<h2>Récursif ou boucle</h2>
<p>Le même calcul s'écrit aussi avec une boucle :</p>
<pre data-suite><code class="language-python">def fact_boucle(n):
    r = 1
    for i in range(1, n + 1):
        r = r * i
    return r
</code></pre>
</section>

<section class="exemple">
<h2>Sur un arbre : deux appels</h2>
<pre data-suite><code class="language-python">class Noeud:
    def __init__(self, valeur, g=None, d=None):
        self.valeur = valeur
        self.gauche = g    # sous-arbre gauche
        self.droit = d     # sous-arbre droit

def taille(a):
    if a is None:          # cas de base
        return 0
    g = taille(a.gauche)   # appel à gauche
    d = taille(a.droit)    # appel à droite
    return 1 + g + d
</code></pre>
<p><strong>L'arbre des appels</strong> de <code>taille</code> sur l'arbre de racine 5 et de feuilles 3 et 8 : on descend, puis les résultats remontent.</p>
<ul>
<li><code>taille</code> sur le nœud 5 renvoie 1&#xa0;+&#xa0;1&#xa0;+&#xa0;1&#xa0;=&#xa0;3.
<ul>
<li>Sur les nœuds 3 et 8 : 1&#xa0;+&#xa0;0&#xa0;+&#xa0;0&#xa0;=&#xa0;1, car leurs appels sur <code>None</code> renvoient 0.</li>
</ul></li>
</ul>
<p>Il y a 7 appels : 3 sur des nœuds, 4 sur l'arbre vide.</p>
</section>

<section class="erreurs">
<h2>Erreurs fréquentes</h2>
<ul>
<li>Oublier le cas de base, ou s'en éloigner (<code>fact(n&#xa0;+&#xa0;1)</code>) : vers 1&#xa0;000 appels en attente, Python s'arrête.</li>
<li>Oublier le <code>return</code> devant l'appel récursif : la fonction renvoie <code>None</code>.</li>
<li>Sortir du domaine : <code>fact(-1)</code> n'atteint jamais <code>n&#xa0;==&#xa0;0</code>.</li>
</ul>
<pre data-suite data-erreur><code class="language-python">print(fact(-1))
</code></pre>
<pre class="sortie"><code>RecursionError: maximum recursion depth exceeded
</code></pre>
</section>

<section class="retenir">
<h2>À retenir</h2>
<ul>
<li>On écrit le cas de base en premier, et <code>return</code> devant l'appel récursif.</li>
<li>Chaque appel rapproche du cas de base : c'est ce qui assure la <strong>terminaison</strong>.</li>
<li>Sur un arbre, la fonction suit le patron de la fiche <a href="https://babash.github.io/fiches-nsi/fiches/arbres/">« Les arbres binaires »</a>.</li>
</ul>
</section>

<section class="eclair">
<h2>Je m'entraîne</h2>
<pre><code class="language-python">def mystere(n):
    if n &lt; 10:
        return 1
    return 1 + mystere(n // 10)
</code></pre>
<ol>
<li>Que renvoie <code>mystere(2026)</code> ?</li>
<li>Que calcule <code>mystere</code> pour un entier positif ?</li>
<li>Quel est le cas de base de <code>mystere</code> ?</li>
<li>Avec <code>print(n)</code> après l'appel, qu'affiche <code>compte_rebours(2)</code> ?</li>
</ol>
<p><strong>Pour aller au bout</strong> (babash.github.io/Babash-NSI-SNT) : le <a href="https://babash.github.io/quizz-nsi/revision.html?cours=recursivite">cours-quiz</a> et le <a href="https://babash.github.io/Babash-NSI-SNT/nsi-terminale/fichiers/td-bac-recursivite/">TD type bac</a> « Récursivité ».</p>
<details class="reponse"><summary>Réponses</summary>
<div class="a-l-envers"><ol>
<li>4 : les appels portent sur 2026, 202, 20 et 2.</li>
<li>Le nombre de chiffres de l'entier.</li>
<li><code>n &lt; 10</code> : un seul chiffre, on renvoie 1.</li>
<li>0, 1, 2 : chaque <code>print</code> s'exécute à la remontée.</li>
</ol></div>
</details>
</section>
