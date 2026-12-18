# TP4 – Réponses aux deux questions

## 1. Quelles sont les deux situations détectées par le déclencheur « split-brain suspecté » ?

Dans mon environnement OréadeTrack, la VIP `192.168.56.100` doit être portée par **un seul** des deux nœuds du cluster Pacemaker/Corosync (`n1` ou `n2`). La clé Zabbix `cluster.vip.local` vaut `1` quand le nœud porte la VIP et `0` sinon.

Mon déclencheur **« OreadeTrack : split-brain suspecte (VIP portee par 0 ou 2 noeuds) »**, de sévérité *Disaster*, utilise cette expression :

```text
last(/n1/cluster.vip.local)+last(/n2/cluster.vip.local)<>1 and nodata(/n1/cluster.vip.local,60s)=0 and nodata(/n2/cluster.vip.local,60s)=0
```

Le total devrait normalement valoir `1`. Une autre valeur signale deux situations possibles :

- **Somme = 2 : double portage de la VIP.** `n1` et `n2` indiquent tous les deux porter l'adresse IP virtuelle. C'est une anomalie qui peut traduire un *split-brain* : les deux nœuds peuvent tenter de fournir le même service, avec des réponses imprévisibles pour les clients. Il faut vérifier l'état réel du cluster avant de conclure à un split-brain.
- **Somme = 0 : aucun porteur de VIP.** La VIP n'est active sur aucun nœud. Le service devient inaccessible par cette adresse. Cela peut se produire quand le groupe `oreade_web` est volontairement désactivé ou quand la ressource VIP ne démarre pas. **Ce cas n'est pas un split-brain à proprement parler**, mais il est détecté par la même expression.

Les deux tests `nodata(...,60s)=0` exigent des données récentes pour les deux nœuds. Ils limitent le risque d'interpréter des valeurs anciennes comme une double attribution de VIP.

### Ce que j'ai observé pendant mon TP4

J'ai testé l'arrêt du groupe de ressources depuis `adm` avec :

```bash
ansible n1 -b -a "pcs resource disable oreade_web"
```

Pendant la panne, le tableau de bord **« Oreade - Exploitation »** indiquait :

| Indicateur | Valeur observée |
|---|---|
| Disponibilité HTTP de la VIP | `0` |
| Nœuds en ligne | `2` |
| VIP portée par `n1` | `0` |
| VIP portée par `n2` | `0` |

La somme des porteurs était donc **0**. Les alertes « split-brain suspecté » et « VIP ne répond plus » sont apparues. Le test du **18 décembre 2026** a aussi produit des notifications automatiques dans `tp4-alerts.log` : anomalie de portage à **12:23:16** et indisponibilité HTTP à **12:23:27**. Après réactivation du groupe, leurs résolutions ont été enregistrées à **12:24:01** et **12:23:54**, respectivement.

Ce test confirme l'absence de VIP lorsque le groupe est arrêté, **pas** une double attribution. Le déclencheur « cluster dégradé » ne s'est pas activé, car `n1` et `n2` étaient toujours en ligne.

## 2. Quelle différence entre `enabled` pour l'agent Zabbix et pour Nginx ?

Dans systemd, **`enabled`** indique si un service est configuré pour démarrer automatiquement au démarrage de la machine. **`active`** indique s'il est effectivement en cours d'exécution à l'instant présent. Un service peut donc être `active` tout en étant `disabled`.

### Agent Zabbix 2 : `enabled: true`

L'agent `zabbix-agent2` doit démarrer automatiquement sur **les deux nœuds**, même lorsqu'un nœud ne porte pas la VIP. Il doit continuer à fournir les sondes `cluster.nodes.online` et `cluster.vip.local`, afin que Zabbix surveille aussi le nœud passif. Le rôle Ansible `monitoring` prévoit donc un agent démarré et activé au boot.

### Nginx : `enabled: false`

Nginx est contrôlé par **Pacemaker**, au moyen de la ressource `oreade_nginx` dans le groupe `oreade_web`, avec la VIP `oreade_vip`. Il ne doit pas démarrer automatiquement de façon indépendante sur les deux machines : Pacemaker doit pouvoir choisir le nœud actif, démarrer Nginx au bon endroit et l'arrêter lors d'une bascule ou d'un arrêt de ressources.

Sur le nœud actif, Nginx peut ainsi être **`active` mais `disabled`** dans systemd : il tourne parce que Pacemaker l'a démarré, sans être configuré pour se lancer automatiquement au boot.

**En résumé :** l'agent Zabbix est un outil de supervision qui doit être disponible sur tous les nœuds ; Nginx est une ressource applicative dont le cycle de vie est géré par le cluster.
