# TP1 - Mission 3.3 : Limites de la solution

| Limite constatée | Preuve obtenue | Exigence pour le TP2 |
|---|---|---|
| L'état applicatif n'est pas répliqué | Le fichier `export-flotte-2026-10.csv` est visible avant la bascule puis disparaît après celle-ci. | Mettre en place une réplication des données ou un stockage partagé. |
| Rien ne garantit l'ordre « VIP après service » | La VIP et le service sont gérés séparément. Une mauvaise coordination peut rendre l'adresse disponible alors que le service ne l'est pas totalement. | Mettre en place une gestion coordonnée des ressources applicatives. |
| Aucune notion de quorum : un lien coupé → deux maîtres | En cas de coupure réseau entre les deux nœuds, chacun peut croire l'autre indisponible et devenir maître. | Ajouter un mécanisme de quorum et de prévention du split-brain. |
| La préemption fait basculer le service inutilement | Après redémarrage de n1, la VIP revient automatiquement sur n1 alors que n2 fournit déjà le service. | Utiliser l'option `nopreempt`. |
| Aucun compteur d'échec ni politique de re-tentative | Keepalived prend ses décisions sur l'état instantané de la sonde. | Mettre en place une gestion avancée des erreurs et des politiques de reprise. |

## Démonstration de la perte d'un fichier d'upload

Création du fichier :

```bash
export-flotte-2026-10.csv
```

Avant la bascule :

```bash
curl -s http://192.168.56.100/uploads/
```

Le fichier apparaît dans l'index du répertoire.

Après la bascule :

```bash
curl -s http://192.168.56.100/uploads/
```

Résultat :

```text
404 Not Found
```

Conclusion :

Les deux nœuds possèdent leur propre stockage local. Les données applicatives ne sont pas répliquées entre les serveurs.