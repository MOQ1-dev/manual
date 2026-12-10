<!-- manual-i18n: source="3 - agent prompts.md" sha256="75d7f291dee867a550b81c93646e43637f5b651b597629b0d2ac5a3cbebc38c1" -->
_traduit de l'anglais ; en cas de différence, l'anglais fait foi. [original en anglais](../../3%20-%20agent%20prompts.md)_

# 3 - prompts pour agents

colle-les dans n'importe quel agent. écris dans ta propre langue. (ils pointent vers le dépôt du code, [github.com/MOQ1-dev/moq1](https://github.com/MOQ1-dev/moq1).)

**construire une app**

```
lis AGENTS.md dans https://github.com/moq1-dev/moq1. lance le jumeau band-qc-01 et
construis une app qui affiche la fréquence cardiaque en direct et un résumé
d'entraînement. teste une connexion coupée et une batterie faible sur le jumeau.
```

**changer la marque de l'app en marque blanche**

```
fais un fork de l'app en marque blanche MOQ1 pour <web | android | ios>. change sa marque
pour <nom> en n'utilisant que brand.json. active l'intégration <salle de sport | sommeil | bien-être>.
montre-moi sur le jumeau.
```

**ajouter le bracelet à mon app existante**

```
lis docs/integrate dans le dépôt MOQ1. ajoute band-qc-01 à ce code avec le SDK MOQ1.
teste sur le jumeau via le serveur MCP de MOQ1. ne touche ni à ma connexion
ni à mon modèle de données.
```

**ajouter un nouvel appareil**

```
voici un SDK de fabricant. lis le format de spec MOQ1 et les plateformes existantes.
étends une plateforme ou écris-en une nouvelle. marque chaque champ avec sa source.
n'invente jamais un octet.
```

**vérifier un vrai appareil**

```
un vrai band-qc-01 est à côté de moi. lance la vérification MOQ1, enregistre 5 minutes pour le
jumeau, et dis-moi quels champs sont maintenant vérifiés et lesquels ne
correspondent pas à la spec.
```
