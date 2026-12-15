| Scénario | RTO mesuré | Mécanisme de détection | Visible du client ? |
|-----------|------------|------------------------|---------------------|
| 3.1 standby | 2,5s | Bascule administrative demandée à Pacemaker (`pcs node standby`) | Oui, coupure brève |
| 3.1 move | 2,5s | Déplacement manuel de la ressource (`pcs resource move`) | Oui, coupure brève |
| 3.2 1ᵉʳ kill | 14s | Pacemaker détecte l'arrêt de nginx et le redémarre sur le même noeud | Oui |
| 3.2 2ᵉ kill | 11s | Dépassement de `migration-threshold=2` puis migration du groupe vers l'autre noeud | Oui |
| 3.3 poweroff | 2,5s | Détection de la perte du noeud par Corosync/Pacemaker puis redémarrage des ressources sur le noeud survivant | Oui, coupure brève |

```bash
no@n1:~$ sudo journalctl -u corosync -u pacemaker --since '-3 min' --no-pager | grep -iE 'lost|fenc|stonith|quorum|token'
déc. 15 14:20:07 n1 pacemaker-attrd[4346]:  notice: Node n2 state is now lost
déc. 15 14:20:07 n1 pacemaker-fenced[4344]:  notice: Node n2 state is now lost
déc. 15 14:20:07 n1 pacemaker-fenced[4344]:  notice: Purged 1 peer with id=2 and/or uname=n2 from the membership cache
déc. 15 14:20:07 n1 pacemaker-based[4343]:  notice: Node n2 state is now lost
déc. 15 14:20:07 n1 pacemaker-controld[4348]:  notice: Cluster does not have watchdog fencing device
déc. 15 14:20:07 n1 corosync[4332]:   [QUORUM] Sync members[1]: 1
déc. 15 14:20:07 n1 corosync[4332]:   [QUORUM] Sync left[1]: 2
déc. 15 14:20:07 n1 corosync[4332]:   [QUORUM] Members[1]: 1
déc. 15 14:20:08 n1 pacemaker-controld[4348]:  notice: Node n2 state is now lost
déc. 15 14:20:08 n1 pacemaker-schedulerd[4347]:  notice: On loss of quorum: Ignore
déc. 15 14:20:08 n1 pacemaker-schedulerd[4347]:  warning: Blind faith: not fencing unseen nodes
no@n1:~$ 
```