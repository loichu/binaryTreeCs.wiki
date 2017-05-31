# Qu'est ce que c'est TEST?
Il s'agit de l'algorithme le plus optimisé pour compresser des données. Il est souvent représenté sous forme d'arbre. On appelle cet arbre "arbre binaire" car il est composé de nœuds ayant chacun 2 embranchements. 

Cette configuration nous arrange bien car elle nous permet de nous servir de nos chiffres préférés 1 et 0 pour donner le chemin de chaque lettre. 

L'arbre utilisé pour le langage morse utilise le même système. Au lieu d'utiliser des 1 et des 0 on utilise des traits et des points ou des longs et des courts.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/82/Huffman_tree_2.svg/625px-Huffman_tree_2.svg.png)

# Où est-il utilisé ?
Cet algorithme est utilisé quasiment partout où l'on trouve de la compression. D'autres algorithmes de compression existent mais celui de Huffman garde le meilleur rapport facilité d'implémentation / efficacité. 

Quelques exemples qui utilisent cet algorithme: JPEG, PNG, ZIP ou encore MP3.  

# Comment ça marche ?
Tout d'abord, il faut compter le nombre d'occurrence de chaque lettre (il peut s'agir de n'importe quoi mais prenons des lettres pour l'exemple) dans la chaîne de caractères. Nous avons donc une fois chaque lettre avec un nombre d'occurrences associé, appelons ce nombre le poids.

Pour construire l'arbre nous devons commencer par la racine (le bas de l'arbre). Nous prenons les deux lettres ayant le poids le plus faible et les associons pour créer un nœud. Ce nœud n'aura aucune lettre mais aura 2 branches au bout desquelles se trouveront des lettres. Le poids de ce nœud sera la somme du poids des lettres.

Maintenant que ces deux lettres sont "rangées", nous ne prendront en compte plus que le nœud qui les contient. Nous allons utiliser ce nœud comme s'il s'agissait d'une lettre avec un poids et des branches. 

En réalité, dans le code, nous feront l'inverse: nous utiliserons les lettres comme si c'était des nœuds sans branche car nous aurons bien plus de nœuds que de lettres.

![](https://upload.wikimedia.org/wikipedia/commons/d/d8/HuffmanCodeAlg.png)
\ 
