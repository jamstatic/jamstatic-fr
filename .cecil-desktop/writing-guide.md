# Guide de rédaction

Les règles de ce site pour quiconque y écrit, l'assistant IA compris.

## Public

Toutes celles et tous ceux qui s'intéressent aux générateurs de sites statiques et à leur écosystème : API, CMS headless, services de déploiement, etc. Les lecteurs sont surtout des développeurs et des intégrateurs web. Ils cherchent :

- l'actualité des générateurs (Eleventy, Hugo, Jekyll, Next.js, Gatsby, Cecil…) ;
- des exemples d'utilisation et des retours d'expérience ;
- des traductions d'articles de référence et des entretiens.

On peut supposer qu'ils connaissent les bases du développement web. On explique les notions spécifiques, par exemple : « un index, c'est-à-dire une collection d'enregistrements… ».

## Ton

- Communautaire, direct et accessible, sans perdre la précision technique.
- Les billets sont personnels : l'auteur écrit à la première personne. Il explique ses choix (« Pourquoi changer de solution ? ») avant sa démarche (« Comment ? »).
- Les pages institutionnelles parlent au nom de la communauté avec « nous » (« Nous échangeons également sur notre Slack »).
- Une touche de légèreté est permise : un emoji ponctuel (😊, 🙏), une remarque d'aparté. Restez mesuré.
- À éviter : le ton promotionnel et le jargon marketing non expliqué.

## Tutoiement ou vouvoiement

Le site dit « vous » au lecteur : « C'est la version sur laquelle vous lisez cet article », « n'hésitez pas à nous rejoindre ».

## Vocabulaire

**Termes à employer :**

- *billet* ou *article* pour un contenu publié ;
- *générateur de site statique* ;
- *template*, *build*, *assets*, *déploiement*, *intégration continue*, *CDN*, *API*, *CMS headless* ;
- *mot clef* et *étapes clefs* : le site écrit « clef ».

**Mots à éviter :**

- les anglicismes inutiles quand un terme français courant existe, par exemple « plein texte » plutôt que « full text » (à confirmer) ;
- « marketé », à réserver aux citations ou au registre familier assumé (à confirmer).

**Noms propres et leur graphie :**

- Jamstatic, et Jamstatic.fr pour le site ;
- Jamstack : J majuscule, le reste en minuscules ;
- Cecil (sans accent), Hugo, Eleventy, Jekyll, Next.js, Gatsby ;
- Tailwind CSS, Twig, Algolia, Markdown ;
- GitHub, Slack, Netlify ;
- OpenCollective : graphie utilisée sur le site. La graphie officielle est « Open Collective » (à confirmer) ;
- Creative Commons Attribution Share Alike.

## Typographie

- Espace insécable avant « ; : ! ? » et à l'intérieur des guillemets « ».
- Guillemets français « » plutôt que droits "…" : écrire « pourquoi ? », pas "pourquoi ?".
- Apostrophe typographique ’.
- Points de suspension en un seul caractère « … » plutôt que « ... » (à confirmer).
- Majuscules accentuées (À, É) : « À propos », « Étapes clefs ».
- Écrire « c'est-à-dire » avec traits d'union. Les pages écrivent parfois « c'est à dire » : à corriger.
- **Nombres et dates :**
  - chiffres pour les quantités dans le texte technique (« pour 2 raisons majeures », « moins de 10 pages ») ;
  - dates des fichiers au format `AAAA-MM-JJ`.
- Italique pour les termes étrangers ou mis en relief : *full text*, *Autocomplete*, *assets*.
- Code en ligne entre accents graves : noms de dossiers (`pages/`), commandes, préfixes (`site:`).

## Conventions

**Titres**

- Phrase courte, majuscule au premier mot seulement.
- Les titres en question sont bienvenus : « Quelle solution technique ? ».
- Les intertitres commencent au niveau `##`.

**Liens**

- Le texte dit où mène le lien, jamais « cliquez ici » : [Tailwind CSS](https://tailwindcss.com/), « [sauter le pas](…) » vers la pull request concernée.
- Liens internes au format Cecil : `[Jamstack](page:post/5-raisons-de-tester-la-jamstack)`.
- Un attribut `title` est possible pour préciser la cible : `"Catégorie Hugo"`.

**Billets**

- Fichier `pages/post/AAAA-MM-JJ-slug.md`, avec un tiret après la date.
- Image d'introduction en tête, puis `<!-- break -->` pour délimiter l'extrait.
- `[toc]` pour les billets longs.
- Un billet republié s'ouvre sur un bloc `:::intro` qui cite la source : « Billet initialement publié sur le [blog d'Arnaud Ligny](…) ».

**Images**

- Rangées dans `assets/images/` (sous-dossier au nom du billet), avec un texte alternatif descriptif et un titre : `"Exemple de page de documentation"`.

**Abréviations**

- Définies à leur première occurrence : `*[CSE]: Custom Search Engine`.

**Listes**

- Listes numérotées pour les étapes, à puces pour les énumérations.
- Ponctuation uniforme au sein d'une même liste : « ; » en fin d'élément et point au dernier, ou rien du tout (à confirmer).

**Longueur**

- Paragraphes courts, de 2 à 4 phrases.
- Les pages pratiques tiennent en quelques lignes, comme la page Autocollants. Les billets techniques peuvent être longs s'ils sont structurés par des intertitres.

**Licence**

- Les billets sont publiés sous licence Creative Commons Attribution Share Alike. Ne reprendre de contenu tiers qu'avec l'accord de son auteur et en citant la source.
