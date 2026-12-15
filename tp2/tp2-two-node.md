# TP2 – Explication de `two_node: 1`

La directive :

```conf
two_node: 1
```

adapte le calcul du quorum pour un cluster composé de deux noeuds. Elle permet au noeud restant de conserver le quorum et de continuer à faire fonctionner les services lorsqu'un des deux noeuds tombe en panne.

Cette option est nécessaire sur un cluster de deux noeuds, sinon la perte d'un noeud ferait perdre automatiquement le quorum au second.

Elle est cependant dangereuse car en cas de coupure réseau entre les deux noeuds, chacun peut croire que l'autre est indisponible et continuer à fonctionner. Cette situation, appelée *split-brain*, peut provoquer des incohérences de données.