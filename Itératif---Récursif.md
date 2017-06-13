# Itératif / Récursif

## Introduction

L'itératif et le récursif se retrouvent partout dans les structures de donnée. Que ce soit des listes chaînées ou un arbre, en programmation, il nous faut un moyen d'**expliquer** à l'ordinateur comment la parcourir. Dans le cas d'un arbre, l'itératif va privilégier un balayage vertical, et le récursif un balayage horizontal.

## Récursif

Le récursif est la méthode la plus simple à implémenter. Elle est la plus naturelle. Le principe est d'appeler une méthode dans l'objet parent qui va ensuite appeler la même méthode chez son(es) enfant(s) et ainsi de suite.

Pour que cela fonctionne, il faut que les objets aient tous une **méthode identique** et le **même nombre d'enfant(s)**. 

Pour mieux comprendre regardez la méthode récursive de l'arbre binaire:
```cs
// Fonction de lecture de l'arbre de manière récursive
// et inscription dans le tableau de correspondance
public void RecursiveReading()
{
    if (Letter == '\0')
    {
        // Parcourt les branches de droite
        Left.Signature = Signature + "0"; // La signature du noeud courant avec un 0 en plus
        Left.RecursiveReading();
         
        // Parcourt les branches de gauche
        Right.Signature = Signature + "1"; // La signature du noeud courant avec un 1 en plus
        Right.RecursiveReading();
     }
     else
     {
        // Écrit la correspondance dans la table
        BinaryTree.AddressMappingTable[Signature] = Letter;
     }
}
```
Lorsque cette méthode va être appelée sur le nœud "maître", le programme va partir du haut et va partir à droite à chaque intersection. À chaque fois qu'il ira à droite, il assignera la signature au nœud afin d'avoir le bon code lorsqu'il arrive à une lettre. Il tombera d'abord sur la lettre la plus à droite et l'inscrira dans le tableau de correspondance. Puis une fois qu'il a été à droite il va aller à gauche et ainsi de suite. 

Les deux principaux défauts de cette stratégie sont:
* La mémoire vive peut être surchargée s'il y a trop d'appels récursifs, car ils sont tous gardés en mémoire.
* Nous avons on contrôle très limité sur l'exécution de la boucle.

## Itératif

La méthode itérative est moins naturelle mais bien plus efficace. Bien qu'à première vue elle puisse paraître moins "sexy" car c'est une simple boucle while. Cette technique consiste à utiliser une liste intermédiaire sur laquelle s'opéreront plusieurs opérations. 

Cette liste intermédiaire va contenir d'abord le nœud maître. Tant que la liste n'est pas vide nous allons:
* Définir la signature des enfants
* Ajouter les enfants dans la liste
* Supprimer l'élément traité

Si on tombe sur une lettre, on n'ajoute pas d'enfants (vu qu'il n'y en a pas), on l'inscrit avec sa signature dans le tableau de correspondance.

Cette méthode peut se trouver n'importe où mais de préférence dans la class BinaryTree. Voici le code:
```cs
// Parcourt l'arbre de manière itérative
public void IterativeReading()
{
    var nodeList = new List<Node> {Nodes[0]}; // Faire une liste de noeuds à traiter

    while (nodeList.Count > 0)
    {
        if (nodeList[0].Letter != '\0') // Tester si c'est une feuille
        {
            AddressMappingTable[nodeList[0].Signature] = nodeList[0].Letter;
        }
        else
        {
            nodeList[0].Right.Signature = nodeList[0].Signature + "1";
            nodeList.Add(nodeList[0].Right);
            nodeList[0].Left.Signature = nodeList[0].Signature + "0";
            nodeList.Add(nodeList[0].Left);
        }
        nodeList.RemoveAt(0); // Supprimer le noeud traité
    }
}
```
Cette manière de faire est plus efficace car elle ne stock jamais tout l'arbre en mémoire. Uniquement des petits bouts d'arbre sont traité à chaque itération. Une fois qu'un nœud est traité, nous n'en n'avons plus besoin, nous pouvons le supprimer.