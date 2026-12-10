<!-- manual-i18n: source="1 - how MOQ1 works.md" sha256="bba12e0baf208a8eeef46942917a484303f429af217cee1b7cd84dde2030d5af" -->
_traduit de l'anglais ; en cas de différence, l'anglais fait foi. [original en anglais](../../1%20-%20how%20MOQ1%20works.md)_

# 1 - comment MOQ1 fonctionne

```
spec → twin → your agent builds → 1 unit → pilot → production
```

**spec.** un fichier par appareil, `device.yaml` : chaque commande et chaque réponse, avec des exemples en hexadécimal. chaque champ dit comment on le sait : vérifié sur le matériel, communauté, doc du fabricant, ou inconnu. on ne devine jamais un octet.

**plateforme.** des appareils de différentes usines partagent souvent une puce et un protocole. on écrit la plateforme une fois ; chaque appareil n'ajoute que ce qui change.

**jumeau.** parle les octets exacts de l'appareil, mauvais jours compris : connexions coupées, batterie faible, bracelet retiré du poignet.

**ton agent.** n'importe quel agent. `AGENTS.md`, un CLI avec `--json` sur chaque commande, et un serveur MCP.

**vraie unité.** même code. passe du jumeau au matériel avec un seul interrupteur.

**app en marque blanche.** web, android, ios. fonctionne avec chaque appareil. fais-en un fork, change un fichier, publie-la sous ta marque.

**ce qu'on ne fait pas :** les allégations médicales (pas de tension artérielle, pas de glycémie), l'enfermement, les prix cachés.

**avertissement.** le logiciel est fourni tel quel, sans garantie, les appareils MOQ1 sont des appareils de bien-être, pas des dispositifs médicaux, les développeurs sont responsables des lois des endroits où se trouvent leurs utilisateurs, et MOQ1 ne reçoit ni ne stocke les données de leurs utilisateurs. voir [7 - avertissement](7%20-%20disclaimer.md).
