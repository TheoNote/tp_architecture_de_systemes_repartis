# Mission bonus – Préférence de nœud et simulation à froid

Avec `prefers n1=50` et `resource-stickiness=100`, le groupe ne revient pas automatiquement sur `n1` après son redémarrage.

La ressource préfère rester sur le nœud où elle fonctionne déjà, car la stickiness (100) est supérieure à la préférence accordée à `n1` (50).

Pour provoquer un retour automatique vers `n1`, il faudrait une préférence supérieure à la stickiness, par exemple :

```bash
pcs constraint location oreade_web prefers n1=150
```

car :

```text
150 > 100
```

et Pacemaker considérerait alors `n1` comme plus avantageux que le maintien de la ressource sur `n2`.