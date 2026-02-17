# ⧗ TimeTravel Agency — Webapp Interactive

> Webapp pour une agence de voyage temporel fictive de luxe, créée avec IA générative.  
> Projet pédagogique — M1/M2 Digital & IA

---

## 👥 Membres du groupe

| Prénom Nom | Rôle |
|-----------|------|
| [Membre 1] | Chef de projet / Design |
| [Membre 2] | Développement frontend |
| [Membre 3] | Intégration IA / Chatbot |
| [Membre 4] | Contenu & Documentation |

---

## 🎯 Description

TimeTravel Agency est une webapp interactive présentant une agence de voyage temporel fictive proposant 3 destinations :
- **Paris 1889** — La Belle Époque, inauguration de la Tour Eiffel
- **Crétacé −65 000 000 ans** — L'âge des dinosaures
- **Florence 1504** — La Renaissance italienne

---

## 🛠️ Stack Technique

| Composant | Technologie |
|-----------|-------------|
| Structure | HTML5 sémantique (single-file) |
| Style | CSS3 pur — Variables CSS, animations, Grid, Flexbox |
| Interactivité | JavaScript vanilla (ES6+) |
| Fonts | Google Fonts (Playfair Display, Cormorant Garamond, DM Mono) |
| Chatbot | Claude API (claude-sonnet-4-5) via Anthropic |
| Hébergement | Vercel / Netlify (drag & drop) |

---

## ✨ Features implémentées

### Phase 1 — Structure
- [x] Architecture single-page (tout en un seul fichier HTML)
- [x] Navigation fixe avec effet scroll
- [x] Responsive design (mobile / tablet / desktop)

### Phase 2 — Interface
- [x] **Hero section** animée avec particules flottantes et fond ambiant
- [x] **Galerie des 3 destinations** en cards interactives (hover effects)
- [x] **Section À propos** avec statistiques et citation
- [x] **Timeline** chronologique interactive
- [x] **Formulaire de réservation** avec validation et message de confirmation
- [x] Footer complet avec liens

### Phase 3 — Animations (Exercice 2.3 optionnel ✅)
- [x] Curseur personnalisé avec anneau
- [x] Particules flottantes en hero
- [x] Scroll reveal (IntersectionObserver)
- [x] Hover effects sur les cards destinations (reveal de la description)
- [x] Animations CSS sur les titres (fadeUp)
- [x] Bouton submit avec animation de remplissage

### Phase 4 — IA & Agents (Exercice 3.1 ✅)
- [x] **Chatbot "Chronos"** — Widget flottant en bas à droite
- [x] Fenêtre de chat animée (open/close)
- [x] Intégration Claude API (claude-sonnet-4-5-20250929)
- [x] System prompt personnalisé — personnalité de guide temporel
- [x] Historique de conversation multi-tours
- [x] Suggestions de questions rapides (chips)
- [x] Indicateur de frappe animé
- [x] Auto-resize du textarea

### Phase 5 — Automatisation (Exercice 3.2 optionnel ✅)
- [x] **Quiz de recommandation** — "Votre Époque Idéale"
- [x] 4 questions avec algorithme de scoring par destination
- [x] Barre de progression animée
- [x] Résultat personnalisé avec description adaptée
- [x] Redirection vers formulaire de réservation

---

## 🤖 IA utilisées

| Usage | Outil / Modèle |
|-------|----------------|
| Génération de code | Claude 4.5 Sonnet (claude.ai) |
| Chatbot intégré | Claude API — claude-sonnet-4-5-20250929 |
| Visuels destinations | [Midjourney / DALL-E / Stable Diffusion — Projet 1] |
| Maquettage | [v0.dev / Uizard — si utilisé] |

---

## 🎨 Choix de design

- **Palette** : Noir encre (`#0A0906`), or (`#C9A84C`), parchemin (`#F2ECD8`)
- **Typographie** : Playfair Display (titres), Cormorant Garamond (corps), DM Mono (labels)
- **Ambiance** : Luxe temporel — bibliothèque ancienne meets technologie futuriste
- **Curseur** : Personnalisé avec curseur point + anneau doré
- **Bruit** : Overlay SVG noise pour effet texturé subtil

---

## 🚀 Instructions de déploiement

### Option A — Drag & Drop (recommandé)
1. Ouvrir [netlify.com/drop](https://app.netlify.com/drop)
2. Glisser le fichier `timetravel-agency.html`
3. URL publique générée instantanément

### Option B — Vercel
1. Créer un repository GitHub avec le fichier
2. Connecter à [vercel.com](https://vercel.com)
3. Déploiement automatique en 1 clic

### Option C — GitHub Pages
1. Créer un repo GitHub
2. Uploader `timetravel-agency.html` et renommer en `index.html`
3. Activer GitHub Pages dans Settings > Pages

---

## 🔑 Configuration de l'API

Le chatbot utilise l'API Anthropic directement depuis le navigateur.  
Dans un contexte de production, la clé API devrait être gérée côté serveur.

```javascript
// Configuration dans le code (ligne ~430)
model: 'claude-sonnet-4-5-20250929',
max_tokens: 1000,
system: systemPrompt  // Prompt personnalisé "Chronos"
```

---

## 📁 Structure du projet

```
timetravel-agency/
│
├── timetravel-agency.html   # Application complète (single-file)
├── README.md                # Cette documentation
└── assets/                  # (optionnel)
    ├── paris-1889.jpg
    ├── cretace.jpg
    └── florence-1504.jpg
```

---

## 📄 Licence

Projet pédagogique — M1/M2 Digital & IA  
Usage non-commercial uniquement.

---

## 🙏 Crédits

- **Claude API** — Anthropic (chatbot IA)
- **Google Fonts** — Playfair Display, Cormorant Garamond, DM Mono
- **Emojis** — Unicode Standard
- **Design inspiration** — Luxury travel agencies, editorial design
