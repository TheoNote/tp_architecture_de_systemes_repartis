# TP2 - Réponses aux questions à consigner

## Mission 1.3 : Directive `two_node: 1`

La directive :

```conf
two_node: 1
```

adapte le calcul du quorum pour un cluster composé de deux noeuds. Elle permet au noeud restant de conserver le quorum et de continuer à faire fonctionner les services lorsqu'un des deux noeuds tombe en panne.

Cette option est nécessaire sur un cluster de deux noeuds, sinon la perte d'un noeud ferait perdre automatiquement le quorum au second.

Elle est cependant dangereuse car en cas de coupure réseau entre les deux noeuds, chacun peut croire que l'autre est indisponible et continuer à fonctionner. Cette situation, appelée *split-brain*, peut provoquer des incohérences de données.

---

## Mission 2.4 : Groupe, resource-stickiness et migration-threshold

### Groupe

Le groupe `oreade_web` garantit que la VIP et le service nginx sont toujours exécutés sur le même noeud. Il impose également un ordre de démarrage et d'arrêt des ressources.

### resource-stickiness=100

Cette propriété évite les déplacements inutiles des ressources entre les noeuds. Une ressource déjà active sur un noeud a tendance à y rester.

### migration-threshold=2

Cette propriété définit le nombre d'échecs autorisés avant déplacement de la ressource. Après deux échecs du service nginx, Pacemaker migre automatiquement le groupe vers l'autre noeud.

---

## Mission 3.1 : Pourquoi utiliser `pcs resource clear`

La commande :

```bash
pcs resource move-with-constraint
```

crée une contrainte de localisation temporaire afin de forcer l'exécution d'une ressource sur un noeud précis.

La commande :

```bash
pcs resource clear
```

supprime cette contrainte.

Si cette contrainte n'est pas supprimée, la ressource reste artificiellement forcée sur le noeud choisi et Pacemaker ne peut plus gérer normalement son placement.