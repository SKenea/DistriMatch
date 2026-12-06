# TST-04 — Les tests fonctionnels lisent leurs propres fiches

- **Lot** : EPIC-R8 (tests indépendants de la démo) · **Gravité** : moyen · **Niveau conseillé** : sonnet, relecture Opus
- **Branche** : `test/tst-04-fixture-fonctionnelle` (EXISTE DÉJÀ, partie de `dev`, avec les deux fixtures non commitées) · **Taille** : `tests/functional/helpers.js` + imports des specs + 1 test

## But
Le jour où la démo est effacée de la vraie base, les tests fonctionnels restent verts : ils ne
lisent plus jamais les fiches, notes, états ou avis de la vraie base.

## User story
En tant que Stéphane, je veux que les tests fonctionnels lisent leurs propres fiches, afin qu'ils
restent verts quand la base ne contient plus la démo.

**Critères d'acceptation**
- [ ] Toute page de test fonctionnel (via `setupApp`, la page par défaut de Playwright, ou
  `newTestContext`) reçoit en GET des données simulées pour : `distributors` (avec `products`
  embarqués), `distributor_ratings`, `distributor_operators`, `distributor_status`,
  `product_availability`, `reviews`.
- [ ] Les ids utilisés en dur (`dist-005`, `dist-007`…) existent dans la fixture.
- [ ] Un test garde-fou prouve que les fiches chargées sont exactement celles de la fixture.
- [ ] `npm run test:functional` vert (instables notés, pas corrigés).

## Contexte (déjà fait par Opus)
- `tests/fixtures/distributors.json` : 25 fiches `dist-001`..`dist-025` au format ligne Supabase
  (colonnes `DISTRIBUTOR_PUBLIC_COLUMNS` + `products: [{id, name, price, available}]`), copie des
  fiches de démo de la base le 2026-12-06.
- `tests/fixtures/distributor_ratings.json` : `[{distributor_id, avis, moyenne}]` des mêmes fiches.
- L'app lit les fiches par UNE requête : `GET /rest/v1/distributors?select=...,products(...)`
  (`js/app.js:99`), puis `distributor_ratings`, `distributor_operators`, et la RPC `my_distributors`.
- Playwright : une route posée sur la **page** l'emporte sur une route posée sur le **contexte**.
  Les tests qui simulent déjà une table (`routeDistributors`, `routeSignals`, routes de
  `distributor_status` ligne ~140 de helpers.js…) le font sur la page : ils gardent la priorité.

## Avant de coder
**Lire en entier** : `tests/functional/helpers.js`, `playwright.config.js`.

**Contrôles** :
```bash
grep -n "export async function setupApp" tests/functional/helpers.js        # 1 ligne
grep -n "export async function newTestContext" tests/functional/helpers.js  # 1 ligne
grep -ln "from '@playwright/test'" tests/functional/*.spec.js               # les specs (11 environ)
node -e "console.log(require('./tests/fixtures/distributors.json').length)" # 25
```

## Étapes
1. **helpers.js** — ajouter `routePublicData(context)` : lit les deux fixtures (`fs` + `path`,
   chemin relatif au fichier via `import.meta.url`) et pose sur le CONTEXTE, par prédicat sur
   `url.pathname.endsWith('/rest/v1/<table>')`, pour la méthode GET seulement (sinon
   `route.fallback()`) :
   `distributors` -> fixture distributors ; `distributor_ratings` -> fixture ratings ;
   `distributor_operators`, `distributor_status`, `product_availability`, `reviews` -> `[]`.
   Réponse : `status 200`, `contentType: 'application/json'`. Si la requête porte l'en-tête
   `accept: application/vnd.pgrst.object+json` (maybeSingle / single), répondre avec le premier
   élément filtré ou `null`… plus simple : pour `distributor_ratings` filtrer sur le paramètre
   `distributor_id=eq.<id>` s'il est présent, et pour un accept `object+json` renvoyer l'objet
   (ou status 406 si aucun, comme PostgREST). Garder ça court.
2. **helpers.js** — exporter `test` étendu :
   ```js
   import { test as base, expect } from '@playwright/test';
   export const test = base.extend({
       context: async ({ context }, use) => { await routePublicData(context); await use(context); }
   });
   export { expect };
   ```
   et appeler `routePublicData(context)` dans `newTestContext` (avant le `return`).
   `setupApp` n'a rien de plus à faire (son `context` vient du fixture étendu) ; s'il est appelé
   avec un contexte de `newTestContext`, ce contexte est déjà routé.
3. **Chaque `tests/functional/*.spec.js`** — remplacer l'import de `test` (et `expect`) depuis
   `@playwright/test` par l'import depuis `./helpers.js`. Ne rien changer d'autre dans les tests,
   sauf l'étape 5.
4. **Garde-fou** — dans `tests/functional/donnees.spec.js` (ou le spec le plus proche des données),
   test `TST-04 : les fiches viennent de la fixture, jamais de la vraie base` : `setupApp`, puis
   `expect(ids triés de AppState.distributors).toEqual(ids triés de la fixture)` (lire la fixture
   dans le test). Il faut que les fiches locales (`snackmatch_user_distributors`) soient vides,
   ce qui est le cas d'un contexte neuf.
5. **Tests qui échouent ensuite** parce qu'ils dépendaient de VRAIES données (signaux récents de
   la démo, avis de la démo, exploitant réel…) : leur donner une route explicite sur la page avec
   les données dont ils ont besoin (les aides existantes de helpers.js d'abord : `routeSignals`…).
   INTERDIT : relâcher une assertion, `skip`, changer une valeur attendue pour coller au résultat.
   Si un test ne peut pas être rendu déterministe sans changer ce qu'il vérifie : s'arrêter
   (statut BESOIN DE CONTEXTE) et le décrire.

## Tests
- **Fichier** : `tests/functional/donnees.spec.js` · **Nom** : `TST-04 : les fiches viennent de la fixture, jamais de la vraie base`
- **Doit échouer avant les étapes 1-3** parce que la vraie base contient en plus une fiche
  ajoutée par un membre (`user-…`) : les ids diffèrent de la fixture. L'écrire et le lancer
  AVANT les étapes 1-3, montrer la sortie rouge.

## Vérification (dans l'ordre)
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/    # 200 sinon lancer : npx http-server -p 8080 -c-1 -s (en arrière-plan)
npx playwright test --project=functional -g "TST-04"             # vert
npm test                                                          # vert
npm run test:functional                                           # vert (en arrière-plan, ~10 min)
```

## Hors périmètre
- Le code de l'app (`js/`, `index.html`) : rien à toucher.
- Les E2E, `db.test.js` (stories TST-05, TST-06).
- Corriger un test instable.

## Pièges connus
- Le glob `'**/rest/v1/distributors*'` attraperait aussi les écritures : utiliser le prédicat.
- `route.fallback()` (pas `continue()`) pour laisser passer vers les routes de page suivantes.
- Les fins de ligne : garder celles de chaque fichier.
- Ne pas committer `test-results/`.

## Terminé quand
- [ ] Test garde-fou vu rouge puis vert
- [ ] Vérifications vertes
- [ ] Commit(s) sur la branche : `git add` fichier par fichier (fixtures + helpers + specs + cette fiche)
- [ ] TST-04 cochée dans BACKLOG.md
- [ ] PR vers **dev**, non fusionnée

## Modèle de PR
**Titre** : `test(functional): fiches de test locales, indépendantes de la démo (TST-04)`
