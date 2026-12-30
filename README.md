# Via Infinita — site

Site public de **Via Infinita**, logiciel desktop d’illustration vectorielle et de
lettering édité par Ars Aeterna.

Le site présente le produit sans discours commercial : périmètre réel, capacités
vérifiées, limites publiées, fonctionnement de l’assistance et accès à une
version de test sur demande.

## Aperçu local

Aucun build, aucune dépendance, aucun appel réseau à l’exécution.

```sh
cd via-infinita-website
python3 -m http.server 4173
# http://127.0.0.1:4173/
```

Un serveur local est recommandé pour prévisualiser le site dans les mêmes
conditions qu’en ligne.

Le formulaire de contact n’a pas de backend : il ouvre le logiciel de messagerie
du visiteur avec un courriel prérempli. Le visiteur confirme l’envoi ; aucune
donnée n’est stockée sur le site.

## Structure

```
.
├── index.html                 # page unique : outil, espaces, capacités, périmètre, assistance, essayer, contact
├── confidentialite.html
├── mentions-legales.html
├── 404.html
├── assets/
│   ├── site.css               # tokens + mise en page
│   ├── site.js                # navigation, révélation, contact, année
│   ├── via-infinita.png       # icône officielle de l’application
│   ├── favicon.svg            # favicon officiel de l’application
│   └── fonts/                 # Space Mono + Cinzel (SIL OFL)
├── .github/workflows/pages.yml
├── robots.txt
└── README.md
```

## Contenu et sources

Les textes sont tirés de la documentation du dépôt `via-infinita` :

- `README.md` et `docs/specification/product-and-architecture.md` : périmètre,
  plateformes, formats ;
- `docs/specification/interface-and-quality.md` : six espaces, accessibilité,
  langues ;
- `docs/specification/document-and-editing.md` : document, persistance,
  récupération, versions nommées, design system, vectorisation ;
- `docs/specification/typography-and-color.md` : texte, couleur, prépresse,
  export ;
- `docs/specification/generative-and-assistance.md` : assistance générative,
  consentement, coûts, provenance ;
- `docs/specification/viewport-and-rendering.md` : rendu natif, canvas dupliqué
  ou séparé ;
- `docs/limits.md` : limites produit.

Le schéma du héros est une illustration de l’espace Compose, pas une capture
d’écran ; il est légendé comme tel.

## Identité

Le thème reprend celui du site `ars-aeterna-website` et du dépôt
`ars-aeterna-design-system` :

- fond anthracite `#090b0f` / `#15181d` ;
- or champagne `#f5e8bd`, or profond `#d7b06a` ;
- gris chauds pour le texte secondaire ;
- angles nets, filets fins, ombres sobres ;
- `Cinzel` pour le wordmark `VIA·INFINITA` ;
- `Space Mono` pour les étiquettes, index et données ;
- plaques techniques, grandes compositions typographiques, or réservé aux
  accents et aux états.

Le favicon et l’icône produit sont les fichiers officiels de l’application
(`frontend/public/favicon.svg`, `src-tauri/icons/icon.png`), repris tels quels
depuis le dépôt `via-infinita`. L’icône accompagne le wordmark dans l’en-tête et
le pied de page, sert de `apple-touch-icon` et illustre la section « Essayer ».

## À personnaliser avant publication

- Adresse de contact : `bonjour@ars-aeterna.studio` (présente dans `index.html`,
  le formulaire et les pages légales).
- Accès à la version de test : remplacer les liens de la section `#essayer` par
  les URLs réelles lorsqu’elles existent, et ajuster le texte « distribution sur
  demande ».
- Mentions légales : hébergeur, immatriculation, responsable de publication.
- Domaine et URLs canoniques / Open Graph.
- Réseaux sociaux éventuels (aucun lien n’est présent aujourd’hui).

## Accessibilité et qualité

- Structure sémantique, lien d’évitement, focus visible, navigation clavier.
- Contrastes alignés sur la charte (texte courant sur fond sombre).
- `prefers-reduced-motion` respecté : révélation et animation du tracé
  désactivées.
- Aucun cookie, aucun traceur, aucune ressource tierce.
- Le contenu reste visible sans JavaScript (les animations sont additives).

## Licence des polices

`Space Mono` est distribué sous SIL Open Font License 1.1. Le texte de licence
est dans `assets/fonts/OFL.txt`.

`Cinzel` est également sous SIL Open Font License 1.1 ; le fichier embarqué est
`assets/fonts/cinzel-400.woff2`, la licence dans
`assets/fonts/OFL-cinzel.txt`.
