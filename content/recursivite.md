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
<p>Chaque appel a <strong>ses propres variables</strong>. Les appels en attente forment la <strong>pile d'appels</strong>.</p>
<p><strong>Pour l'écrire</strong>, on traite le cas de base. Puis on suppose que l'appel sur le problème plus petit marche, et on s'en sert.</p>
<p>Elle sert pour la factorielle, le tri fusion, les arbres et le parcours en profondeur d'un graphe.</p>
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
<p>À la main : fact(4) = 4 × fact(3) = 4 × 3 × fact(2) = … = 4 × 3 × 2 × 1 × fact(0) = 24. Chaque appel a son propre <code>n</code> : 4 dans <code>fact(4)</code>, 3 dans <code>fact(3)</code>…</p>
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
<p>On lit « attend » de haut en bas : la pile grandit. Puis on lit « renvoie » de bas en haut : la pile se vide. Ci-dessous, chaque case <em>n</em> est un appel <code>fact(n)</code> en attente. Sous chaque pile : un nouvel appel, puis la valeur que l'appel retiré vient de renvoyer.</p>
<svg class="schema" viewBox="0 0 296 124" width="296" height="124" role="img" aria-label="La pile d'appels de fact(4), en dix étapes de gauche à droite. Elle monte : fact(4), puis fact(3), fact(2), fact(1) s'empilent, jusqu'à fact(0), le cas de base. Puis elle redescend : fact(0) renvoie 1, fact(1) renvoie 1, fact(2) renvoie 2, fact(3) renvoie 6, et fact(4) renvoie 24 : la pile est vide.">
<g fill="#fff" stroke="#306998" stroke-width="1.3"><rect x="4" y="70" width="25" height="14"/><rect x="33" y="70" width="25" height="14"/><rect x="33" y="56" width="25" height="14"/><rect x="62" y="70" width="25" height="14"/><rect x="62" y="56" width="25" height="14"/><rect x="62" y="42" width="25" height="14"/><rect x="91" y="70" width="25" height="14"/><rect x="91" y="56" width="25" height="14"/><rect x="91" y="42" width="25" height="14"/><rect x="91" y="28" width="25" height="14"/><rect x="120" y="70" width="25" height="14"/><rect x="120" y="56" width="25" height="14"/><rect x="120" y="42" width="25" height="14"/><rect x="120" y="28" width="25" height="14"/><rect x="120" y="14" width="25" height="14"/><rect x="149" y="70" width="25" height="14"/><rect x="149" y="56" width="25" height="14"/><rect x="149" y="42" width="25" height="14"/><rect x="149" y="28" width="25" height="14"/><rect x="178" y="70" width="25" height="14"/><rect x="178" y="56" width="25" height="14"/><rect x="178" y="42" width="25" height="14"/><rect x="207" y="70" width="25" height="14"/><rect x="207" y="56" width="25" height="14"/><rect x="236" y="70" width="25" height="14"/></g>
<g font-family="Fira Code, DejaVu Sans Mono, monospace" font-size="11" text-anchor="middle" fill="#1f2328"><text x="16.5" y="80.5">4</text><text x="45.5" y="80.5">4</text><text x="45.5" y="66.5">3</text><text x="74.5" y="80.5">4</text><text x="74.5" y="66.5">3</text><text x="74.5" y="52.5">2</text><text x="103.5" y="80.5">4</text><text x="103.5" y="66.5">3</text><text x="103.5" y="52.5">2</text><text x="103.5" y="38.5">1</text><text x="132.5" y="80.5">4</text><text x="132.5" y="66.5">3</text><text x="132.5" y="52.5">2</text><text x="132.5" y="38.5">1</text><text x="132.5" y="24.5">0</text><text x="161.5" y="80.5">4</text><text x="161.5" y="66.5">3</text><text x="161.5" y="52.5">2</text><text x="161.5" y="38.5">1</text><text x="190.5" y="80.5">4</text><text x="190.5" y="66.5">3</text><text x="190.5" y="52.5">2</text><text x="219.5" y="80.5">4</text><text x="219.5" y="66.5">3</text><text x="248.5" y="80.5">4</text></g>
<g font-family="Lato, Arial, sans-serif" font-size="10" text-anchor="middle" fill="#1f2328"><text x="16.5" y="97">appel</text><text x="45.5" y="97">appel</text><text x="74.5" y="97">appel</text><text x="103.5" y="97">appel</text><text x="132.5" y="97">base</text><text x="161.5" y="97">→ 1</text><text x="190.5" y="97">→ 1</text><text x="219.5" y="97">→ 2</text><text x="248.5" y="97">→ 6</text><text x="277.5" y="97">→ 24</text></g>
<g stroke="#1f2328" stroke-width="1.2" fill="none"><path d="M6 106 H140"/><path d="M135 102 L141 106 L135 110"/><path d="M152 106 H290"/><path d="M285 102 L291 106 L285 110"/></g>
<g font-family="Lato, Arial, sans-serif" font-size="11" text-anchor="middle" fill="#1f2328"><text x="73" y="120">la pile monte</text><text x="221" y="120">puis redescend</text></g>
</svg>
<p><strong>Pourquoi elle s'arrête</strong> : à chaque appel, <code>n</code> diminue de 1. Un entier positif ou nul finit donc par valoir 0, le cas de base : c'est la <strong>terminaison</strong>. La règle : chaque appel doit se rapprocher du cas de base, sinon la fonction ne s'arrête pas. Avec <code>fact(-1)</code>, <code>n</code> ne vaut jamais 0 : la pile monte sans fin, et Python s'arrête vers 1&#xa0;000 appels en attente.</p>
<pre data-suite data-erreur><code class="language-python">print(fact(-1))
</code></pre>
<pre class="sortie"><code>RecursionError: maximum recursion depth exceeded
</code></pre>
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
<pre data-suite><code class="language-python">def fact_boucle(n):
    r = 1
    for i in range(1, n + 1):
        r = r * i
    return r
</code></pre>
</section>

<section class="exemple">
<h2>Sur un arbre : deux appels</h2>
<p>Un nœud est un objet <code>Noeud</code>, comme dans la fiche des arbres.</p>
<pre data-suite><code class="language-python">def taille(a):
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
<li>Les nœuds 3 et 8 renvoient 1&#xa0;+&#xa0;0&#xa0;+&#xa0;0&#xa0;=&#xa0;1.</li>
</ul></li>
</ul>
<p>Il y a 7 appels : 3 sur des nœuds, 4 sur l'arbre vide. Pour <em>n</em> nœuds, il y en a 2<em>n</em>&#xa0;+&#xa0;1.</p>
</section>

<section class="retenir">
<h2>À retenir</h2>
<ul>
<li>On écrit d'abord le cas de base, puis <code>return</code> devant l'appel.</li>
<li>Sur un arbre, on suit le patron de la fiche des arbres.</li>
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
<details class="reponse"><summary>Réponses</summary>
<div class="a-l-envers"><ol>
<li>4 : les appels portent sur 2026, 202, 20 et 2.</li>
<li>Le nombre de chiffres de l'entier.</li>
<li><code>n &lt; 10</code> : un seul chiffre, on renvoie 1.</li>
<li>0, 1, 2 : chaque <code>print</code> s'exécute à la remontée.</li>
</ol></div>
</details>
</section>
