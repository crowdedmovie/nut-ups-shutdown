---
name: write-clean-report
description: "Produire des rapports et livrables professionnels au style Word sobre en PDF (HTML/CSS @page vers Chromium/Brave headless) et/ou en DOCX natif éditable (python-docx), avec palette Carbone & Anthracite pur, IBM Plex Sans, zéro esthétique IA, contrôles automatiques et revue visuelle page par page. À invoquer pour créer, assembler ou refondre des rapports d'audit, PSSI, dossiers techniques, catalogues SLA, PCA/PRA ou synthèses de direction."
disable-model-invocation: true
---

# Production de rapports et livrables professionnels (Style Word Sobre - PDF & DOCX)

Ce skill encadre de bout en bout la transformation de contenus Markdown (et d'éventuels schémas SVG) en livrables professionnels sobres, authentiques et intemporels (type rapport d'audit ISO / ANSSI / cabinet de conseil rédigé sous Word), lisibles à l'écran comme à l'impression A4, **sans aucune esthétique « générée par IA »**, en **PDF** et/ou en **DOCX natif éditable**.

---

## 1. Prérequis et entrées à réunir

### Prérequis techniques
- **Python 3** (génération HTML/DOCX propre, typographie française, assertions automatiques).
- **Pour la sortie PDF** : navigateur **Chromium headless** installé localement (**Brave**, **Google Chrome** ou **Microsoft Edge**) supportant nativement CSS `@page` (`@bottom-left`, `@bottom-right`, `counter(page)`/`counter(pages)` et pages nommées `landscape`).
- **Pour la sortie DOCX** : paquet Python **`python-docx`** (génération OOXML native — ne jamais convertir le PDF ou le HTML en Word).
- **Police `IBM Plex Sans`** : chargée via Google Fonts pour le PDF (`wght@400;500;600;700` + italique `400;600`). Pour le DOCX, vérifier automatiquement si la police est installée localement sur la machine hôte (voir Étape 2B).
- **Rendu PNG pour revue visuelle** : `pdftoppm` (Poppler), `pypdfium2` ou `PyMuPDF` (`fitz`).

### Entrées variables à collecter avant de générer
Si une information critique manque et change matériellement le résultat, poser une question courte avant de lancer la génération :
1. **Format de sortie** : **`PDF`** (par défaut), **`DOCX`**, ou **`PDF + DOCX`** (PDF prêt à remettre + DOCX natif pour retouches manuelles ultérieures dans Word).
2. **Sources** : un ou plusieurs fichiers Markdown (ou brief structuré) + éventuels schémas `.svg` à inclure en annexe pleine page.
3. **Métadonnées de couverture** :
   - Organisation / client ;
   - Surtitre (`kicker`), titre principal et sous-titre ;
   - Référence et version (ex. `REF-01 - v1.0`), classification (ex. `Usage interne`, `Confidentiel`), destinataires ;
   - Auteur ou **mode 100 % anonyme** (ex. PSSI ou document client : préciser alors la liste des termes interdits à bloquer automatiquement : école, formation, candidat, enseignant, mention d'examen, etc.).
4. **Nombre de livrables & pagination cible** : 1 document unique ou N documents distincts ; contrainte stricte de pages (ex. `15-20 pages`, `≤ 20 pages hors annexes`).
5. **Variante de palette** (défaut recommandé : **Carbone & Anthracite pur** ; variante optionnelle : **Acier sombre**).

---

## 2. Règles strictes d'interdiction (non négociables)

Avant toute génération, vérifier que le contenu et la mise en forme (PDF comme DOCX) respectent **100 %** de ces interdictions :

1. **Aucun tiret long typographique** : zéro tiret cadratin (`—`, U+2014) et zéro demi-cadratin (`–`, U+2013) dans tout le document (titres, corps, tableaux, pieds de page, schémas). Utiliser exclusivement le tiret ASCII standard (`-`).
2. **Aucun gadget visuel « IA »** :
   - Zéro icône, zéro emoji, zéro pictogramme dans les titres, listes ou tableaux.
   - Zéro encadré coloré, zéro *callout box*, zéro carte à ombre portée ou fond teinté pour les notes/remarques.
   - Zéro bande verticale colorée à gauche des citations/blocs (`border-left` interdit).
   - Zéro badge, pilule ou pastille colorée (`pill` / `chip`) ; le code inline Markdown `` `...` `` est rendu en **texte courant normal** (sans fond gris ni bordure).
3. **Aucun séparateur horizontal nulle part** :
   - Aucun filet sous le nom de l'organisation, sous `Sommaire`, entre les entrées du sommaire, sous `H1`/`H2`, dans le corps (`<hr>` supprimé) ni au-dessus du pied de page.
4. **Zéro zebra striping dans les tableaux** :
   - Interdiction de `tbody tr:nth-child(even) td { background: ... }` (et d'alternance de trames dans Word).
   - 100 % des cellules de données ont un fond blanc pur (`#FFFFFF`). Seule la ligne d'en-tête des colonnes est foncée.
   - **Exception unique** : la *Fiche de gestion documentaire* en page de couverture (colonne gauche libellés `#F4F4F5`, colonne droite valeurs `#FFFFFF`).
5. **Discipline stricte sur le gras (`<strong>` / `run.bold`)** :
   - **Dans les tableaux** : gras autorisé **uniquement** dans la **colonne la plus à gauche (`idx == 0`)**. Toutes les autres colonnes (`idx >= 1`) sont strictement en graisse normale (y compris les `A` d'une matrice RACI ou les statuts).
   - **Hors tableaux** : gras autorisé **uniquement** sur :
     1. les titres (`H1`, `H2`, titre de couverture, entrées niveau 1 du sommaire) ;
     2. les intitulés de règles/clauses codées (ex. `REG-ORG-01 - ...`) ;
     3. les amorces de paragraphes ou d'items de liste **immédiatement suivies de deux-points (`:`)** (ex. `Périmètre INCLUS : ...`, `Hypothèse explicite : ...`).
   - **Partout ailleurs** (emphase en milieu de phrase, items sans `:`) : **aucun gras** (supprimer les `**...**` dans le parseur).
6. **Aucun en-tête de page courant** : marge supérieure totalement vide sur toutes les pages.
7. **Zéro rivière d'espaces sur texte justifié** : en HTML/PDF, insérer une césure invisible `<wbr>` après `/` entre caractères alphanumériques (`([A-Za-zÀ-ÿ0-9])/([A-Za-zÀ-ÿ0-9])` → `\1/<wbr>\2`).
8. **Zéro fuite Markdown brute** : aucun `**`, `*` isolé ou `` ` `` dans le texte visible du HTML, du PDF ou du DOCX final.

---

## 3. Charte visuelle, typographie et CSS de référence

### Palette par défaut (Option B - Carbone & Anthracite pur)
100 % achromatique, zéro dominante bleue :
- **Primaire `#18181B`** : organisation couverture, titre principal, `H1`, entrées L1 sommaire, titres de règles, libellés fiche documentaire.
- **Corps & en-têtes tableaux `#27272A`** : texte courant (`body`), cellules `td`, fond des `th` (texte `#FFFFFF`).
- **Anthracite adouci `#3F3F46`** : sous-titre couverture, entrées L2 sommaire, notes et bloc signature.
- **Graphite secondaire `#52525B`** : sous-titres `H2`, surtitre (`kicker`), classification couverture, références normatives italiques.
- **Métadonnées `#71717A`** : pied de page courant et pied de couverture.
- **Bordures `#D4D4D8`** : filets fins des tableaux (`0.6pt`) et de la fiche documentaire (`0.75pt`).
- **Surface légère `#F4F4F5`** : uniquement colonne gauche de la fiche documentaire.
- **Fond `#FFFFFF`** : page et 100 % des cellules de données des tableaux.

*(Variante optionnelle **Acier sombre** si demandée explicitement : substituer `#24303C` / `#4A5D70` / `#CBD2D9` / `#F3F5F7` en conservant toutes les règles ci-dessous.)*

### Typographie et mise en page (`@page` & échelle)
- **Police** : `IBM Plex Sans` (`400`, `500`, `600`, `700`, italique `400`/`600`), secours `Calibri, "Segoe UI", Arial, sans-serif`.
- **Typographie française automatique** :
  - Espace insécable (`&nbsp;` en HTML / `\u00A0` en DOCX) avant `:`, `;`, `?`, `!`, `%`, `»` et après `«` ; guillemets français `« ... »` (pas de guillemets droits `"` dans la prose).
- **Pagination `@page` (PDF)** :
  - Portrait : `size: A4 portrait; margin: 17mm 16mm 18mm 16mm;` (ou `18mm 16mm 19mm 16mm`).
  - Couverture `@page :first` : `margin: 18mm 17mm 16mm 17mm; @bottom-left { content: none; } @bottom-right { content: none; }`.
  - Annexes schémas pleine page `@page landscape_page` : `size: A4 landscape; margin: 11mm 13mm 14mm 13mm;`.
  - Pied de page courant (sans ligne au-dessus, `font-size: 7.8pt; color: #71717A; padding-top: 3.5mm;`) :
    - `@bottom-left` : `"<ORGANISATION> - <REF> v<X.Y> - <Classification>"`
    - `@bottom-right` : `"Page " counter(page) " / " counter(pages)`
- **Structure d'ouverture** :
  - **Page 1 (Couverture)** : `min-height: 256mm; display: flex; flex-direction: column; justify-content: space-between; page-break-after: always;` avec en-tête organisation/classification, bloc titre (`23pt` bold, sous-titre `10.5pt` `max-width: 92%`), **Fiche de gestion documentaire** (tableau 2 colonnes, libellés `#F4F4F5`, valeurs `#FFFFFF`), et mention de pied de couverture.
  - **Page 2 (Sommaire)** : titre `Sommaire` + entrées L1/L2 groupées par section avec espacements verticaux uniquement (`padding: 6px 0 7px 0`), `page-break-after: always;`, zéro trait.
- **Échelle typographique** :
  - Corps (`p`) : `9.5pt` à `9.7pt`, `line-height: 1.46` à `1.48`, `text-align: justify`, `orphans: 3; widows: 3;`, `margin-bottom: 9px`.
  - Paragraphe précédant immédiatement un tableau : `keep-with-next` (`break-after: avoid;` en CSS / `keep_with_next = True` en DOCX) pour éviter tout titre/intro orphelin en bas de page.
  - `H1` : `13.2pt` bold `#18181B`, `margin: 24px 0 11px 0`, `break-after: avoid`, zéro bordure.
  - `H2` : `10.8pt` bold `#52525B`, `margin: 16px 0 7px 0`, `break-after: avoid`.
  - `H3` : `9.8pt` semibold `#27272A`, `margin: 12px 0 5px 0`, `break-after: avoid`.
  - Notes / blockquotes : `9.1pt`, `#3F3F46`, `padding-left: 10px`, sans bordure ni fond.
  - Clauses / règles codées (`REG-*`) : `break-inside: avoid`, titre `#18181B` bold + référence normative `8.9pt` italique `#52525B`.
- **Tableaux multi-pages** :
  - `thead { display: table-header-group; }` (répétition automatique de l'en-tête sur la page suivante).
  - `tr { break-inside: avoid; page-break-inside: avoid; }` (aucune ligne coupée).
  - `th` : `background: #27272A; color: #FFFFFF; font-weight: 600; padding: 5.5px 6.5px; border: 0.75pt solid #27272A; vertical-align: bottom;`.
  - `td` : `background: #FFFFFF; color: #27272A; padding: 5px 6.5px; border: 0.6pt solid #D4D4D8; vertical-align: top; overflow-wrap: break-word;`.
  - Densité adaptative selon le nombre de colonnes : ≤ 4 col (`8.3pt`), 5 col (`8.1pt`), 6 col (`7.9pt`), ≥ 7 col (`7.7pt`, padding `4px 5px`).

### Règles complémentaires pour les schémas SVG en annexe (si présents)
- Style harmonisé : fond `#FFFFFF`, police `IBM Plex Sans`, palette Carbone/Anthracite avec accents pastel très doux uniquement pour différencier les zones critiques, **zéro bande de couleur en haut des cartes**, zéro bordure décorative superflue, zéro sous-titre redondant.
- **Pour le PDF** : lors de l'injection inline d'un `.svg` dans le HTML hôte, supprimer son éventuel `@import url(...)` Google Fonts interne (le HTML hôte charge déjà `IBM Plex Sans`) et l'encapsuler dans un conteneur `page: landscape_page;` ajusté plein cadre A4 paysage.
- **Pour le DOCX** : convertir le `.svg` en **PNG 300 DPI** avant insertion dans une section A4 paysage Word (compatibilité universelle Word).

---

## 4. Workflow d'exécution (étapes ordonnées)

### Étape 1 - Préparer et nettoyer les sources Markdown
1. Vérifier la hiérarchie des titres (`#`, `##`, `###`). En cas d'assemblage multi-fichiers, préfixer automatiquement les sous-titres avec le numéro du chapitre parent (`1.` → `2.1.`, `1.1.` → `2.1.1.`) pour garantir une numérotation continue sans rupture.
2. Remplacer tout `—` / `–` par `-`, convertir les guillemets droits en guillemets français `« ... »` dans la prose, supprimer les emojis et les séparateurs `---` superflus.
3. Si le mode **anonyme** est activé, purger toute mention interdite (école, promo, candidat, enseignant, nom d'épreuve).

### Étape 2A - Génération PDF (HTML/CSS `@page` → Chromium/Brave headless)
Écrire un script Python dédié (ex. `build_pdfs.py` dans un répertoire de travail/scratch) qui :
1. Parse le Markdown en appliquant strictement :
   - la règle du gras (`render_leadin_item` hors tableaux ; `idx == 0` uniquement dans les tableaux) ;
   - la conversion du code inline `` `...` `` en texte nu ;
   - `french_nbsp` et `<wbr>` après `/` ;
   - `keep-with-next` avant chaque tableau ;
   - le sommaire automatique L1/L2.
2. Assemble le document HTML complet (Couverture + Sommaire + Corps + Annexes paysage SVG optionnelles) avec le CSS exact de la section 3.
3. Génère le PDF via Chromium / Brave / Edge headless :
   ```powershell
   & "C:\Program Files\BraveSoftware\Brave-Browser\Application\brave.exe" `
     --headless=new --disable-gpu --no-pdf-header-footer `
     --virtual-time-budget=6000 `
     --print-to-pdf="<sortie.pdf>" "<source.html>"
   ```
   *(Adapter le chemin vers `chrome.exe` ou `msedge.exe` si Brave n'est pas présent, ou `google-chrome`/`chromium` sous Linux/macOS.)*

### Étape 2B - Génération DOCX native éditable (`python-docx`, si demandée)
Lorsque le format demandé inclut `DOCX`, générer un **vrai fichier Word natif** via `python-docx` (jamais par conversion depuis le HTML ou le PDF) en appliquant la même charte visuelle :
1. **Contrôle préalable de la police `IBM Plex Sans` sur l'hôte** :
   - Vérifier localement la présence des fichiers de police `IBMPlexSans*.ttf` / `.otf` (Windows : `C:\Windows\Fonts` et `%LOCALAPPDATA%\Microsoft\Windows\Fonts` ; macOS : `/Library/Fonts` et `~/Library/Fonts` ; Linux : `fc-list | grep -i "IBM Plex Sans"`).
   - **Si la police est absente** : ne pas bloquer la génération, appliquer tout de même `IBM Plex Sans` dans les styles Word, et **signaler explicitement à l'utilisateur dans le bilan de remise** que `IBM Plex Sans` n'est pas installée sur l'hôte et doit être installée (Google Fonts) pour que Word affiche la typographie exacte au lieu de `Calibri`.
2. **Styles Word natifs** :
   - Configurer `Normal` (`IBM Plex Sans`, `9.5pt`, `#27272A`, justifié, interligne `1.15` à `1.2`, espace après `6pt`), `Heading 1` (`13pt` bold `#18181B`, `keep_with_next = True`, zéro bordure), `Heading 2` (`10.8pt` bold `#52525B`, `keep_with_next = True`), `Heading 3` (`9.8pt` bold `#27272A`, `keep_with_next = True`).
   - Appliquer les mêmes règles strictes de gras (`idx == 0` uniquement dans les tableaux ; amorces suivies de `:` hors tableaux) et les espaces insécables françaises (`\u00A0`) dans les runs Word.
3. **Couverture, sommaire et pied de page natifs** :
   - `section.different_first_page_header_footer = True` ; en-tête vide sur toutes les pages.
   - Page 1 : titre, sous-titre et **Fiche de gestion documentaire** en vrai tableau Word 2 colonnes (`#F4F4F5` colonne gauche, `#FFFFFF` colonne droite, bordure `#D4D4D8` `0.5pt`), puis saut de page.
   - Page 2 : titre `Sommaire` + champ Word natif `TOC \o "1-2" \h \z \u` avec `<w:updateFields w:val="true"/>` dans `settings.xml` (mise à jour automatique des numéros de page à l'ouverture dans Word), puis saut de page.
   - Pied de page courant (pages ≥ 2, zéro filet au-dessus) : texte gauche (`<ORGANISATION> - <REF> v<X.Y> - <Classification>`) + tabulation droite avec vrais champs Word `PAGE` / `NUMPAGES` (`7.8pt`, `#71717A`).
4. **Vrais tableaux Word éditables** :
   - Créer chaque tableau via `doc.add_table(...)` avec `autofit = False` et largeurs de colonnes explicites.
   - En-tête : remplissage `#27272A`, texte `#FFFFFF` gras, attribut XML **`<w:tblHeader/>`** (répétition automatique sur les pages suivantes).
   - Lignes de données : fond `#FFFFFF` uniforme (zéro zebra), bordures `#D4D4D8` (`0.5pt`), attribut XML **`<w:cantSplit/>`** sur chaque `tr` (aucune ligne coupée entre deux pages), `keep_with_next = True` sur le paragraphe précédant le tableau.
5. **Annexes schémas en paysage** :
   - Ouvrir une nouvelle section (`WD_SECTION.NEW_PAGE`), basculer en `WD_ORIENT.LANDSCAPE` (inverser `page_width` / `page_height`, marges `12mm`), et insérer chaque schéma converti en **PNG 300 DPI** ajusté à la largeur utile.

### Étape 3 - Exécuter les 6 assertions automatiques (bloquantes)
Avant toute revue visuelle, exécuter par script les contrôles suivants sur chaque livrable produit :
1. **Zéro tiret long** : `0` occurrence de `\u2014` (`—`) et `\u2013` (`–`) dans le texte visible (HTML, PDF et/ou DOCX).
2. **Zéro fuite Markdown** : `0` occurrence de `**` ou `` ` `` dans le texte visible (HTML et/ou DOCX).
3. **Zéro zebra / zéro border-left / zéro `<hr>`** dans le HTML généré (et fond `#FFFFFF` uniforme sur les cellules de données dans le DOCX).
4. **Police** :
   - Sur PDF : vérifier que la chaîne binaire `IBMPlexSans` est présente dans le fichier `.pdf` (sinon Chromium a basculé sur une police de secours).
   - Sur DOCX : vérifier l'installation locale de `IBM Plex Sans` sur l'hôte et l'indiquer explicitement dans le bilan si elle manque.
5. **Pagination & structure** : compter le nombre exact de pages du PDF (et hors annexes si applicable) par rapport à la contrainte cible ; sur DOCX, vérifier que les tableaux ont bien `tblHeader` + `cantSplit` et que les champs `PAGE`/`NUMPAGES` sont présents.
6. **Anonymat (si requis)** : vérifier `0` occurrence des mots interdits (insensible à la casse) dans le texte extrait du PDF et/ou du DOCX.

### Étape 4 - Revue visuelle page par page (obligatoire)
1. Convertir chaque page du PDF en PNG (150 DPI via `pdftoppm -png -r 150` ou `pypdfium2`/`fitz`).
2. Inspecter visuellement les pages clés (couverture, sommaire, pages avec tableaux denses, coupures de chapitres, dernière page, annexes SVG) et **toutes les pages** sur un livrable final :
   - Aucune page quasi vide / orpheline en fin de document ;
   - Aucune coupure disgracieuse de ligne de tableau ou de titre isolé en bas de page ;
   - Aucune rivière d'espaces sur les paragraphes justifiés ;
   - Aucun débordement horizontal ni chevauchement dans les tableaux ou schémas SVG.
3. Corriger le CSS/Markdown et regénérer jusqu'à obtenir un rendu propre sur 100 % des pages.

### Points d'arrêt explicites (validation utilisateur)
S'arrêter et consulter brièvement l'utilisateur uniquement si :
- une contrainte stricte de pagination (ex. `≤ 20 pages`) impose de condenser du fond ou de scinder en plusieurs livrables ;
- un schéma SVG complexe nécessite un arbitrage de contenu/simplification avant figement ;
- des métadonnées de couverture (nom d'auteur, classification, anonymat) sont manquantes ou contradictoires.

---

## 5. Définition du livrable terminé et remise

Un livrable est considéré comme **terminé** uniquement lorsque :
- Le(s) fichier(s) `.pdf` (et/ou `.docx` si demandé) finaux sont générés au chemin attendu ;
- Les **6 assertions automatiques** passent à 100 % ;
- La **revue visuelle** confirme l'absence de page orpheline, de défaut de coupure, de débordement et d'artefact IA.

Lors de la remise, fournir un bilan concis comprenant :
1. Les liens cliquables vers chaque `.pdf` (avec son **nombre exact de pages**) et/ou `.docx` généré ;
2. Le résultat des **6 assertions automatiques** (police embarquée / statut d'installation locale de `IBM Plex Sans` pour le DOCX, tirets, Markdown brut, pagination, anonymat) ;
3. Le bilan de la **revue visuelle** (et tout ajustement effectué) ainsi que les éventuels placeholders restants (ex. `[Prénom NOM]`).
   - *Note si `PDF + DOCX`* : mentionner explicitement si `IBM Plex Sans` n'est pas installée localement sur l'hôte (pour Word), et rappeler qu'en cas de retouche manuelle dans le `.docx`, il conviendra de ré-exporter le `.pdf` depuis Word pour conserver une pagination identique.
