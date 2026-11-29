# TP3 — Réponses

**Binôme :** Abdelkader Hamdi

**Environnement des mesures :** Windows 11 + Docker Desktop, Docker `29.1.5`, Docker Compose
`v5.0.1`, SonarQube Community Build `26.9.0.129388` en mode *Standard Experience*.
Toutes les valeurs (durées, pourcentages) sont celles relevées sur cette machine, en exécutant
réellement la stack et les suites de tests. Les captures demandées sont dans [`captures/`](captures/).

---

## Partie 1 — Pyramide des tests

### Q1

> **Question.** Pour chacun des dossiers `tests/unit`, `tests/component`, `tests/integration` et `tests/e2e`, indiquez : le niveau de la pyramide, l'outil utilisé, et si la stack Docker doit tourner pour l'exécuter.

| Dossier | Niveau de la pyramide | Outil | Stack Docker nécessaire ? |
|---|---|---|---|
| `tests/unit` | Base : tests **unitaires** (fonctions pures de `lib/cours.ts`) | Vitest (`vitest run`, couverture `v8`) | **Non** : aucune dépendance, ni navigateur, ni réseau |
| `tests/component` | Tests de **composant** (React dans un DOM simulé) | Vitest + **jsdom** + Testing Library (`CoursCard`, `CoursFilters`) | **Non** : le DOM est simulé, pas de serveur |
| `tests/integration` | Tests d'**intégration** (couche `lib/api.ts` ↔ vrai Strapi) | Vitest, `environment: node` (`// @vitest-environment node`) | **Oui** : il faut `strapi` (et son `postgres`) joignable sur `http://strapi:1337` |
| `tests/e2e` | Sommet : tests **de bout en bout** (navigateur réel) | **Playwright** + Chromium | **Oui** : toute la stack (`frontend`, `strapi`, `postgres`) doit tourner |

Tous les outils s'exécutent dans des conteneurs (services `unit`, `integration`, `e2e`), mais seuls
les deux derniers ont besoin que **l'application** tourne.

### Q2

> **Question.** Pourquoi la pyramide des tests est-elle large à la base et étroite au sommet ? Donnez au moins deux critères.

La pyramide est large à la base et étroite au sommet pour au moins deux raisons :

1. **Vitesse et coût.** Un test unitaire s'exécute en quelques millisecondes et ne demande aucune
   infrastructure ; un test E2E démarre un navigateur, une page, un réseau et une base : il coûte
   des centaines de fois plus cher. On peut donc écrire beaucoup d'unitaires, peu d'E2E.
2. **Précision du diagnostic et stabilité.** Un test unitaire pointe immédiatement la fonction et
   la ligne fautives ; un E2E dit seulement « l'utilisateur ne voit pas “1 h” », sans dire pourquoi
   (et il est plus fragile : réseau, timings, données). On réserve le sommet aux parcours
   utilisateurs critiques, ceux dont on veut la preuve de bout en bout.

---

## Partie 2 — Tests unitaires

### Q3

> **Question.** Combien de tests sont exécutés et combien échouent ? Recopiez le message d'échec et expliquez ce que signifient `Expected` et `Received`.

**17 tests** sont exécutés (9 dans `tests/unit/cours.test.ts`, 4 dans `CoursCard.test.tsx`,
4 dans `CoursFilters.test.tsx`) et **1 échoue** :

```text
FAIL  tests/unit/cours.test.ts > formatDuration > affiche une heure pleine sans minutes
AssertionError: expected '1 h 0' to be '1 h' // Object.is equality
Expected: "1 h"
Received: "1 h 0"
 ❯ tests/unit/cours.test.ts:39:32
```

- `Expected` (« attendu ») est la valeur **écrite dans le test** : `formatDuration(60)` doit
  afficher `"1 h"`, c'est la spécification.
- `Received` (« obtenu ») est la valeur **réellement produite** par le code : `"1 h 0"`.

L'écart entre les deux localise le bug : la fonction ajoute les minutes même quand elles valent 0.

### Q4

> **Question.** Quelle était la cause du bug dans `formatDuration` ? Expliquez pourquoi la correction fournie le résout.

**Cause.** `formatDuration` construisait toujours la chaîne `${hours} h ${rest}`, sans traiter le
cas `rest === 0`. Pour 60 minutes, `hours = 1` et `rest = 0`, d'où `"1 h 0"` au lieu de `"1 h"`.
Les autres cas (45, 90, 150) passaient parce que `rest` y est non nul.

**Correction.** Le ternaire `return rest === 0 ? `${hours} h` : `${hours} h ${rest}`;` ne concatène
les minutes que si elles existent. Pour 60 → `"1 h"` ; pour 90 → `"1 h 30"` ; pour 45 → `"45 min"`.

### Q5

> **Question.** Avant d'ajouter des tests : relevez la couverture (lignes, branches, fonctions) de `lib/cours.ts`. D'après le rapport HTML, quelles lignes ou branches ne sont pas couvertes ?

Après la correction du bug et **avant** l'ajout des deux tests, la couverture de `lib/cours.ts`
(rapport HTML `coverage/`, capture [`captures/couverture.png`](captures/couverture.png)) est :

| Fichier | Statements | Branches | Fonctions | Lignes |
|---|---|---|---|---|
| `lib/cours.ts` | 88,23 % | **78,57 %** | 85,71 % | **93,33 %** |

Non couvert :

- **ligne 48** : `return normalize(c.title).includes(needle) || c.topics.some(...)` — tout le
  chemin de **recherche** n'était jamais exécuté, car aucun test ne passait de `query` non vide ;
- les **branches** associées : le côté `false` de `if (needle === "")` (ligne 45) et les deux
  opérandes du `||` de la ligne 48.

(À titre indicatif, avant la correction du bug la couverture de branches était de 75 % : le
ternaire ajouté crée une branche de plus, désormais couverte par le test « heure pleine ».)

### Q6

> **Question.** Après l'ajout des deux tests fournis : quelle est la nouvelle couverture de `lib/cours.ts` ? Quelles lignes ou branches ces tests exécutent-ils qui ne l'étaient pas ? Reste-t-il quelque chose de non couvert, et pourquoi ?

Après l'ajout des deux tests fournis : **19 tests**, tous verts.

| Fichier | Statements | Branches | Fonctions | Lignes |
|---|---|---|---|---|
| `lib/cours.ts` | 94,11 % | **100 %** | 85,71 % | **100 %** |

Les deux tests exécutent enfin :

- `filterCours([], …)` → la liste vide renvoie `[]` (chemin `cours.filter` sur tableau vide) ;
- `filterCours(COURS, { query: "git", level: "debutant" })` → la ligne 48 : `normalize(c.title)`
  puis le `||` (`"Git et travail collaboratif".includes("git")` → vrai ; pour le cours `b`, sans
  mots-clés, `topics.some` renvoie faux) et le côté `false` de `needle === ""`.

**Reste non couvert :** une **fonction** sur sept (85,71 %) — la *callback* anonyme passée à
`c.topics.some(...)`. Elle n'est jamais appelée car, avec la requête `"git"`, le cours `d` est
retenu par son **titre** (court-circuit du `||`) et le cours `b` n'a pas de mots-clés. Pour la
couvrir, il faudrait chercher un mot présent uniquement dans les `topics` (par exemple
`filterCours(COURS, { query: "images" })`).

### Q7

> **Question.** Quelle différence entre couverture de lignes et couverture de branches ? Un code couvert à 100 % est-il forcément sans bug ? Justifiez avec un exemple tiré de ce TP.

- **Couverture de lignes** : pourcentage de lignes exécutables effectivement exécutées au moins
  une fois. Ici, 100 % des lignes de `cours.ts` après l'ajout des tests.
- **Couverture de branches** : pourcentage des **issues possibles** de chaque décision
  (`if`, ternaire, `&&`, `||`) qui ont été empruntées. Un `if` sans `else` a deux branches ; un
  ternaire aussi. La couverture de branches est plus exigeante : 100 % de lignes avec seulement
  78,57 % de branches au départ.

**Un code couvert à 100 % n'est pas forcément sans bug.** Exemple de ce TP : avant la correction,
les lignes de `formatDuration` étaient **toutes exécutées** (donc couvertes) par les tests 45/90/150,
mais le cas 60 produisait `"1 h 0"`. La couverture mesure ce qui est *exécuté*, pas ce qui est
*correct* : elle ne dit rien des valeurs aux limites que les tests n'assertent pas. De même, ici
100 % des lignes et des branches de `cours.ts` coexistent avec une fonction (la callback
`topics.some`) jamais exécutée.

---

## Partie 3 — Tests de composant

### Q8

> **Question.** Que vérifie `CoursCard.test.tsx` qu'un test unitaire de `formatDuration` ne vérifie pas ? Quel outil simule le navigateur, et dans quel fichier est-il configuré ?

`CoursCard.test.tsx` vérifie le **rendu et le comportement du composant**, ce qu'un test unitaire de
`formatDuration` ne peut pas voir :

- le titre est rendu dans un **lien** vers la fiche, avec `href="/cours/abc123"` (rôle `link`) ;
- la durée est **affichée formatée** (`"1 h 30"`) — c'est l'intégration de `formatDuration` dans le
  composant, pas la fonction seule ;
- le niveau est affiché avec son **libellé** (`"Intermédiaire"`) via `LEVEL_LABELS` ;
- les **mots-clés** sont rendus dans une liste accessible (`role="list"`, `aria-label="Mots-clés"`)
  et la liste **disparaît** quand `topics` est vide.

**Outil de simulation du navigateur :** **jsdom**, configuré dans `frontend/vitest.config.mts`
(`test.environment: "jsdom"`, `setupFiles: ["./tests/setup.ts"]` qui charge
`@testing-library/jest-dom/vitest` et le `cleanup` après chaque test).

### Q9

> **Question.** Pourquoi les tests recherchent-ils les éléments par rôle ou par texte (`getByRole`, `getByText`) plutôt que par classe CSS ?

Parce que les tests doivent refléter **ce que perçoit l'utilisateur** (et les technologies
d'assistance), pas l'implémentation :

- `getByRole` / `getByText` s'appuient sur la **sémantique accessible** (rôle, nom accessible,
  texte visible) : un lecteur d'écran ou un utilisateur voit la même chose ;
- ils **imposent l'accessibilité** : si le lien devient un `<div>` cliquable, le test échoue ;
- ils sont **robustes au refactoring** : changer une classe CSS, la structure des `div` ou le CSS
  ne doit pas casser un test ; une classe n'a aucune signification fonctionnelle et couple le test
  à des détails internes.

### Q10

> **Question.** Pourquoi n'y a-t-il pas de test de composant pour `app/page.tsx` ? Quel niveau de test le couvre ?

`app/page.tsx` est un **React Server Component** : il est `async`, appelle `await connection()`
(rendu à la requête) et `await getCours()` (accès réseau à Strapi). Il ne peut pas être rendu par
jsdom/Testing Library sans simuler tout le runtime serveur de Next (async components, streaming,
`Suspense`), ce qui testerait surtout des mocks et non le comportement réel.

Il est couvert au **niveau E2E** (Playwright) : les tests `parcours.spec.ts` ouvrent la vraie page,
cliquent, filtrent et vérifient les 6 cours — c'est le niveau adapté. La couche `lib/api.ts` qu'il
utilise est, elle, couverte par les tests d'intégration. C'est aussi pourquoi `app/**` est exclu du
calcul de couverture SonarQube (voir Q18).

---

## Partie 4 — Tests d'intégration

### Q11

> **Question.** Que vérifient les tests d'intégration qui n'est vérifié par aucun test unitaire ou de composant ?

Les tests d'intégration vérifient ce qu'aucun test unitaire ou de composant ne touche : **le contrat
réel entre le front et Strapi**, sur le réseau.

- l'**URL et les paramètres** envoyés : `/api/courses?sort=session:asc&pagination[pageSize]=100` ;
- les **en-têtes HTTP** (`X-Client-Password`) et le comportement en cas d'erreur (`404` → `null`,
  statut non-OK → exception) ;
- la **désérialisation** réelle du JSON de Strapi (`toCours` : `topics` filtrés, `summary` nul,
  types) ;
- les **données réellement présentes** : 6 cours, séances 1 à 6 triées — donc aussi la configuration
  Strapi (rôle public autorisé, seed exécuté au démarrage).

Les tests unitaires utilisent des objets JavaScript fabriqués à la main ; les tests de composant
aussi. Seule l'intégration prouve que le vrai serveur répond comme le code l'attend.

### Q12

> **Question.** Strapi arrêté : quel résultat et quel message obtenez-vous ? Pourquoi les tests unitaires passent-ils toujours ? À quoi sert `--no-deps` ?

**Strapi arrêté** (`docker compose stop strapi`), les 4 tests d'intégration échouent :

```text
FAIL  tests/integration/api.test.ts > … > renvoie les cours triés par séance
TypeError: fetch failed
Caused by: Error: getaddrinfo ENOTFOUND strapi
 ❯ getCours lib/api.ts:31:15
```

Durée : ~14,7 s (4 échecs). Le nom de service `strapi` n'est plus résolu par le réseau Docker.

**Les tests unitaires passent toujours** (19/19, ~2,2 s) car ils n'effectuent aucun appel réseau :
ce sont des fonctions pures (`cours.ts`) et du DOM simulé (jsdom). Ils ne dépendent d'aucun service.

**`--no-deps`** empêche `docker compose run` de démarrer les services listés dans `depends_on`
(`strapi`, `postgres`). Sans lui, Compose relancerait Strapi juste avant les tests, et l'on ne
testerait jamais le cas « API indisponible » : les tests repasseraient.

### Q13

> **Question.** Un test d'intégration en échec signale-t-il forcément un bug dans le code ? Citez deux autres causes possibles.

**Non.** Un test d'intégration en échec ne prouve pas un bug du code : il prouve que le système
observé ne se comporte pas comme attendu. Causes possibles hors bug applicatif (au moins deux) :

1. **l'environnement** : Strapi arrêté, pas encore *healthy*, mauvais `STRAPI_URL`, réseau Docker
   ou port incorrect — c'est exactement notre cas (`ENOTFOUND strapi`, aucun bug de code) ;
2. **l'état des données ou du contrat** : base vide (seed non exécuté), données modifiées (un cours
   supprimé → le test « 6 cours » échoue), schéma/permissions modifiés côté Strapi, ou régression
   d'API externe.

On peut y ajouter les timeouts/transitoires réseau et un test trop rigide (fixture supposant 6
cours). Bref : un échec d'intégration est un **signal**, à qualifier avant de conclure à un bug.

---

## Partie 5 — Tests de bout en bout

### Q14

> **Question.** Quel scénario échoue ? Que montrent la capture d'écran et la trace ? Quel lien avec la question Q3 ? Pourquoi échoue-t-il alors que vous avez déjà corrigé le bug en partie 2 ?

Le scénario qui échoue est **« la fiche du cours d'introduction affiche sa durée »**
(`tests/e2e/parcours.spec.ts:27`), après 5,8 s :

```text
Error: expect(locator).toBeVisible() failed
Locator: getByRole('main').getByText('1 h', { exact: true })
Expected: visible
Error: element(s) not found
```

- La **capture d'écran** du rapport ([`captures/playwright-echec.png`](captures/playwright-echec.png))
  montre la fiche « Introduction au DevOps » avec **« Durée : 1 h 0 »** : la page s'affiche, mais la
  durée n'est pas celle attendue.
- La **trace** (`test-results/…/trace.zip`, ouverte sur https://trace.playwright.dev) rejoue les
  étapes : navigation, clic sur le lien, vérification de l'URL puis du titre `h1` (OK), puis l'échec
  sur l'assertion de durée ; le `DOM snapshot` de l'étape finale montre `1 h 0`.

**Lien avec Q3 :** c'est **le même bug** (`formatDuration` sans traitement des heures pleines), vu
cette fois du point de vue de l'utilisateur. Le test échoue encore parce que le **conteneur
`frontend` exécute l'image construite en partie 0**, avant la correction : le code source est
corrigé, mais l'image déployée ne l'est pas. Il faut `docker compose up -d --build frontend`
(résultat : 4/4 tests verts en 3,4 s).

### Q15

> **Question.** Le même bug est détecté par un test unitaire et par un test E2E. Lequel permet de trouver la cause le plus vite ? Lequel prouve que l'utilisateur est touché ?

- Le **test unitaire** permet de trouver la **cause** le plus vite : il s'exécute en ~10 ms, isole
  la fonction, et son message donne la valeur attendue/obtenue et la ligne exacte
  (`cours.test.ts:39`, `formatDuration`). Aucun diagnostic à faire.
- Le **test E2E** prouve que **l'utilisateur est réellement touché** : navigateur réel, vraie stack,
  vraie page ; il montre l'écran fautif. En revanche il ne dit pas *où* est le bug.

Les deux sont complémentaires : l'unité localise et corrige vite, l'E2E valide l'impact et la
non-régression du parcours.

### Q16

> **Question.** Complétez le tableau avec vos mesures : nombre de tests, durée d'exécution et besoin de la stack, pour chaque niveau.

| Niveau | Nombre de tests | Durée d'exécution | Besoin de la stack ? |
|---|---|---|---|
| Unitaire + composant | **19** (11 + 4 + 4) | **≈ 2,2 s** (Vitest ; ~10 s avec le démarrage du conteneur) | **Non** |
| Intégration | **4** | **≈ 0,65 s** (649 ms) | **Oui** : `strapi` + `postgres` |
| E2E | **4** | **≈ 3,4 s** (4 réussis ; 8,9 s avec 1 échec) | **Oui** : `frontend` + `strapi` + `postgres` + Chromium |

### Q17

> **Question.** Qu'est-ce qu'un test « flaky » (instable) ? Quels mécanismes de Playwright utilisés ici (attente automatique, assertions `expect(...).toHaveCount`, etc.) réduisent ce risque ?

Un test **« flaky »** (instable) est un test qui donne parfois un résultat différent **sans que le
code ait changé** : il passe en local et échoue en CI, ou l'inverse. Causes typiques : attentes
implicites (`sleep`, animations), réseau, ordre d'exécution, données partagées, timeouts trop
courts.

Mécanismes de Playwright utilisés ici qui réduisent ce risque :

- **attente automatique** : les actions (`click`, `fill`) attendent que l'élément soit visible,
  stable et actionnable ; pas de `sleep` codé en dur ;
- **assertions web-first** : `await expect(...).toHaveCount(6)`, `toHaveText(...)`,
  `toBeVisible()` réessaient jusqu'au timeout (5 s) au lieu d'une photo instantanée — c'est ce qui
  rend l'échec fiable (il a bien attendu 5 s) ;
- **localisateurs sémantiques stricts** (`getByRole`, `getByText`) qui ne dépendent pas du CSS et
  échouent explicitement si plusieurs éléments correspondent ;
- **isolation** : un contexte/page neuf par test, `baseURL` fixe, données de seed déterministes ;
- **diagnostic** : `trace: "retain-on-failure"` et `screenshot: "only-on-failure"` permettent
  d'analyser un échec sans le reproduire ; `timeout: 30 s` et `retries: 0` évitent de masquer une
  instabilité par des relances automatiques.

---

## Partie 6 — SonarQube

### Q18

> **Question.** Collez votre `sonar-project.properties` complété et expliquez chaque valeur ajoutée. Pourquoi exclut-on `app/**` et `lib/api.ts` du calcul de couverture ?

```properties
# Identifiant unique du projet dans SonarQube
sonar.projectKey=tp3-cours
sonar.projectName=TP3 - Cours DevOps

# Code applicatif à analyser (dossiers séparés par des virgules)
sonar.sources=app,components,lib
# Code des tests
sonar.tests=tests

# Rapport de couverture produit par Vitest (format lcov)
sonar.javascript.lcov.reportPaths=coverage/lcov.info

# Fichiers ignorés par l'analyse
sonar.exclusions=node_modules/**,.next/**,coverage/**,playwright-report/**,test-results/**
# Fichiers exclus du calcul de couverture (voir question Q18)
sonar.coverage.exclusions=app/**,lib/api.ts,components/CoursList.tsx,components/DevOpsLoop.tsx,*.config.*

sonar.sourceEncoding=UTF-8
sonar.qualitygate.wait=true
```

- `sonar.projectKey` : identifiant **unique et stable** du projet dans SonarQube (`tp3-cours`).
- `sonar.sources` : les dossiers du **code applicatif** analysé (`app`, `components`, `lib`).
- `sonar.tests` : le dossier des **tests** (analysés séparément, comptés comme tests).
- `sonar.javascript.lcov.reportPaths` : chemin, **relatif au dossier `frontend/`** (base du scan),
  du rapport `lcov.info` produit par Vitest.
- `sonar.exclusions` : fichiers qui ne sont pas du code à analyser (dépendances, artefacts).
- `*.config.*` : fichiers de configuration (Vitest, Playwright, Next) hors périmètre de couverture.

**Pourquoi exclure `app/**` et `lib/api.ts` du calcul de couverture ?**

- `app/**` : ce sont des **Server Components** exécutés par le runtime de Next (async, `connection()`,
  fetch serveur). Vitest/jsdom ne les exécute pas ; le rapport lcov les verrait à 0 % alors qu'ils
  sont **couverts par les tests E2E**. Les inclure ferait chuter artificiellement la couverture et
  ferait échouer le gate pour de mauvaises raisons.
- `lib/api.ts` : il est couvert par les **tests d'intégration**, qui tournent dans un autre conteneur
  et ne produisent pas de lcov. Le run unitaire ne l'exécute jamais (il faudrait un vrai Strapi) :
  l'inclure afficherait 0 %.
- Même logique pour `CoursList.tsx` et `DevOpsLoop.tsx`, exercés par les tests E2E.

Attention : `sonar.coverage.exclusions` ne retire pas ces fichiers de l'**analyse** (ils restent
analysés pour les bugs, vulnérabilités, code smells et duplications) ; ils sont seulement retirés du
**pourcentage de couverture**.

### Q19

> **Question.** Analyse avec le Quality Gate TP3 : statut du gate et conditions en échec ; nombre de bugs, vulnérabilités, security hotspots et code smells ; couverture ; taux de duplication.

Analyse avec le gate **TP3** associé au projet, avant corrections : **gate en échec**
(capture [`captures/sonar-rouge.png`](captures/sonar-rouge.png)).

- **Statut : FAILED** — **1 condition en échec** : `Vulnerabilities is greater than 0` (1 > 0) ;
  la condition de couverture passe (`97,8 % ≥ 90 %`).
- **Bugs : 0**
- **Vulnérabilités : 1**
- **Security Hotspots : 0**
- **Code smells : 14**
- **Couverture : 97,8 %**
- **Duplication : 5,6 %**
- Dette technique : **1 h 03** (63 min).

Le scanner se termine alors en `EXECUTION FAILURE` à cause de `sonar.qualitygate.wait=true`
(comportement voulu).

### Q20

> **Question.** Expliquez la différence entre bug, vulnérabilité, security hotspot et code smell, avec un exemple tiré de votre rapport quand il en existe.

| Catégorie | Définition | Exemple dans ce rapport |
|---|---|---|
| **Bug** | Défaut qui produit un comportement **faux** à l'exécution (le code ne fait pas ce qu'il devrait). | **Aucun** (0 bug) : le bug de `formatDuration` n'est pas détecté par l'analyse statique, il l'a été par les tests. |
| **Vulnérabilité** | Faiblesse **exploitable** par un attaquant (injection, secret exposé, etc.). | `typescript:S2068` dans `lib/api.ts:4` : mot de passe **en dur** `"Tp3-Cours-2026!"`. |
| **Security Hotspot** | Zone **sensible** à vérifier manuellement : il n'y a pas de certitude que ce soit une faille, c'est au relecteur de juger. | **Aucun** (0). |
| **Code smell** | Code **correct** mais difficile à maintenir/comprendre (dette technique). | `typescript:S3776` (CRITICAL) : complexité cognitive 16 > 15 dans `describeResults` ; `typescript:S1128` : imports inutilisés ; `typescript:S6660` : `if` seul dans un `else`. |

### Q21

> **Question.** Ouvrez la vulnérabilité : quelle règle est en cause et quel est le risque ? Expliquez la correction fournie : d'où vient maintenant le mot de passe, et par quel chemin arrive-t-il jusqu'au code ? Pourquoi un secret dans le code est-il dangereux, même dans un dépôt privé ?

**Règle en cause :** `typescript:S2068` — *Credentials should not be hard-coded* (sévérité
**MAJOR**, type **Vulnerability**), sur `frontend/lib/api.ts:4`.

**Risque :** la valeur `Tp3-Cours-2026!` est le mot de passe du client auprès de l'API. Écrit dans
le code, il est visible par toute personne ayant accès au dépôt, il finit dans l'historique Git, les
images Docker, les copies et les journaux de CI ; il ne peut pas être changé sans modifier et
redéployer le code, et il peut être réutilisé pour appeler l'API Strapi.

**Correction fournie :** le secret vient maintenant de l'environnement.

```ts
// Mot de passe du client auprès de l'API (fourni par l'environnement)
const API_PASSWORD = process.env.STRAPI_CLIENT_PASSWORD ?? "";
```

**Chemin du secret :**

1. `.env` (local, non versionné) contient `STRAPI_CLIENT_PASSWORD=change-moi` ;
2. `docker-compose.yml` l'injecte dans le conteneur du frontend :
   `STRAPI_CLIENT_PASSWORD: ${STRAPI_CLIENT_PASSWORD}` (substitution Compose depuis `.env`) ;
3. la variable est disponible dans `process.env` du process Node qui exécute Next.js ;
4. `lib/api.ts` la lit et l'envoie dans l'en-tête `X-Client-Password` à Strapi.

**Pourquoi un secret dans le code est dangereux même dans un dépôt privé ?** Un dépôt privé n'est
pas un coffre-fort : il est cloné sur les postes, dupliqué (forks, sauvegardes), lu par des
prestataires, et son historique conserve la valeur même après suppression. Le secret fuit aussi par
les builds, les images, les logs et les exports. Enfin il ne peut pas être **révoqué/renouvelé**
sans livrer du code. Il faut passer par `.env` (hors Git), un gestionnaire de secrets en CI, et
révoquer tout secret déjà exposé.

### Q22

> **Question.** Quels code smells la correction fournie de `CoursList.tsx` fait-elle disparaître ? Pour chacun : règle, sévérité, explication, et ce qui, dans le nouveau code, règle le problème.

La correction de `CoursList.tsx` fait disparaître **5 code smells** (les 6 du fichier tombent à 1) :

| Règle | Sévérité | Explication | Ce qui règle le problème dans le nouveau code |
|---|---|---|---|
| `typescript:S1128` | MINOR | Import inutile `useEffect` | Import supprimé : seul `useState` reste. |
| `typescript:S1128` | MINOR | Import inutile `sortBySession` | Import supprimé : le tri est fait côté page, `CoursList` ne filtre que. |
| `typescript:S3776` | CRITICAL | Complexité cognitive de `describeResults` = **16** (> 15 autorisé), à cause des `if`/`else` imbriqués | La fonction est découpée en `describeEmpty` (logique « aucun cours ») + `describeResults` (ternaire court) : complexité sous le seuil. |
| `typescript:S6660` | MAJOR | « `If` statement should not be the only statement in `else` block » (ligne 17) | Les `else { if … }` sont remplacés par des **retours anticipés** et un ternaire. |
| `typescript:S6660` | MAJOR | Même règle (ligne 24), `else { if (count === 1) … }` | Le cas est absorbé par le ternaire `${count} cours` (`1 cours` s'écrit naturellement). |

Bilan après correction : `CoursList.tsx` passe de **6 à 1** code smell (reste `S6759`, props non
`readonly`), sa dette de **23 min à 5 min**, et le projet de **14 à 9** code smells.

### Q23

> **Question.** Où se trouve le code dupliqué ? Comment le supprimer ? (Ne le faites pas, décrivez seulement.)

Le code dupliqué est un **bloc de 24 lignes** présent à l'identique dans :

- `frontend/components/CoursCard.tsx` (à partir de la ligne 12) ;
- `frontend/app/cours/[documentId]/page.tsx` (à partir de la ligne 21).

C'est le bloc d'affichage des métadonnées : `<dl className="cours-meta">` avec les trois
`<div><dt>Séance|Durée|Niveau</dt><dd>…</dd></div>`, suivi de la liste `<ul className="topics"
aria-label="Mots-clés">`. SonarQube mesure 5,6 % de duplication (856 lignes ; 66,7 % pour
`CoursCard.tsx` et 40 % pour la page de détail).

**Comment le supprimer (sans le faire ici) :** extraire un composant partagé, par exemple
`frontend/components/CoursMeta.tsx`, qui reçoit `cours: Cours` et rend le `<dl>` + les mots-clés ;
puis l'utiliser dans `CoursCard` **et** dans la page de détail. Les deux fichiers ne gardent que
leur mise en page propre, et la duplication disparaît.

### Q24

> **Question.** Qu'est-ce que la dette technique dans SonarQube et comment est-elle exprimée ? Valeur avant et après vos corrections.

La **dette technique** dans SonarQube est l'**effort estimé pour corriger** les code smells (et
certaines pratiques) détectés : chaque règle a un coût de remédiation (ex. 5 min par occurrence) et
SonarQube les additionne. Elle est exprimée en **minutes** (l'interface la convertit en heures /
jours), et rapprochée du *rating* de maintenabilité.

- **Avant les corrections :** `sqale_index = 63` → **1 h 03** de dette (14 code smells).
- **Après les corrections :** `sqale_index = 45` → **45 min** (9 code smells), soit **18 min**
  gagnées — dont 18 min sur `CoursList.tsx` (23 → 5 min), les 45 min restantes venant des règles
  `S6759`, `S6772` et `S6844` non traitées par le TP.

### Q25

> **Question.** Que signifie « New Code » dans SonarQube ? Quelles conditions du gate TP3 portent sur le nouveau code ? Pourquoi SonarQube recommande-t-il de juger le nouveau code plutôt que le code global ?

Le **« New Code »** est l'ensemble du code **ajouté ou modifié depuis une référence** : version
précédente, branche de référence, ou période glissante (30 jours…). Ici, l'analyse indique
« New Code since November 29, 2026 · Started 10 minutes ago » (période *Previous Version*).

Le gate **TP3** contient, sur le **New Code**, les conditions par défaut conservées :

- `new_violations` — is greater than — **0** ;
- `new_coverage` — is less than — **80** ;
- `new_duplicated_lines_density` — is greater than — **3** ;
- `new_security_hotspots_reviewed` — is less than — **100**.

(et, sur le **code global**, les deux conditions du TP : `coverage < 90` et `vulnerabilities > 0`).

**Pourquoi juger le nouveau code ?** On ne peut pas exiger d'un projet existant qu'il corrige d'un
coup toute sa dette historique : le gate serait toujours rouge et plus personne ne le regarderait.
En jugeant le **diff**, on garantit que chaque modification **n'aggrave pas** la situation, on rend
le verdict actionnable par le développeur de la PR, et on assainit progressivement le code (le
*ratchet*). C'est la recommandation de SonarQube : *Clean as You Code*.

### Q26

> **Question.** Avec `sonar.qualitygate.wait=true`, que fait le scanner quand le Quality Gate est rouge ? Pourquoi est-ce utile dans un pipeline CI ?

Avec `sonar.qualitygate.wait=true`, le scanner, après avoir envoyé le rapport, **attend** que le
serveur ait fini de le traiter (jusqu'à 300 s) puis **interroge le verdict du Quality Gate**. Si le
gate est rouge, il termine en `EXECUTION FAILURE` avec un **code de sortie non nul** (et non 0
malgré une analyse techniquement réussie). C'est exactement ce qui s'est produit avant les
corrections :

```text
INFO  ------------- Check Quality Gate status
ERROR QUALITY GATE STATUS: FAILED
INFO  EXECUTION FAILURE
```

**Utilité en CI :** l'étape échoue naturellement, donc le pipeline s'arrête et la pull request ne
peut pas être fusionnée ; on n'a pas besoin de scripter l'appel à l'API ni de parser un rapport. Le
gate devient un **critère de livraison bloquant**, au même titre qu'un test rouge.

---

## Partie 7 — Synthèse

### Q27

> **Question.** Proposez l'ordre des étapes d'un pipeline CI pour ce projet (build, tests unitaires, intégration, E2E, analyse Sonar…) et justifiez-le. Quelles étapes doivent bloquer le merge d'une pull request ?

Ordre proposé pour le pipeline CI de ce projet :

1. **Installation / cache des dépendances** (`npm ci` avec cache) — prérequis de tout le reste.
2. **Lint + vérification de types** (`next lint`, `tsc --noEmit`) — quelques secondes, détecte les
   erreurs de syntaxe/typage avant tout.
3. **Build** (`next build`, image Docker) — vérifie que l'application compile ; un échec ici rend
   les tests inutiles.
4. **Tests unitaires + composant** (Vitest + couverture) — les plus rapides, sans infrastructure ;
   ils donnent le premier signal et produisent le `lcov.info` nécessaire à SonarQube.
5. **Tests d'intégration** (Vitest contre Strapi + PostgreSQL) — plus lents, nécessitent la stack ;
   ils valident le contrat réseau.
6. **Tests E2E** (Playwright sur la stack complète) — les plus lents/fragiles, réservés aux parcours
   critiques ; on les lance après que les niveaux inférieurs ont filtré les régressions évidentes.
7. **Analyse SonarQube** (`sonar-scanner` avec `sonar.qualitygate.wait=true`) — consomme le rapport
   de couverture des tests unitaires, vérifie bugs/vulnérabilités/code smells **et** le Quality Gate
   TP3.
8. **Publication / déploiement** (push de l'image, déploiement) — seulement si tout est vert.

Justification : on va du **moins cher au plus cher** et du **plus précis au plus global** (principe
de la pyramide), en respectant les dépendances (le build avant les tests E2E, les tests unitaires
avant SonarQube pour la couverture). Un échec précoce évite de payer les étapes suivantes.

**Étapes qui doivent bloquer le merge d'une pull request :** lint/types et **build**, **tests
unitaires + composant**, **tests d'intégration**, **tests E2E** des parcours critiques, et le
**Quality Gate SonarQube** (au minimum ses conditions sur le New Code : 0 nouvelle violation,
couverture du nouveau code suffisante, pas de nouvelle duplication, hotspots revus). Les étapes de
publication/déploiement ne bloquent pas le merge : elles ne s'exécutent qu'après, sur la branche
principale ou sur un tag.

---

## Livrables

- `REPONSES.md` complété (ce fichier) ;
- les **trois commits** demandés :
  `Corrige formatDuration pour les heures pleines`, `Ajoute des tests sur filterCours pour couvrir
  la recherche`, `Corrige les problèmes signalés par SonarQube` ;
- `frontend/sonar-project.properties` complété ;
- le dossier [`captures/`](captures/) : `couverture.png`, `playwright-echec.png`,
  `sonar-rouge.png`, `sonar-vert.png`.
