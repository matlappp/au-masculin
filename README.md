# Au masculin — site web

Site vitrine de la clinique **Au masculin** (clinique de bien-être pour hommes, Montréal).
HTML / CSS / JS purs, aucune dépendance, aucun build. On dépose les fichiers sur
l'hébergeur et c'est en ligne.

Palette claire : marbre, blanc et or, écriture noire. Le fond marbre est une texture
SVG générée (`assets/marbre.svg`), pas une photo.

---

## Structure

```
.
├── index.html                 Accueil (héros à affiches en fondu, 3 services)
├── index2.html                Accueil, variante à carrousel (comparaison, hors sitemap)
├── hormonotherapie.html       Service 01 — TRT (parcours à distance)
├── prf-capillaire.html        Service 02 — PRF
├── greffe-de-cheveux.html     Service 03 — Greffe de cheveux FUE + NeoGraft
├── equipe.html                Les 3 professionnels
├── contact.html               Formulaire + coordonnées + FAQ
├── 404.html
├── robots.txt · sitemap.xml · site.webmanifest
├── assets/                    Photos du client, logo et texture marbre
├── styles/
│   ├── styles.css             Tout le design
│   └── mediaqueries.css       Points de rupture uniquement
└── scripts/
    └── script.js              Menu, accordéons, révélation, carrousel, formulaire
```

---

## À remplir avant la mise en ligne

### 1. Coordonnées — cherchez `À CONFIRMER` dans les fichiers

Le téléphone (514 887-8877), les adresses (415, rue Sainte-Hélène, Montréal ; 34, chemin de la Grande-Côte, Boisbriand) et les heures
(lundi au vendredi, 9 h à 17 h) sont ceux fournis par le client. Restent à confirmer :

| Élément | Valeur actuelle | Où |
|---|---|---|
| Courriel | `info@cliniqueaumasculin.ca` | toutes les pages |
| Code postal | absent du JSON-LD | `index.html`, `contact.html` |
| Domaine | `https://www.cliniqueaumasculin.ca` | balises `canonical`, `og:url`, `sitemap.xml` |
| Réseaux sociaux | `href="#"` | pied de page, `contact.html` |

### 2. Images

`assets/` contient les photos fournies par le client. Les visuels de services, extraits de
`modifs.pdf`, sont **basse résolution** : demandez les originaux avant toute refonte.

Le cadrage des portraits détourés est **entièrement en CSS**, jamais dans le fichier : la variable
`--portrait-debord` donne à l'image une hauteur supérieure à celle du cadre, le surplus sort par le
bas et y est rogné par `overflow: hidden`, et `object-position: center bottom` colle le sujet au bas
du cadre. 106 % par défaut, 150 % pour le Dr Kannab dont la photo cadre beaucoup plus large.

Un cadre qui contient un portrait — détouré (`.split-media--portrait`), d'origine
(`.split-media--tall`) ou une photo de visage (`.split-media--visage`) — garde son format vertical
même en une colonne. Les autres cadres passent en 3/2 sous 860 px ; un portrait aplati de la sorte
sort la tête du sujet hors du cadre.

Les photos de visage sont cadrées **par le haut** (`object-position: center top`) : la tête y est
haut dans l'image, donc le surplus doit toujours se prendre en bas, jamais dans la chevelure.

| Fichier | Usage | Format |
|---|---|---|
| `hero-1/2/3.jpg` | Visuels déroulants du héros | 3:4 |
| `equipe-kannab/gomez/fortier.png` | Portraits détourés — accueil et pages de service | PNG à canal alpha |
| `equipe-…-original.jpg` | Photos d'origine, avec leur décor — page `equipe.html` | variable |
| `hormonotherapie-photo.jpg` | Page TRT — photo horizontale, rognée en 3:4 par le CSS (`object-position: 68% top`) ; aussi `og:image` | 1369 × 913 |
| `prf-promo.jpg` · `prf-conditions.jpg` | Page PRF | 3:4 |
| `greffe-avant-apres.webp` | Avant / après NeoGraft | 1556 × 814 |
| `greffe-avant-apres.jpg` | Même visuel en JPEG, pour l'`og:image` seulement | 1200 × 627 |
| `neograft.png` | Appareil détouré | PNG à canal alpha |
| `greffe-complement.webp` | Section « en complément » de la page Greffe, cadre 3:4 rogné par le bas | 1170 × 1950 |
| `og-cover.jpg` | Aperçu réseaux sociaux | 1200 × 630 |
| `logo-monogramme.svg` · `logo-mot-signe.svg` | Logo du client (monogramme AM, mot-signe « AU MASCULIN »), en-tête et pied de page | vectoriels, noir `#1A1A1A` |
| `logo-au-masculin.png` | Logo empilé sans slogan — `logo` du JSON-LD | 800 × 291 |
| `favicon.ico` · `favicon.svg` · `apple-touch-icon.png` · `icon-192/512.png` · `icon-maskable-512.png` | Icônes du navigateur, de l'écran d'accueil et du manifeste | 32 · vectoriel · 180 · 192 · 512 |
| `marbre.svg` | Texture de fond | vectoriel |

### 3. Formulaire de rendez-vous

`contact.html` → le `<form id="rdv-form">` n'a **pas** d'attribut `action`. Tant qu'il
n'en a pas, le JS affiche une confirmation visuelle sans rien envoyer.

Ajoutez l'`action` du service choisi (Formspree, Netlify Forms, Web3Forms, script PHP)
et l'envoi se fera normalement — la validation côté client reste active dans les deux cas.

### 4. Tarifs

Les tarifs des services sont ceux fournis par le client :
TRT 325 $ / 175 $ · PRF 549,99 $ / 549,99 $ / 449,99 $ (100 $ de rabais à la 3ᵉ séance).
**La greffe de cheveux est affichée à partir de 7 999 $, PRF capillaire inclus** : le montant final se détermine en consultation,
selon le nombre de greffons, et des méthodes de financement sont offertes.

---

## Notes techniques

- **Polices** : Archivo, Inter et Instrument Serif via Google Fonts. Pour héberger
  les fichiers localement, téléchargez les `.woff2` et remplacez le `<link>` par des
  règles `@font-face`.
- **Accessibilité** : lien d'évitement, `aria-expanded` sur le menu et les accordéons,
  `aria-current` sur l'onglet actif, focus visible, `prefers-reduced-motion` respecté.
- **SEO** : `<title>`/`description` uniques par page, Open Graph, canoniques,
  JSON-LD (`MedicalClinic`, `MedicalTherapy`, `MedicalProcedure`, `FAQPage`, `Physician`),
  `sitemap.xml` et `robots.txt`.
- **Séparateurs de grille** : réalisés en bordures, pas en `gap` + fond opaque, pour
  que les mêmes composants fonctionnent sur marbre comme sur blanc.
- **Carrousel du héros** : `[data-slider]` dans `index.html`, piloté par `scripts/script.js`.
  Sans JS, la première image reste affichée ; l'animation se coupe si `prefers-reduced-motion`.
- **Portraits de l'équipe** : détourés puis recomposés en 3:4 sur un fond uniforme, avec
  un fondu du bas — les cadrages d'origine n'ont pas la même coupe.
- **Mentions médicales** : chaque page de service porte un encadré `.notice` précisant
  que le contenu est informatif, que les résultats varient et qu'aucun traitement n'est
  amorcé sans évaluation et consentement éclairé. À faire relire par la clinique.

---

## Développement local

Aucun outil requis. Les liens internes n'ont **pas d'extension** (`./equipe`, pas
`./equipe.html`) : GitHub Pages sert `equipe.html` à l'adresse `/equipe`.
`python3 -m http.server` ne le fait pas — pour un aperçu local où les liens fonctionnent :

```bash
python3 -c "
import http.server as h, os
class H(h.SimpleHTTPRequestHandler):
    def send_head(self):
        p = self.translate_path(self.path.split('?')[0])
        if not os.path.exists(p) and os.path.exists(p + '.html'):
            self.path = self.path.split('?')[0] + '.html'
        return super().send_head()
h.test(H, port=8000)"
```

Puis <http://localhost:8000>.

---

Site conçu par [Matlap Design](https://matlap.ca).
