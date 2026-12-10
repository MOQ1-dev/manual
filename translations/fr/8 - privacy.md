<!-- manual-i18n: source="8 - privacy.md" sha256="dd10d2980daca82b16de5e0f90189f2fc2d803476e09af02b04a2cdf3df59b85" -->
_traduit de l'anglais ; en cas de différence, l'anglais fait foi. [original en anglais](../../8%20-%20privacy.md)_

# 8 - confidentialité

**les données restent sur l'appareil par défaut.** les mesures d'un bracelet ou d'une bague vont à l'app, et l'app les garde sur le téléphone de l'utilisateur ou dans son navigateur. rien n'est envoyé à MOQ1.

**ce que tu essaies dans le playground et l'app hébergée reste dans ton navigateur.** les deux font tourner le jumeau dans la page. ils gardent certaines choses dans le stockage local de ton appareil : entraînements, nuits de sommeil, réglages, et envois de webhook qui ont échoué, conservés jusqu'à ce qu'on les réessaie ou que tu les supprimes. rien n'est envoyé à MOQ1. les webhooks ne partent que si le développeur les configure, et seulement vers l'adresse du développeur.

**MOQ1 ne fait tourner aucun serveur pour les données des apps.** il n'y a pas de compte MOQ1, pas de synchronisation cloud et pas d'envoi. on ne reçoit, ne stocke ni ne voit les données que produisent tes utilisateurs.

**le site web.** la vitrine de MOQ1 est faite de quelques fichiers statiques. elle ne pose aucun cookie, ne garde rien dans le stockage du navigateur, ne charge aucun script extérieur et ne lance aucune analyse d'audience de son côté ; sa politique de sécurité ne lui permet de charger que ses propres fichiers. comme tout site web, l'hébergeur qui sert les fichiers peut garder des journaux de requêtes ordinaires ; on ne s'en sert pas pour suivre les gens.

**si tu envoies des données ailleurs, elles sont à toi.** une app construite sur MOQ1 peut être configurée pour envoyer des mesures ailleurs, par exemple un webhook, un backend ou une plateforme de santé. si tu le fais, tu es responsable de ces données : préviens tes utilisateurs, demande leur consentement là où la loi l'exige, protège-les et supprime-les sur demande. voir [7 - avertissement](7%20-%20disclaimer.md) et le guide de conformité du dépôt du code : [docs/compliance](https://github.com/MOQ1-dev/moq1/tree/main/docs/compliance).
