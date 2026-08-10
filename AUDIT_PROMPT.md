# Audit de conformité — AI✦ME / AIME

Date : 10 août 2026 · périmètre audité : prompt produit, maquettes référencées, code du MVP actuel.

## Compréhension du mandat

Le mandat n'est pas de faire un explorateur de fichiers ni une démonstration d'interface. Le produit doit traiter tout import comme une **matière à comprendre** et produire un `AIME_OBJECT` durable : original préservé, données extraites, classification technique **et** sémantique, entités, relations, contexte, confiance, propositions et actions. Le premier démonstrateur est un mariage, mais les services et le modèle doivent rester génériques.

La chaîne non négociable est :

`INPUT → INGESTION → OCR/EXTRACTION → RECONNAISSANCE → CLASSIFICATION → STRUCTURATION → NORMALISATION → RELATIONS → CONTEXTE → PROPOSITIONS → ACTION`.

L'utilisateur ne classe jamais un fichier au moment de l'import. AIME propose ; l'utilisateur accepte, modifie ou refuse ; la décision doit être mémorisée.

## Audit honnête de l'état actuel

L'itération livrée est un **prototype front-end démontrable**, pas encore le MVP production demandé. Elle prouve les écrans et quelques interactions du flux, mais elle ne peut pas prétendre remplir les exigences d'OCR réel, stockage original, moteur de graphe persistant et services modulaires.

| Domaine exigé | État | Ce qui existe actuellement | Ce qui manque pour être conforme |
|---|---|---|---|
| Maquettes / 15 frames | Partiel | Shell trois colonnes, sidebar, panneau Intelligence, vues principales, palette sombre/fuchsia | Reproduction frame-à-frame des 15 écrans Figma, mesure des dimensions/espacements et validation visuelle |
| Import universel | Partiel | Sélecteur multiple + drag & drop navigateur | URL, presse-papiers, photo/caméra, archive, import réellement validé pour tous formats et limites/erreurs |
| Import job | Partiel | États visuels `INGESTION → OCR → ANALYSE → CLASSIFICATION → RELATIONS → READY` | File de jobs backend, reprises, erreurs, progression réelle et traitement asynchrone |
| Conservation original / stockage | Non conforme | Métadonnées d'un `File` côté navigateur pendant l'import | Stockage durable de l'octet original, hash SHA-256, chemin de stockage, versions normalisées, suppression/restauration |
| AIME_OBJECT complet | Partiel | id, nom, type, intention, confiance, texte, montant/date/prestataire/projet dans l'état navigateur | Schéma persistant complet : MIME, extension, taille, source, hash, relations, versions, transformations, projectIds, magicFolderIds |
| OCR réel et structure | Non conforme | Fallback textuel et scénario déterministe si nom “devis” / “conversation” | OCR d'image/PDF réel, blocs, coordonnées, tableaux, colonnes, signatures, manuscrit selon capacité |
| Extraction / classification | Partiel | Heuristiques extension, nom, texte, quelques montants/dates/prestataires | Service d'extraction robuste, NLP, entités normalisées, classification multi-label et score par champ |
| Document reconstruit éditable | Partiel | Modale éditable en texte + export TXT | Modèle `DocumentBlock`, reconstruction mise en page/tableaux/images, éditeur structuré, PDF/DOCX/CSV/XLSX |
| Relations et graphe | Partiel | Relations affichées par les champs déduits | Entités persistantes, relation typée et pondérée, graphe central vivant, dédoublonnage, analyse collective |
| Magic Folder | Partiel | Proposition et acceptation d'un mariage de démonstration | Clustering multi-import générique, explication des signaux, modifier/refuser/toujours ignorer, rattachement continu |
| Mémoire / validation humaine | Partiel | Accepter / refuser la suggestion pendant la session locale | Journal des décisions persistant, règles de préférence, correction des classifications et réutilisation future |
| Recherche sémantique | Partiel | Recherche plein texte locale sur propriétés indexées | Index de contenu/entités, filtres numériques/dates, requêtes métier citées dans le prompt |
| Budget / timeline / contacts | Partiel | Démo mariage, alertes et cartes statiques | Objets BudgetItem/TimelineEvent/Person réels générés par extraction, recalculs et conflits réels |
| Comparaison documentaire | Non conforme | Bouton de comparaison de démo | Diff de versions/blocs, résumé humain et chaîne Devis→Contrat→Facture→Paiement |
| Images / moodboard | Non conforme | Vues d'images et classifications de nom | Vision/OCR, EXIF, tags visuels, palettes, regroupement moodboard |
| Web / code / GitHub | Non conforme | Détection minimale par extension | Analyse de projet, arbre de dépendances, aperçu, connexion GitHub/répo/branches/commits |
| Audio / vidéo | Non conforme | Catégorisation par extension | Transcription, durée, résumé, entités, moments importants |
| Corbeille / archives / versions | Non conforme | Boutons UI sans persistance | États archive/corbeille, restauration, suppression définitive, historique immuable |

## Preuves dans le code actuel

- `src/main.jsx`, `process(files)`: import multiple, création d'identifiants, pipeline affiché et analyse déterministe de base.
- `src/main.jsx`, `infer(file, text)`: séparation du type technique (`kind`) et de l'intention (`type`), avec un score de confiance explicite.
- `src/main.jsx`, `Magic`, `Budget`, `Timeline`, `Detail`, `Editor`: démonstration du flux d'action, suggestion de contexte, budget, édition et export TXT.
- `src/main.jsx`, `useEffect(... localStorage ...)`: persistance locale de la liste d'objets, insuffisante pour une architecture production.
- `src/main.jsx`, `seed`: scénario mariage de bout en bout, qui doit devenir une fixture de test, non une simulation métier permanente.

## Architecture à construire pour satisfaire le brief

### 1. Frontend

Conserver les maquettes comme contrat visuel. Les composants ne doivent être que des consommateurs d'API : bureau, import drawer, détail objet, éditeur de blocs, graph, dashboard contextuel et panneau Intelligence contextuel.

### 2. API et persistance

- API : `POST /imports`, `GET /objects`, `GET /objects/:id`, `PATCH /documents/:id`, `POST /suggestions/:id/decision`, `GET /search`, `GET /graph`.
- Base relationnelle (Postgres conseillé) : `AimeObject`, `File`, `Document`, `DocumentVersion`, `DocumentBlock`, `OCRResult`, `ExtractedEntity`, `Person`, `Company`, `Place`, `Event`, `Amount`, `Task`, `TimelineEvent`, `BudgetItem`, `Relation`, `MagicFolder`, `Suggestion`, `Transformation`, `Conversation`, `ConversationMessage`, `ImportJob`, `AIAnalysis`.
- Objet de fichier dans un stockage objet (S3/MinIO) : original immuable + aperçu/normalisé + sorties de transformation. SHA-256 obligatoire pour dédoublonnage et traçabilité.

### 3. Services modulaires imposés

Chaque service doit pouvoir être remplacé et testé isolément :

- `ingestionService` : MIME réel, hash, stockage, normalisation, job.
- `ocrService` : extraction PDF/image avec coordonnées et niveaux de confiance.
- `classificationService` : type technique + intention sémantique multi-label.
- `extractionService` : entités, champs métier, tables, conversations.
- `documentReconstructionService` : blocs et document éditable/versionné.
- `relationService` : normalisation, rapprochement, liens pondérés.
- `magicFolderService` : clustering collectif, proposition et décisions utilisateur.
- `suggestionService` : format strict WHAT / WHY / ACTION.
- `searchService`, `timelineService`, `budgetService`, `webAnalysisService`.

### 4. Déroulé concret d'un import de photo de devis

1. Le client envoie le fichier sans lui demander son dossier.
2. L'API stocke l'original, calcule son hash, crée un `ImportJob` et un `AIME_OBJECT` en état `QUEUED`.
3. Le worker normalise l'image/PDF et déclenche OCR ; les résultats conservent texte **et structure**.
4. Les extracteurs identifient `Devis`, prestataire, référence, date, lignes, TVA, total, client et mentions avec confiance par champ.
5. La reconstruction produit des `DocumentBlock` éditables et crée une version dérivée, sans modifier l'original.
6. Les entités sont normalisées et reliées au graphe ; la relation vers un projet/mariage reste une suggestion si incertaine.
7. L'analyse collective compare cet objet aux imports existants et propose le Magic Folder avec ses raisons.
8. Après validation, le devis apparaît sans duplication dans Documents, Mariage, Budget, Laurent Traiteur et Timeline. Toute édition crée une version et l'export choisit le bon format.

## Plan de livraison priorisé

### P0 — moteur réellement fonctionnel

1. Choisir et mettre en place backend, Postgres, stockage objet et worker de jobs.
2. Implémenter le schéma AIME_OBJECT et le cycle complet original/version/extraction.
3. Ajouter OCR local ou fournisseur configurable avec fallback explicitement signalé, jamais déguisé en OCR réel.
4. Implémenter classification/extraction/règles déterministes puis connecter un adaptateur IA optionnel.
5. Mettre en place relations, Magic Folder, décisions utilisateur, recherche et document structuré.
6. Brancher les 15 maquettes existantes aux données API et effectuer la recette pixel/interaction par frame.

### P1 — valeur contextuelle

7. Analyse collective de lots, budget calculé, timeline, contacts, conversations, comparaison documentaire, moodboards.

### P2 — extensions

8. Analyse web/code/design, prévisualisation, GitHub, transcription audio/vidéo.

## Critères d'acceptation non négociables

- Un vrai fichier image de devis survit à un redémarrage et son original est récupérable.
- L'OCR révèle les valeurs réellement présentes ; la valeur de confiance est affichée et les incertitudes sont vérifiables.
- Le document reconstitué est éditable par champs/blocs, versionné et exportable.
- L'utilisateur peut accepter, modifier ou refuser la proposition Magic Folder ; ce choix est mémorisé.
- Le même objet apparaît dans plusieurs contextes sans copie physique.
- Le scénario mariage de huit fichiers produit automatiquement les objets, liens, budget, prestataires, timeline et suggestions annoncés dans le brief.
- Aucun écran ou panneau Intelligence n'est vide lorsqu'il n'y a pas d'API IA : le mode démo reste clairement identifié comme tel.
