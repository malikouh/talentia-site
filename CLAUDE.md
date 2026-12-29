# Consignes pour Claude — site TALENTIA

Ce dépôt est le site de TALENTIA, organisme de formation certifié Qualiopi (AFNOR Certification) du secteur social et médico-social. Il a été conçu par MantiQ (Mehdi Kejiou). Lis le README.md avant toute modification.

## Règles à respecter

1. **Avant toute modification, explique ce que tu vas changer et demande confirmation.** Après le changement, vérifie que la construction GitHub Actions passe au vert.
2. **Les fiches de formation ne se modifient pas ici.** Elles se modifient dans le tableau Google Sheet (menu TALENTIA › Mettre à jour le site). Ne modifie jamais `data/sheet/*.csv` ni `data/dates.json` à la main : leur historique Git sert de preuve des versions des fiches pour Qualiopi.
3. **Les textes juridiques sont rédigés par TALENTIA** et ne se modifient que sur sa demande explicite, mot pour mot : mentions légales, conditions générales de vente, politique de confidentialité, réclamations, prévention des violences, accessibilité et handicap (`templates/mentions_legales.html`, `conditions_generales.html`, `confidentialite.html`, `reclamations.html`, `prevention_violences.html`, `accessibilite_handicap.html`).
4. **Aucun service externe sans accord écrit**, et sans mise à jour préalable de la politique de confidentialité : pas de cookie, pas de mesure d'audience (Google Analytics…), pas de vidéo intégrée (YouTube…), pas de carte Google Maps, pas de bouton de réseau social, pas de police chargée depuis un serveur tiers, pas de captcha (reCAPTCHA, hCaptcha, Turnstile). La politique de confidentialité affirme que le site n'en utilise aucun.
5. **Prestataires actuels, cités dans la politique de confidentialité** : GitHub Pages (hébergement), Formspark (formulaires, Belgique, données en Irlande), Microsoft 365 (messagerie). En changer impose de réécrire cette politique.
6. **Le référent handicap et le référent violences sont désignés par leur fonction et l'adresse contact@talentia-formation.com, jamais par un nom.** Pas de photo ni de nom du dirigeant sur le site.
7. **Les formations s'adressent aux structures** (établissements, services, associations, collectivités), **pas aux particuliers.**
8. **Accessibilité** : le site vise le RGAA / WCAG 2.1 AA (déclaration d'accessibilité publiée). Toute nouvelle page doit garder des contrastes suffisants, des titres hiérarchisés, des textes alternatifs et une navigation au clavier.
9. **Charte** : vert TALENTIA et touches ocre, polices Lexend (titres) et Inter (texte), hébergées dans `static/fonts`.

## Fonctionnement technique

- `build.py` génère le site dans `dist/` à partir de `data/sheet/*.csv` (tableau Google) et de `templates/` (Jinja2). `pdf.py` génère les PDF des fiches.
- `config.json` : adresse du site, identifiant Formspark, organisme certificateur, indicateurs Qualiopi (désactivés tant que TALENTIA n'a pas de résultats).
- Test local : `pip install -r requirements.txt` puis `python3 build.py --apercu --sans-pdf`.
- Chaque envoi sur `main` déclenche `.github/workflows/site.yml`, qui construit et publie sur GitHub Pages.

En cas de doute, demande d'abord à TALENTIA ou à Mehdi (MantiQ).
