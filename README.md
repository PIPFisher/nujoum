# Nujoum · نجوم

Nujoum est un ciel de nuit à partager entre amis. Chacun crée son ciel avec son prénom et partage son code (ABC-DEF) avec ses amis. Ses amis y déposent une étoile accompagnée d'un vœu, d'une dou'a, d'un souvenir ou d'un merci. Les messages restent scellés jusqu'au **31 décembre à minuit, heure du Maroc**. Seule la personne à qui appartient le ciel peut alors les lire.

**Site :** https://nujoum-2027.vercel.app

## Le projet

- Une seule page web, pensée pour le téléphone, en français et en arabe
- Connexion avec un compte Google : un compte = un seul ciel, retrouvable sur n'importe quel téléphone ; l'adresse e-mail n'est jamais montrée aux amis
- Une étoile par compte et par ciel, modifiable pendant 15 minutes après l'envoi ; un compte ne peut pas écrire dans son propre ciel, ni un autre compte du même téléphone
- Ouverture contrôlée par le serveur : aucun message ne peut être lu avant l'heure, même en modifiant la page
- Modération par la personne à qui appartient le ciel (une étoile supprimée ne peut pas être remise), et filtre contre les insultes courantes (français, darija, arabe)
- Liste d'amis avec présence en ligne, et bouton pour rendre une étoile
- Une « étoile mystère » par compte : son auteur reste secret, même après minuit. Elle coûte 5 points de la collection, le filtre anti-insultes s'applique et le destinataire peut la supprimer
- Avatars illustrés (filles, garçons, hijab) avec des accessoires de plus en plus spectaculaires à débloquer
- Messagerie simple entre amis qui se sont écrit une étoile chacun : texte seulement, sans liens ni numéros de téléphone, filtre contre les insultes, blocage possible
- Suppression du compte et du ciel à tout moment

## Avatars et récompenses

Chaque élève a un avatar fille ou garçon. La peau, les coiffures (dont le hijab), les couleurs, les yeux, la bouche et les tenues de base sont libres. Chaque étoile reçue ou envoyée rapporte un point. Les points débloquent :

| Points | Récompense |
|---|---|
| 1 à 4 | Lunettes, écharpe, casquette, bonnet |
| 5 à 9 | Djellaba, casque audio, maillot rouge et vert, lunettes de soleil, yeux étoilés |
| 10 à 20 | Tarbouch, caftan ou jabador, couronne de lune, ailes d'étoiles |
| 5 à 18 | Décors de ciel : Aurore, Merzouga, Essaouira, Nuit des lanternes |

Huit badges récompensent aussi les étoiles reçues et envoyées. Seize titres à afficher sous son prénom (de « Rêveuse d'étoiles » à « Légende du ciel ») s'accordent au féminin ou au masculin, en français comme en arabe.

## Fonctionnement technique

| Élément | Rôle |
|---|---|
| `index.html` | Le site complet (HTML, CSS et JavaScript sans dépendance de build) |
| `firestore.rules` | Règles de sécurité de la base : date d'ouverture, un ciel par compte, droits de lecture et d'écriture |
| `og-image.png`, icônes, `manifest.webmanifest` | Aperçu des liens partagés et ajout à l'écran d'accueil |

Le site est servi par GitHub Pages. Les étoiles sont stockées dans Cloud Firestore (offre gratuite Spark), avec la connexion Google de Firebase Authentication. Dans les navigateurs intégrés (WhatsApp, Instagram…), où Google refuse la connexion, le site propose d'ouvrir la page dans Safari ou Chrome. Sans configuration Firebase, la page fonctionne en mode aperçu, avec les données gardées sur l'appareil.

La date d'ouverture est fixée à deux endroits : `revealISO` dans `index.html` et `timestamp.date(2027, 1, 1)` dans `firestore.rules`. Le Maroc étant à l'heure GMT depuis septembre 2026, minuit au Maroc correspond à 00:00 GMT.
