# TP1 - Mission 3 : Mesure du RTO

## 3.1 Panne de service (arrêt de Nginx)

Commande exécutée sur n1 :

```bash
systemctl stop nginx
```

Résultat de la mesure :

```bash
grep -c '000' /tmp/tp1-bascule-service.log
```

Résultat :

```text
10
```

Chaque sonde représente 0,5 seconde.

Calcul :

```text
RTO = 10 × 0,5 = 5 secondes
```

Après la bascule :

```bash
curl -s http://192.168.56.100/ | grep -o 'Servi par.*'
```

Résultat :

```text
Servi par : n2
```

### Explication

Le script de surveillance `chk_oreade.sh` est défini dans le bloc :

```conf
track_script {
    chk_oreade
}
```

Lorsque Nginx ne répond plus sur `/health`, la priorité de n1 est réduite :

```text
150 - 60 = 90
```

La priorité de n2 étant de 100 :

```text
90 < 100
```

n2 devient maître et récupère la VIP.

Avec `weight -20`, la priorité serait devenue :

```text
150 - 20 = 130
```

Comme :

```text
130 > 100
```

n1 serait resté maître malgré la panne du service et la VIP n'aurait pas basculé.

---

## 3.2 Panne brutale du serveur

Action réalisée :

- extinction brutale de n1 ;
- attente de la reprise du service via la VIP.

Observation :

```text
Dernière réponse : 14:58:50
Reprise du service : 14:58:57
```

Temps de reprise observé :

```text
≈ 7 secondes
```

### Comparaison

| Scénario | RTO |
|-----------|------|
| Arrêt du service nginx | 5 s |
| Arrêt brutal du serveur | ≈ 7 s |

### Explication

Lors de l'arrêt du service, l'échec est détecté localement par le script `chk_oreade.sh`.

Lors de l'arrêt brutal du serveur, aucun script local ne peut s'exécuter. Le nœud de secours doit attendre l'expiration des annonces VRRP (`advert_int × 3`) avant de considérer le maître comme perdu.

### Préemption VRRP

Après redémarrage de n1, la VIP revient automatiquement sur n1 car sa priorité est supérieure à celle de n2.

Cela provoque un second basculement alors que le service fonctionnait déjà correctement sur n2.

Problème identifié :

```text
Préemption VRRP
```

Contre-mesure :

```conf
nopreempt
```