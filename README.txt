PORTFOLIO WEB — BOUALEM SASFI (FR / AR)
=======================================

Contenu de l'archive :
- index.html              : Version recommandée du site (légère et facile à modifier).
- assets/profile.jpg      : Votre photo de profil utilisée par index.html.
- portfolio_autonome.html : Version tout-en-un (photo intégrée dans le HTML).

Langues intégrées :
- Switch FR / AR dans l'en-tête avec bascule automatique LTR <-> RTL,
  police arabe Cairo et message WhatsApp adapté à la langue choisie.

Comment modifier vos projets ou votre numéro WhatsApp :
1. Ouvrez index.html avec un éditeur de code (VS Code, Notepad++, etc.).
2. Descendez jusqu'à la balise <script> en bas du fichier :
   - WHATSAPP_NUMBER : remplacez '213656376787' si vous changez de numéro.
   - PROJECTS_DATA   : ajoutez, modifiez ou supprimez vos projets dans ce tableau
     (chaque titre et description possède sa version { fr: '...', ar: '...' }).
     Pour un projet terminé, mettez status: 'done' et renseignez link: 'https://...'.
