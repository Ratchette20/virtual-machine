# Anime Tracker — correcteur d'images (Cloudflare Worker, gratuit)

Toutes les 30 minutes, ce Worker :

1. lit dans Firestore les entrées `image_globale` **sans image** (signalées par les utilisateurs ou introuvables) ;
2. demande à **Gemini** quels titres chercher (à partir du titre, de la saison et du lien `sourceUrl` de la page) ;
3. cherche sur **AniList**, puis Gemini choisit le candidat qui correspond **exactement** (bonne saison / bon film) ;
4. si la confiance est ≥ 0,8 : écrit l'image (lien AniList stable) dans `image_globale` — les utilisateurs la reçoivent à leur prochaine synchro. Sinon : il note l'échec et laisse l'entrée dans `admin-images.html`.

Il garde un historique dans Firestore :
- sur chaque entrée `image_globale` : `autoAttempts`, `lastAutoAttemptAt`, `autoNote` (3 essais maximum, 1 par jour) ;
- un document par passage dans `image_fixer_runs/` : titres traités et **nombre de requêtes** (Gemini, AniList, lectures/écritures Firestore) pour voir si ça varie.

> **Le dépôt est public : ne mets jamais une clé dedans.** Les clés vont dans les *secrets* Cloudflare (étape 3).

---

## Ce qu'il te faut

| Quoi | Où |
|---|---|
| Compte Cloudflare (gratuit) | cloudflare.com |
| Clé Gemini | aistudio.google.com/apikey |
| Clé de compte de service Firebase (fichier JSON) | Console Firebase → ⚙ Paramètres du projet → **Comptes de service** → *Générer une nouvelle clé privée* |

Si Firestore répond **403** : dans la console Google Cloud → IAM, donne le rôle **Utilisateur Cloud Datastore** à ce compte de service.

---

## Déploiement (étape 5, en détail)

### Méthode A — depuis le tableau de bord Cloudflare (aucune installation)

Les noms des menus peuvent légèrement changer ; l'idée reste la même.

1. **Workers & Pages** → **Create** → **Import a repository** (connexion à GitHub).
2. Autorise Cloudflare à accéder à GitHub, choisis le dépôt **Ratchette20/virtual-machine**, branche `main`.
3. Nom du projet : **`anime-tracker-image-fixer`** (il doit être identique au `name` de `wrangler.jsonc`).
4. Commande de déploiement : laisse `npx wrangler deploy`. Clique sur **Deploy**.
5. Ouvre le Worker créé → **Settings** → **Variables and Secrets** → **Add**, type **Secret** :
   - `GEMINI_API_KEY` = ta clé Gemini
   - `FIREBASE_SERVICE_ACCOUNT` = **tout le contenu** du fichier JSON (de `{` à `}`)
   - `RUN_TOKEN` = un mot de passe de ton choix (sert uniquement pour tester à la main, étape suivante)
6. Chaque modification poussée sur GitHub est redéployée automatiquement.

### Méthode B — avec la ligne de commande

```bash
# Node.js 18+ requis
git clone https://github.com/Ratchette20/virtual-machine && cd virtual-machine
npm install
npx wrangler login
npx wrangler secret put GEMINI_API_KEY             # colle la clé
npx wrangler secret put FIREBASE_SERVICE_ACCOUNT   # colle tout le JSON
npx wrangler secret put RUN_TOKEN                  # un mot de passe de test
npx wrangler deploy
```

---

## Tester sans rien écrire

Le réglage `DRY_RUN` vaut `"1"` dans `wrangler.jsonc` : le Worker lit et réfléchit, mais **n'écrit rien**.

1. Ouvre : `https://anime-tracker-image-fixer.<ton-sous-domaine>.workers.dev/run?token=TON_RUN_TOKEN`
   (l'adresse exacte est affichée sur la page du Worker).
2. Tu obtiens un résumé JSON : titres traités, image choisie, confiance, et le nombre de requêtes.
3. Regarde si les choix sont bons sur quelques animés difficiles.
4. Quand tu es satisfait, passe `"DRY_RUN": "0"` dans `wrangler.jsonc`, puis envoie la modification sur GitHub.

Les logs sont aussi visibles dans le tableau de bord (Worker → **Logs**) ou avec `npx wrangler tail`.

---

## Limites de l'offre gratuite (documentation Cloudflare)

- 10 ms de CPU et **50 sous-requêtes** par passage (l'attente réseau ne compte pas dans les 10 ms).
- Le Worker traite donc **4 entrées maximum par passage** (`MAX_PER_RUN`) et s'arrête si le budget de sous-requêtes (`SUBREQUEST_BUDGET`, 40) est dépassé. Les entrées restantes sont reprises au passage suivant.
- Si le quota Gemini est atteint (HTTP 429), le passage s'arrête sans pénaliser les entrées.
- Si tu vois des erreurs « CPU time limit » dans les logs, c'est la signature du jeton Google qui dépasse 10 ms : dis-le moi, on adaptera.

## Réglages (`wrangler.jsonc` → `vars`)

| Variable | Défaut | Rôle |
|---|---|---|
| `DRY_RUN` | `"1"` | `"1"` = ne rien écrire |
| `GEMINI_MODEL` | `gemini-2.5-flash` | à changer si ce nom n'existe plus |
| `MAX_PER_RUN` | `4` | entrées traitées par passage |
| `MAX_ATTEMPTS` / `RETRY_AFTER_HOURS` | `3` / `24` | essais par entrée, délai entre deux essais |
| `MIN_CONFIDENCE` | `0.8` | confiance minimale de Gemini |
| `USE_URL_CONTEXT` | `"0"` | `"1"` = Gemini lit la page du lien (à tester : dépend de ton forfait Gemini) |

Pour changer la fréquence : `triggers.crons` (heure UTC).

## Tests

```bash
npm install
npm test     # faux Firestore/Gemini/AniList, aucun réseau réel
```
