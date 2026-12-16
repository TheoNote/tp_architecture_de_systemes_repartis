# TP3 - Réponses aux questions à consigner

## Mission 2.2 – Différences détectées sur n2 avec `--check --diff`

Le mode simulation a mis en évidence plusieurs écarts entre la configuration réelle et l'état décrit par le rôle Ansible :

- création du répertoire `/var/www/oreade/uploads` ;
- ajout de la ligne `Deploye par Ansible` dans `index.html` ;
- ajout du commentaire indiquant que la configuration est gérée par Ansible ;
- ajout de l'en-tête HTTP `X-App-Version: 1.0` dans la configuration nginx ;
- installation du paquet `iputils-arping`.

Ces différences montrent que la configuration du service n'était pas encore totalement conforme à l'état de référence décrit par le code Ansible.

## Mission 3.3 – Rolling update

### Que permet `serial: 1` que `max_fail_percentage: 0` ne permet pas ?

`serial: 1` impose la mise à jour d'un seul noeud à la fois et garantit qu'un noeud continue à fournir le service pendant les opérations.

### Que permet `max_fail_percentage: 0` que `serial: 1` ne permet pas ?

`max_fail_percentage: 0` interrompt immédiatement le déploiement dès qu'une erreur est rencontrée afin d'éviter de propager une mise à jour défectueuse à tous les noeuds.

### Que se passerait-il sans `crm_resource --wait` ?

Le playbook continuerait son exécution avant la fin de la migration des ressources du cluster. Les étapes suivantes pourraient alors être exécutées alors que la VIP ou nginx sont encore en cours de déplacement, ce qui pourrait provoquer des erreurs ou une interruption du service.