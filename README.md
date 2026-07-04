# Site David Photiade — Automatisation pour cabinets comptables

Site statique en HTML/CSS pur, prêt à déployer sur GitHub Pages.

## Structure des fichiers

```
site internet enf/
├── index.html                       Page d'accueil = page de capture
├── mentions-legales.html            Mentions légales (à faire valider)
├── politique-confidentialite.html   Politique RGPD (à faire valider)
├── style.css                        Feuille de style commune
└── README.md                        Ce fichier
```

## À configurer avant publication

### 1. Formulaire Brevo

Ouvrir `index.html`, chercher la ligne :

```html
<form class="signup-form" action="https://[A-REMPLACER-PAR-URL-FORMULAIRE-BREVO]" method="POST">
```

Remplacer l'URL par celle de ton formulaire Brevo :
- Connexion à Brevo → Contacts → Formulaires
- Créer un formulaire « Guide Cabinets Comptables » avec 2 champs : `PRENOM` + `EMAIL`
- Activer la case d'opt-in obligatoire
- Copier l'URL de soumission depuis l'onglet « Intégrer »

### 2. Bandeau cookies Axeptio

Créer un compte gratuit sur [axeptio.eu](https://www.axeptio.eu), puis ajouter dans le `<head>` de chaque page HTML (juste avant `</head>`) :

```html
<script type="text/javascript">
  window.axeptioSettings = {
    clientId: "[TON-CLIENT-ID-AXEPTIO]",
    cookiesVersion: "david-photiade-fr"
  };
  (function(d, s) {
    var t = d.getElementsByTagName(s)[0], e = d.createElement(s);
    e.async = true; e.src = "//static.axept.io/sdk.js";
    t.parentNode.insertBefore(e, t);
  })(document, "script");
</script>
```

Brancher Google Analytics **via** l'interface Axeptio (jamais en direct dans le `<head>`).

### 3. Dates de mise à jour

Dans `mentions-legales.html` et `politique-confidentialite.html`, remplacer `[JJ/MM/AAAA]` par la date du jour de mise en ligne.

### 4. Faire valider les 2 pages légales par un juriste

Captain Contrat, Legalstart, ou un avocat de ton réseau. Compter 150 à 300 €.

## Déploiement sur GitHub Pages

1. Créer un compte GitHub si pas déjà fait : [github.com](https://github.com)
2. Créer un nouveau repo public, par exemple `davidphotiade-site`
3. Glisser-déposer les 4 fichiers (index.html, mentions-legales.html, politique-confidentialite.html, style.css) directement dans le repo via l'interface web
4. Aller dans **Settings → Pages**
5. Source : `Deploy from a branch` → `main` → `/ (root)` → Save
6. Sous 2 minutes, le site est en ligne à l'adresse `https://[ton-pseudo].github.io/davidphotiade-site/`

### Brancher ton propre domaine

1. Acheter le domaine `davidphotiade.fr` (OVH, Gandi, Namecheap…)
2. Settings → Pages → Custom domain : entrer `davidphotiade.fr`
3. Chez ton registrar, créer un enregistrement DNS de type :
   - `A` vers `185.199.108.153`
   - `A` vers `185.199.109.153`
   - `A` vers `185.199.110.153`
   - `A` vers `185.199.111.153`
   - `CNAME www` vers `[ton-pseudo].github.io`
4. Cocher « Enforce HTTPS » dans Settings → Pages (peut prendre 24h)

## Checklist de mise en ligne

- [ ] Formulaire Brevo branché et testé
- [ ] Bandeau Axeptio installé sur les 3 pages
- [ ] Google Analytics branché via Axeptio (pas en direct)
- [ ] Dates remplies dans les 2 pages légales
- [ ] Pages légales relues par un juriste
- [ ] Test bout en bout : inscription → réception du PDF → 3 emails dans le bon ordre
- [ ] Désinscription testée
- [ ] HTTPS actif (cadenas dans la barre d'adresse)
- [ ] 2FA activée sur GitHub, Brevo, Outlook, Google
- [ ] Aperçu mobile vérifié sur smartphone réel

## Modifier le site plus tard

Tous les textes sont dans les fichiers HTML. Pour modifier :
- **Titre, sous-titre, prix** : `index.html`, section `<section class="hero">`
- **Bénéfices** : `index.html`, section `<div class="benefits-grid">`
- **FAQ** : `index.html`, section `<div class="faq-list">`
- **Style global** : `style.css`

Pour changer la couleur d'accent (boutons), éditer en haut de `style.css` :
```css
--accent: #1a1a1a;
--accent-hover: #333;
```

## Contact

David Photiade — dphotiade@outlook.fr
