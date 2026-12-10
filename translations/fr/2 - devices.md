<!-- manual-i18n: source="2 - devices.md" sha256="9cc66fcff60ae0bb5dccf2204f46a4ccac771a7bb31e9f6b40ceb8ddc2006b93" -->
_traduit de l'anglais ; en cas de différence, l'anglais fait foi. [original en anglais](../../2%20-%20devices.md)_

# 2 - appareils

| appareil | type | jumeau | vrai matériel | commande |
|---|---|---|---|---|
| `band-qc-01` | bracelet sans écran | prêt | vérification cette semaine | bientôt |
| `ring-qc-01` | bague connectée | prêt | pas encore vérifié | bientôt |
| lunettes | lunettes connectées | prévu | prévu | prévu |

## band-qc-01

sans écran, toute la journée, longue autonomie.

- **lit :** fréquence cardiaque, HRV, SpO2, pas, sommeil, température de la peau, batterie
- **fait :** synchronisation de l'heure, retrouver l'appareil
- **à l'intérieur (spec du fabricant, pas encore vérifiée) :** nordic nRF54L15, capteur optique goodix GH3026, capteur de mouvement ST LSM6DSO

## ring-qc-01

même plateforme que le bracelet. la preuve que le deuxième appareil d'une plateforme prend des heures, pas des semaines. son jumeau tourne déjà et parle toute la spécification ; rien n'est encore vérifié sur une vraie bague, alors construis d'abord sur le jumeau.

## envie d'un autre appareil ?

[ouvre une issue](https://github.com/MOQ1-dev/manual/issues/new?title=Device%3A%20&body=Device%20%28name%20or%20link%29%3A%20%0AWhat%20you%27d%20build%3A%20%0AUnits%20%281-5%2C%2010-200%2C%20500%2B%29%3A%20) : l'appareil, ce que tu construirais, combien d'unités.
