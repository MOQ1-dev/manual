<!-- manual-i18n: source="7 - disclaimer.md" sha256="77782bc3616985a3e5c37492525004850c0c17f1d20119c93890d20e12eaca49" -->
_traduit de l'anglais ; en cas de différence, l'anglais fait foi. [original en anglais](../../7%20-%20disclaimer.md)_

# 7 - avertissement

logiciel fourni tel quel, sous les licences Apache-2.0 (code) et CC BY 4.0 (docs), sans aucune garantie. les appareils MOQ1 sont des appareils de bien-être, pas des dispositifs médicaux : ils ne diagnostiquent, ne traitent ni ne préviennent aucune affection. les développeurs sont responsables du respect des lois des endroits où se trouvent leurs utilisateurs. MOQ1 ne reçoit ni ne stocke les données de leurs utilisateurs.

## un peu plus en détail

**tel quel.** le code est sous Apache-2.0 et ce manuel sous CC BY 4.0. les deux sont fournis sans garantie : personne ne promet qu'ils fonctionnent pour ton cas, et tu les utilises à tes risques. chaque champ d'une spec d'appareil dit comment on le sait (vérifié, communauté, doc du fabricant, inconnu) ; rien de ce qui est marqué en dessous de vérifié n'a été prouvé sur une vraie unité.

**bien-être, pas médical.** les appareils MOQ1 donnent des mesures de bien-être comme la fréquence cardiaque, les pas, le sommeil et la température. ce ne sont pas des dispositifs médicaux. ils ne diagnostiquent, ne traitent ni ne préviennent aucune affection, et ils ne doivent pas être vendus ou décrits comme s'ils le faisaient. on ne couvre ni la tension artérielle ni la glycémie.

**les développeurs sont responsables de la conformité.** si tu construis une app ou un produit sur MOQ1, tu décides qui sont les utilisateurs et où ils vivent, et les règles de ces lieux s'appliquent à toi : droit de la vie privée, droit de la consommation, règles sur les produits et la radio, allégations marketing. le guide de conformité du dépôt du code est un point de départ, pas un conseil juridique : [docs/compliance](https://github.com/MOQ1-dev/moq1/tree/main/docs/compliance).

**aucune donnée d'utilisateur chez nous.** MOQ1 ne reçoit ni ne stocke les données de tes utilisateurs. voir [8 - confidentialité](8%20-%20privacy.md).

## règles de confidentialité avec lesquelles démarre une app MOQ1

**les réglages les plus stricts.** toute app faite dans le studio part de ceux-ci : partage coupé, consentement explicite, export et suppression inclus, âge minimum 16 et demandes sur les données traitées sous 30 jours.

**pays.** le sélecteur de pays du studio applique, en silence, les réglages des pays choisis ; avec plusieurs pays, les valeurs les plus strictes l'emportent. chaque pays apporte ces règles (les pages sont dans le dépôt du code) :

- états-unis : [HIPAA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-hipaa.md), [FTC health breach notification rule](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-ftc-hbnr.md)
- californie : les deux ci-dessus et [CCPA / CPRA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-california-ccpa-cpra.md)
- état de washington : les deux premières et [my health my data act (MHMDA)](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/us-washington-mhmda.md)
- royaume-uni : [UK GDPR et DPA 2018](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/eu-uk-gdpr.md)
- portugal, espagne, france, allemagne : [EU GDPR](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/eu-uk-gdpr.md)
- canada : [PIPEDA](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/canada-pipeda.md)
- australie : [Privacy Act 1988 et APPs](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/australia-privacy-act.md)
- brésil : [LGPD](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/brazil-lgpd.md) ; l'avis doit aussi exister en pt-BR
- chine : [PIPL](https://github.com/MOQ1-dev/moq1/blob/main/docs/compliance/china-pipl.md) ; âge minimum 14 et l'avis doit aussi exister en zh-CN
- mexique, et tout pays sans entrée dans la liste : les réglages les plus stricts ci-dessus

**modèles pour mineurs.** le modèle école est pour des mineurs : un parent ou un tuteur consent d'abord, ni noms ni classement individuel, seulement les totaux de la classe, partage coupé, et les réglages les plus stricts quel que soit le pays.

pas un conseil juridique ; vérifié le 2026-12-09. la conformité revient à qui construit l'app.
