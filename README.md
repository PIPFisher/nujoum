# Nujoum — Mon ciel étoilé

Un ciel de nuit à partager entre amis. Chacun crée son ciel avec son prénom et envoie le lien. Les autres y déposent une étoile avec un vœu, une dou'a, un souvenir ou un merci. Les messages restent scellés jusqu'au **31 décembre 2026 à minuit, heure du Maroc** (1er janvier 2027, 00:00 GMT). Ensuite, seule la personne à qui appartient le ciel peut les lire.

- Site d'une seule page, pensé pour le téléphone, en français et en arabe
- Pas d'inscription : on écrit seulement son prénom (pas d'e-mail, de numéro ni de photo)
- Une étoile par personne et par ciel, modifiable jusqu'à l'ouverture
- La date d'ouverture est vérifiée par le serveur. Même en bidouillant le site, personne ne peut lire un message avant l'heure.
- La personne à qui appartient le ciel peut supprimer un message méchant après l'ouverture. Un filtre bloque aussi quelques insultes courantes (FR, darija, arabe).
- Un code secret permet de retrouver son ciel sur un autre téléphone
- Chacun a un avatar à habiller (peau, cheveux ou hijab, yeux, bouche, tenue, accessoire)
- Chaque étoile reçue ou envoyée rapporte 1 point. Les points débloquent des tenues (djellaba, caftan, maillot rouge et vert…), des accessoires (tarbouch, couronne de lune, ailes d'étoiles…) et des décors de ciel (Aurore, Merzouga, Essaouira, Nuit des lanternes)
- Huit badges récompensent les étoiles reçues et envoyées
- On ne peut pas déposer d'étoile dans son propre ciel, ni deux étoiles dans le même ciel, ni signer avec un prénom déjà présent

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | Le site complet |
| `firestore.rules` | Règles de sécurité de la base Firebase (date d'ouverture, droits de lecture) |
| `og-image.png` | Image d'aperçu quand le lien est partagé sur WhatsApp |
| `icon-192.png`, `icon-512.png`, `manifest.webmanifest` | Icône pour « Ajouter à l'écran d'accueil » |
| `.nojekyll` | Fichier vide pour GitHub Pages |

Sans configuration Firebase, le site tourne en **mode aperçu** : tout fonctionne, mais les étoiles restent sur le téléphone. Un bouton permet de voir le site comme au 1er janvier.

## Mise en ligne (environ 15 minutes)

### 1. Firebase (stockage des étoiles)

1. Aller sur https://console.firebase.google.com et créer un projet (par exemple `nujoum`). Google Analytics n'est pas utile.
2. Rester sur l'offre gratuite **Spark** et ne pas ajouter de carte bancaire. Si un jour le quota gratuit est dépassé, le site s'arrête simplement jusqu'au lendemain, sans aucun frais.
3. **Authentication** → Commencer → onglet *Sign-in method* → activer **Anonyme**.
4. **Firestore Database** → Créer une base → emplacement `eur3 (Europe)` → mode production.
5. Dans Firestore, onglet **Règles** : remplacer tout le contenu par celui de `firestore.rules`, puis **Publier**.
6. Roue dentée → **Paramètres du projet** → *Vos applications* → icône Web `</>` → enregistrer l'app (sans Hosting). Copier l'objet `firebaseConfig` affiché.
7. Dans `index.html`, en haut du script, remplacer `firebase: null,` par la configuration copiée :

```js
firebase: {
  apiKey: "…",
  authDomain: "nujoum-xxxx.firebaseapp.com",
  projectId: "nujoum-xxxx",
  storageBucket: "…",
  messagingSenderId: "…",
  appId: "…"
},
```

Ces valeurs ne sont pas des secrets : elles sont faites pour être dans le site. Ce sont les règles Firestore qui protègent les messages.

### 2. GitHub Pages (l'adresse du site)

1. Créer un dépôt public, par exemple `nujoum`. Pour une adresse sans pseudo, créer une organisation GitHub `nujoum` et y mettre un dépôt `nujoum.github.io`.
2. Y envoyer tous les fichiers du dossier.
3. *Settings* → *Pages* → *Deploy from a branch* → `main` / `(root)` → Save. Le site est en ligne au bout d'une minute.
4. Dans `index.html`, remplacer `SITE_URL` dans la balise `og:image` par l'adresse du site (ex. `https://nujoum.github.io`) et mettre la même adresse dans `siteUrl`. C'est ce qui affiche la belle image dans WhatsApp.

### 3. Autoriser le domaine dans Firebase

Firebase → **Authentication** → *Settings* → *Domaines autorisés* → ajouter le domaine du site (ex. `nujoum.github.io`).

### 4. Vérifier

1. Sur un téléphone, ouvrir le site, créer un ciel et noter le code secret.
2. Envoyer le lien à un autre téléphone (ou l'ouvrir en navigation privée) et déposer une étoile.
3. L'étoile apparaît en direct dans le ciel du premier téléphone, sans pouvoir être lue avant le 31 à minuit.

## Changer la date d'ouverture

La date est écrite à deux endroits, qu'il faut changer ensemble :

- `index.html` → `revealISO: "2027-01-01T00:00:00Z"`
- `firestore.rules` → `timestamp.date(2027, 1, 1)` (puis republier les règles)

Le Maroc est à l'heure GMT depuis le 20 septembre 2026 : minuit au Maroc correspond donc à 00:00 GMT.
