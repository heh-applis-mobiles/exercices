## Vue d'ensemble de l'après-midi

**Objectif** : Créer votre propre projet PWA, le personnaliser et comprendre son fonctionnement.

**Organisation** : Travail en binôme, 5 exercices progressifs avec livrables à chaque étape.

**Important** :

- Chaque exercice doit se terminer par un **commit Git** avec un message clair
- Levez la main si vous êtes bloqués plus de 15 minutes
- L'utilisation de l'IA est autorisée, mais documentez-la dans vos commits

---

## Exercice 1 : Création et lancement du projet (30 min)

### Objectif

Créer votre projet PWA Vue.js à partir du générateur officiel et vérifier qu'il fonctionne.

### Actions à réaliser

**Étape 1 : Création du projet (collective, guidée par le formateur)**

```bash
npm create @vite-pwa/pwa nom-de-votre-projet
```

**Choix à faire lors de la création** :

- Framework : **Vue**
- Variant : **TypeScript**
- Options PWA : accepter les valeurs par défaut

**Étape 2 : Installation et lancement (par binôme)**

```bash
cd nom-de-votre-projet
npm install
npm run dev

```

**Étape 3 : Vérification**

- Ouvrez l'URL indiquée dans le terminal (généralement `http://localhost:5173`)
- Vérifiez que l'application s'affiche correctement
- Naviguez sur les différentes pages si disponibles

**Étape 4 : Initialisation Git**

```bash
git init
git add .
git commit -m "Initial commit: création du projet PWA Vue.js"
```

### Livrables attendus

- [ ] Application qui se lance sans erreur
- [ ] Screenshot de l'application dans le navigateur (enregistré dans un dossier `docs/` du projet)
- [ ] Commit initial sur Git
- [ ] URL du repository partagée avec le formateur (GitHub, GitLab, ou autre)

### Critères de réussite

✅ La commande `npm run dev` lance l'application

✅ L'application est accessible dans le navigateur

✅ Le commit initial est effectué avec tous les fichiers du projet

---

## Exercice 2 : Personnalisation du manifest (45 min)

### Objectif

Personnaliser l'identité de votre PWA en modifiant le manifest pour qu'elle reflète votre binôme.

### Rappel théorique

Le **manifest** est un fichier JSON qui définit l'identité de votre PWA : nom, icônes, couleurs, mode d'affichage. Il permet au navigateur de savoir comment installer et afficher votre application.

### Actions à réaliser

**Étape 1 : Localiser la configuration du manifest**

- Ouvrez le fichier `vite.config.ts`
- Trouvez la section `VitePWA({ ... })` ou la configuration du manifest
- Identifiez les champs : `name`, `short_name`, `description`, `theme_color`, `background_color`

**Étape 2 : Modifier le manifest**
Personnalisez les informations suivantes :

```json
manifest: {
  name: "Votre Nom d'Application Complet",
  short_name: "NomCourt",
  description: "Une description pertinente de votre future app",
  theme_color: "#votre-couleur-principale",  // Ex: #3B82F6
  background_color: "#votre-couleur-fond",   // Ex: #FFFFFF
}
```

**Étape 3 : Générer et remplacer les icônes**

- Utilisez un générateur d'icônes PWA en ligne (ex: https://www.pwabuilder.com/imageGenerator)
- Créez une icône simple avec vos initiales ou un logo basique
- Téléchargez le pack d'icônes (plusieurs tailles : 192x192, 512x512, etc.)
- Remplacez les icônes dans le dossier `public/` ou selon la structure du projet
- Mettez à jour les chemins dans la config du manifest

**Étape 4 : Tester l'installation**

- Relancez `npm run dev` si nécessaire
- Ouvrez DevTools > Application > Manifest
- Vérifiez que vos modifications apparaissent
- Testez l'installation :
  - Sur ordinateur : cliquez sur l'icône d'installation dans la barre d'adresse
  - Ou via DevTools > Application > Manifest > "Install"

**Étape 5 : Commit**

```bash
git add .
git commit -m "feat: personnalisation du manifest (nom, couleurs, icônes)"
```

### Livrables attendus

- [ ] Manifest personnalisé avec votre identité
- [ ] Icônes personnalisées (au moins 192x192 et 512x512)
- [ ] Screenshot du manifest dans DevTools montrant vos modifications
- [ ] Screenshot de l'app installée sur l'écran d'accueil
- [ ] Commit avec message clair

### Critères de réussite

✅ Le nom personnalisé apparaît dans DevTools > Manifest

✅ Les couleurs sont appliquées (visibles lors de l'installation)

✅ Les icônes personnalisées s'affichent

✅ L'application est installable

---

## Exercice 3 : Exploration et modification du service worker (45 min)

### Objectif

Comprendre le rôle du service worker et modifier la stratégie de cache pour voir l'impact sur le comportement offline.

### Rappel théorique

Le **service worker** est un script qui intercepte les requêtes réseau. Il permet de mettre en cache des ressources pour que l'application fonctionne offline. Plusieurs **stratégies de cache** existent :

- `NetworkFirst` : essaie le réseau d'abord, puis le cache
- `CacheFirst` : vérifie le cache d'abord, puis le réseau
- `StaleWhileRevalidate` : sert le cache immédiatement et met à jour en arrière-plan

### Actions à réaliser

**Étape 1 : Localiser la configuration du service worker**

- Ouvrez `vite.config.ts`
- Trouvez la section de configuration Workbox (dans `VitePWA`)
- Identifiez la stratégie de cache actuelle (cherchez `strategies`, `runtimeCaching`, ou `workbox`)

**Étape 2 : Comprendre le comportement actuel**

- Lancez l'application (`npm run dev`)
- Ouvrez DevTools > Application > Service Workers
- Vérifiez qu'un service worker est actif
- Allez dans DevTools > Network
- Cochez "Offline" pour simuler une perte de connexion
- Rechargez la page (F5)
- **Notez** : Quelles pages/ressources fonctionnent offline ?

**Étape 3 : Modifier la stratégie de cache**
Dans `vite.config.ts`, ajoutez ou modifiez la configuration du cache :

```ts
VitePWA({
  workbox: {
    runtimeCaching: [
      {
        urlPattern: /^https:\/\/fonts\.googleapis\.com\/.*/i,
        handler: "CacheFirst", // Changer ici pour expérimenter
        options: {
          cacheName: "google-fonts-cache",
          expiration: {
            maxEntries: 10,
            maxAgeSeconds: 60 * 60 * 24 * 365, // 1 an
          },
        },
      },
    ],
  },
});
```

**Testez différentes stratégies** :

- Changez `CacheFirst` en `NetworkFirst` puis `StaleWhileRevalidate`
- Observez le comportement à chaque fois en mode offline

**Étape 4 : Ajouter des ressources au pre-cache**
Toujours dans la config Workbox, ajoutez des patterns de fichiers à pré-cacher :

```tsx
workbox: {
  globPatterns: ["**/*.{js,css,html,ico,png,svg}"];
}
```

**Étape 5 : Tester le comportement offline**

- Rebuild l'application : `npm run build` puis `npm run preview`
- Naviguez sur plusieurs pages
- Activez le mode offline
- Rechargez et naviguez : tout fonctionne-t-il ?
- Allez dans DevTools > Application > Cache Storage : observez ce qui est caché

**Étape 6 : Commit**

```bash
git add .
git commit -m "feat: modification stratégie cache et exploration service worker"

```

### Livrables attendus

- [ ] Screenshot de DevTools > Service Workers montrant le SW actif
- [ ] Screenshot de l'application fonctionnant en mode offline
- [ ] Screenshot de Cache Storage montrant les ressources cachées
- [ ] Documentation dans un fichier `NOTES.md` : quelle stratégie avez-vous choisie et pourquoi ?
- [ ] Commit avec modifications

### Critères de réussite

✅ Le service worker est actif et visible dans DevTools

✅ Au moins une page fonctionne offline

✅ Vous comprenez la différence entre les stratégies testées

✅ Les modifications sont committées

---

## Exercice 4 : Ajouter une nouvelle page/route (1h)

### Objectif

Créer une nouvelle page dans votre application et la rendre accessible via le système de routing de Vue.

### Rappel théorique

**Vue Router** permet de gérer la navigation entre différentes "vues" (pages) dans une application Vue.js. Chaque route associe un chemin URL à un composant Vue.

### Actions à réaliser

**Étape 1 : Créer un nouveau composant Vue**

- Créez un fichier `About.vue` dans le dossier `src/views/` (ou `src/pages/`)
- Structure de base du composant :

```vue
<template>
  <div class="about">
    <h1>À propos de [Votre App]</h1>
    <p>Cette application a été créée par [Vos noms] dans le cadre du cours PWA.</p>

    <!-- Ajoutez du contenu pertinent -->
    <section>
      <h2>Technologies utilisées</h2>
      <ul>
        <li>Vue.js 3</li>
        <li>TypeScript</li>
        <li>Vite</li>
        <li>PWA (Service Workers + Manifest)</li>
      </ul>
    </section>
  </div>
</template>

<script setup lang="ts">
// Logique du composant si nécessaire
</script>

<style scoped>
/* Styles spécifiques à cette page */
.about {
  padding: 2rem;
}
</style>
```

**Étape 2 : Ajouter la route**

- Ouvrez le fichier de configuration du router (généralement `src/router/index.ts`)
- Importez votre nouveau composant
- Ajoutez une nouvelle route :

```ts
import About from "../views/About.vue";

const routes = [
  // ... routes existantes
  {
    path: "/about",
    name: "About",
    component: About,
  },
];
```

**Étape 3 : Créer un lien de navigation**
Dans un composant de navigation (header, menu, ou page d'accueil), ajoutez un lien :

```vue
<router-link to="/about">À propos</router-link>
```

Ou avec un bouton :

```vue
<button @click="$router.push('/about')">À propos</button>
```

**Étape 4 : Tester la navigation**

- Lancez l'application
- Cliquez sur votre nouveau lien
- Vérifiez que la page s'affiche
- Testez la navigation retour

**Étape 5 : Améliorer la page (optionnel)**

- Ajoutez du style personnalisé
- Utilisez des données dynamiques (props, computed)
- Ajoutez une image ou une illustration

**Étape 6 : Commit**

```bash
git add .
git commit -m "feat: ajout page About avec routing"
```

### Livrables attendus

- [ ] Nouveau composant `About.vue` créé
- [ ] Route configurée dans le router
- [ ] Lien de navigation fonctionnel
- [ ] Screenshot de la nouvelle page accessible
- [ ] Commit avec les modifications

### Critères de réussite

✅ La page est accessible via l'URL `/about`

✅ Le lien de navigation fonctionne

✅ La page est stylée et contient du contenu pertinent

✅ Le routing fonctionne sans rechargement de page

---

## Exercice 5 : Modifier un composant existant (1h)

### Objectif

Personnaliser un composant Vue existant en modifiant son apparence, son contenu et en utilisant les fonctionnalités réactives de Vue.

### Actions à réaliser

**Étape 1 : Choisir un composant à modifier**
Sélectionnez un composant existant dans votre projet (par exemple, la page d'accueil `Home.vue` ou un composant dans `src/components/`)

**Étape 2 : Modifier le template (HTML)**

- Changez les textes pour qu'ils correspondent à votre thématique
- Modifiez la structure HTML si nécessaire
- Ajoutez de nouveaux éléments (sections, listes, cartes, etc.)

**Étape 3 : Ajouter des données réactives**
Dans la section `<script setup>`, ajoutez des données dynamiques :

```ts
import { ref, computed } from "vue";

// Données réactives
const title = ref("Mon titre dynamique");
const items = ref([
  { id: 1, name: "Item 1" },
  { id: 2, name: "Item 2" },
  { id: 3, name: "Item 3" },
]);

// Propriété calculée
const itemCount = computed(() => items.value.length);
```

Utilisez ces données dans votre template :

```vue
<template>
  <h1>{{ title }}</h1>
  <p>Nombre d'items : {{ itemCount }}</p>

  <ul>
    <li v-for="item in items" :key="item.id">
      {{ item.name }}
    </li>
  </ul>
</template>
```

**Étape 4 : Modifier les styles**
Dans la section `<style scoped>`, personnalisez l'apparence :

```vue
<style scoped>
h1 {
  color: #3b82f6; /* Utilisez votre couleur de thème */
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  padding: 0.5rem;
  margin: 0.5rem 0;
  background: #f3f4f6;
  border-radius: 0.5rem;
}
</style>
```

**Étape 5 : Ajouter de l'interactivité (optionnel)**
Ajoutez une fonction réactive :

```ts
const addItem = () => {
  const newId = items.value.length + 1;
  items.value.push({ id: newId, name: `Item ${newId}` });
};
```

Et un bouton dans le template :

```
<button @click="addItem">Ajouter un item</button>
```

**Étape 6 : Utiliser des props (si applicable)**
Si vous modifiez un composant réutilisable, ajoutez des props :

```ts
interface Props {
  title?: string;
  color?: string;
}

const props = withDefaults(defineProps<Props>(), {
  title: "Titre par défaut",
  color: "#000000",
});
```

**Étape 7 : Tester vos modifications**

- Vérifiez que tout fonctionne correctement
- Testez l'interactivité si vous en avez ajouté
- Assurez-vous que le style s'applique bien

**Étape 8 : Commit**

```bash
git add .
git commit -m "feat: personnalisation composant [NomComposant] avec réactivité Vue"
```

### Livrables attendus

- [ ] Composant modifié avec nouveau contenu et style
- [ ] Utilisation de `ref` ou `reactive` pour des données dynamiques
- [ ] Au moins une `computed` property
- [ ] Screenshot du composant modifié
- [ ] Commit avec les modifications

### Critères de réussite

✅ Le composant affiche du contenu personnalisé

✅ Les données réactives fonctionnent (changent dynamiquement)

✅ Le style est cohérent avec votre thème

✅ Vous comprenez la différence entre `ref`, `reactive` et `computed`
