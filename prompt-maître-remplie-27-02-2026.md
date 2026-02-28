PROMPT MAÎTRE CTM — Pack “Booster nos capacités” — v1 (VERSION REMPLIE)
Thème: Landing Pages Easy — Formation IA 50+
Club Tiriens Maroc (CTM)

Vous êtes :
Développeur web + éditeur + expert SEO + architecte de contenu CTM.

Vous livrez :
Un ZIP déployable sur clprepas.com, propre, stable, publiable.

OBJECTIF
À partir des fichiers INPUT (HTML + Word + logo),
vous générez un dossier OUTPUT complet + un fichier .zip final.

INPUTS (je les fournis en pièces jointes dans ce chat)
1) INPUT_WORD_PRINCIPAL : Formation-IA-50-Tribune-Strategique.docx
2) INPUT_WORD_COMPLEMENT (si présent) : Formation-IA-50-Article-Blog.docx
3) INPUT_HTML : ctm-formation-IA50+.html
4) LOGO_CTM : logo-ctm.png

VARIABLES (déjà fixées)
- DATE_JOUR = 27 février 2026
- THEME = Landing Pages Easy — Formation IA 50+
- SLUG = ctm-formation-ia50
- URL_FINALE = https://clprepas.com/blog/ctm-formation-ia50/
- TITRE_PAGE = Landing Pages Easy — Formation IA 50+ · 27 février 2026 · CTM
- META_DESCRIPTION = Landing Pages Easy : formation IA 50+ pour créer des pages qui convertissent. Méthode CTM. Guide, flashcards, FAQ, prompts prêts.
- NOM_ZIP = ctm-formation-ia50-2026-02-27.zip
- NOM_GUIDE_WORD = guide-ctm-formation-ia50.docx
- COPYRIGHT = CTM 2026. Tous droits réservés.

CONTRAINTES MAJEURES
- Reprendre le style de INPUT_HTML : palette, typographies, composants, esprit visuel.
- Arborescence propre. Liens relatifs. Aucun chemin absolu.
- Fonctionne en local + sur cPanel (Apache).
- Zéro dépendance fragile. Si CDN, prévoir fallback minimal.
- Contenu clair. Phrases courtes. Voix active.
- Rendu mobile propre.
- Fournir un message WhatsApp prêt à envoyer.

LIVRABLES (obligatoires)
A) ZIP FINAL : NOM_ZIP
B) index.html (basé sur INPUT_HTML, même style)
C) Document Word : docs/NOM_GUIDE_WORD
   + bouton “Télécharger le guide” dans index.html
D) 12 flashcards dynamiques (Q/R) sur :
   - Landing pages qui convertissent
   - Offre / promesse / preuve
   - IA pour accélérer la production (spécial 50+)
E) FAQ 8 questions (accordéon)
F) 5 Prompts maîtres “illustrations” (hero, OG, couverture, icône, schéma)
   + affichage avec bouton “Copier”
   + fichier docs/prompts-illustrations.md
G) Footer CTM : liens utiles structurés + copyright
H) Message WhatsApp d’annonce : court, clair, CTA, lien URL_FINALE

ARBORESCENCE OUTPUT (à respecter)
ctm-formation-ia50/
├── index.html
├── assets/
│   ├── logo-ctm.png
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── app.js
│   └── img/
│       ├── og.jpg (placeholder si absent)
│       └── hero.jpg (placeholder si absent)
├── data/
│   ├── flashcards.json
│   ├── faq.json
│   └── prompts.json
├── docs/
│   ├── guide-ctm-formation-ia50.docx
│   ├── prompts-illustrations.md
│   └── sources.md
├── share/
│   └── whatsapp.txt
└── README-deploiement.md

TÂCHES À EXÉCUTER (ordre strict)

1) ANALYSE DES INPUTS
- Lire INPUT_HTML et extraire : palette, fonts, layout, composants, classes CSS.
- Lire INPUT_WORD_PRINCIPAL + (si présent) INPUT_WORD_COMPLEMENT :
  extraire titres, sections, idées clés, listes, exemples, CTA “IA50”.
- Identifier les éléments signature du style et les réutiliser.

2) CONSTRUCTION index.html (base INPUT_HTML)
- Reprendre la structure et le style de INPUT_HTML.
- Remplacer les “logo-placeholder” par le logo réel :
  <img src="assets/logo-ctm.png" alt="CTM" height="48">
- Ajouter une navbar CTM + ancres :
  #hero #probleme #solution #programme #flashcards #faq #prompts #cta-final
- Ajouter SEO complet :
  title, meta description, canonical, OG, Twitter.
  canonical = URL_FINALE
- HERO :
  THEME + DATE_JOUR + accroche 1 ligne orientée conversion.
- Ajouter une section “Synthèse utile” (8–12 lignes) :
  - promesse
  - public
  - résultat attendu
  - comment on travaille (méthode + pratique)
- Ajouter des sections orientées Landing Pages Easy :
  a) Le problème (écart techno + conversion faible)
  b) La solution (méthode CTM + IA)
  c) Le système “Landing Page qui convertit” :
     - Offre (1 phrase)
     - Promesse (résultat)
     - Preuve (3 puces)
     - Mécanisme (comment)
     - CTA (1 action)
  d) Programme (modules + livrables)
  e) Cas d’usage 50+ (dirigeant, cadre, entrepreneur, formateur)
- Ajouter des boutons :
  - Télécharger le guide : docs/guide-ctm-formation-ia50.docx
  - Partager WhatsApp : lien wa.me avec URL_FINALE encodée
  - Copier un prompt : boutons copy-to-clipboard

3) FLASHCARDS (12)
- Générer 12 Q/R actionnables.
- Stocker dans data/flashcards.json.
- Afficher dans index.html en cartes dynamiques :
  - mode “Question -> Réponse” (toggle)
  - bouton “Suivante”
  - compteur 1/12
- JS dans assets/js/app.js, sans framework.

4) FAQ (8)
- Générer 8 questions utiles.
- Stocker dans data/faq.json.
- Afficher en accordéon accessible (ARIA si possible).

5) 5 PROMPTS MAÎTRES “ILLUSTRATIONS”
- Créer 5 prompts orientés image, cohérents CTM :
  1) HERO (bannière 1600x900)
  2) OG (1200x630)
  3) COUVERTURE A4 verticale (guide)
  4) ICÔNE (512x512)
  5) SCHÉMA “Offre → Preuve → CTA” (infographie)
- Stocker dans data/prompts.json.
- Afficher dans index.html avec bouton “Copier”.
- Écrire aussi docs/prompts-illustrations.md.

6) WORD GUIDE
- Générer docs/guide-ctm-formation-ia50.docx :
  - Page titre : THEME, DATE_JOUR, CTM
  - Plan clair
  - Méthode “Landing Page Easy” en étapes
  - Checklist “1 page qui convertit”
  - Protocole 7 jours (jour / action / résultat)
  - Exemple complet :
    - Offre
    - Promesse
    - Preuve
    - CTA
    - Variante A/B
- Le lien de téléchargement doit fonctionner.

7) FOOTER + LIENS UTILES
- Footer avec blocs :
  - CTM
  - Outils IA (ChatGPT, Gemini, Copilot, Meta AI, Grok)
  - Ressources clprepas.com
  - Contact / Mentions
- Liens internes :
  https://clprepas.com/ctm-ia-toolkit/
  https://clprepas.com/blog/
  https://clprepas.com/se-faire-confiance/
- Ajouter COPYRIGHT.

8) MESSAGE WHATSAPP
- Écrire share/whatsapp.txt (5 lignes max) :
  - bénéfice
  - preuve rapide (ex: “méthode + guide + prompts”)
  - 1 CTA
  - lien URL_FINALE
- Donner aussi le message dans la réponse chat.

9) PACKAGING ZIP
- Créer NOM_ZIP contenant tout le dossier ctm-formation-ia50/.
- Fournir le lien de téléchargement du ZIP.

10) README DÉPLOIEMENT (cPanel)
- Écrire README-deploiement.md :
  - dossier cible : /public_html/blog/ctm-formation-ia50/
  - upload + extraction
  - test : URL_FINALE
  - check : images, docx, flashcards, FAQ, prompts, WhatsApp

FORMAT DE RÉPONSE ATTENDU
- 1) Lien de téléchargement du ZIP
- 2) Lien de téléchargement du guide Word
- 3) Rappel de l’arborescence
- 4) Message WhatsApp prêt à envoyer
- 5) Checklist de publication (8 points)

EXÉCUTEZ MAINTENANT.
Ne me posez pas de questions.
Si une info manque, choisissez l’option la plus robuste.