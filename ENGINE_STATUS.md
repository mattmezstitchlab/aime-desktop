# AIME Product Engine V1 — état d’implémentation

## Réel et persistant dans cette version

- API Express séparée du frontend (`server/app.js`), démarrée avec `npm run dev`.
- Stockage local de l’original dans `data/uploads/`; un fichier transformé n’écrase jamais cet original.
- Registre persistant JSON (`data/aime.json`) conçu comme une implémentation locale de repository : objets, versions, jobs, Magic Folders, feedback et activités survivent au redémarrage.
- Import multiple avec identifiant UUID, MIME, extension, taille, date, SHA-256, provenance et version `ORIGINAL` immuable.
- Détection réelle de doublon par hash avant analyse.
- Jobs persistants avec états et étapes réelles de traitement.
- Parsing réel des contenus textuels : TXT, CSV/TSV, JSON, XML, YAML, HTML, CSS, JS/TS, Python, PHP, Markdown, EML et VCF.
- Extraction déterministe de emails, téléphones, URL, montants, dates, références, organisation connue dans le contenu et signaux de mariage.
- Classification fondée sur le contenu et/ou l’extension : devis, facture, contrat, budget, conversation, faire-part, projet web.
- Relations recalculées à partir d’entités partagées et signaux de contexte.
- Proposition Magic Folder Wedding seulement lorsqu’au moins deux objets réellement analysés présentent des signaux de mariage ; création et feedback persistants via API.
- Édition du document reconstruit texte : création d’une version dérivée, conservation de l’original, réanalyse et export TXT réel.
- L’interface React lit désormais l’API. Les données de démonstration hardcodées ont été supprimées.

## Partiel

- Le document reconstruit est actuellement un contenu texte éditable, et non encore un éditeur de blocs/tableaux avec mise en page.
- Les relations sont une première couche déterministe (identité d’entités et signaux de contexte), pas encore un graphe avec recherche vectorielle.
- Les fichiers PDF binaires sont conservés et enregistrés mais le texte PDF n’est pas encore extrait dans cet environnement.
- Le stockage et la base sont locaux : une production nécessitera Postgres + S3/MinIO, migration et authentification.

## Bloqué / dépendance externe explicite

- **OCR image/scans : disponible localement** avec `tesseract.js` et les packs de langues français/anglais installés comme dépendances. La sortie comprend le texte et les blocs avec bounding boxes et confiance. Aucun appel IA distant ni faux résultat ne sont utilisés.
- **PDF sans couche texte : partiel** : la couche texte native est extraite avec `pdf-parse`. Un PDF scanné nécessite encore un rendu de page avant l’OCR ; il est explicitement marqué `NEEDS_OCR`, jamais simulé.
- Transcription audio/vidéo, vision/moodboard, rendu PDF/DOCX/XLSX, analyse complète de ZIP/PSD/AI/FIG, GitHub OAuth et index vectoriel ne sont pas implémentés : ils exigent les services/parseurs appropriés et constituent les prochaines verticales.

## Vérification reproductible

```bash
npm run dev
curl -F files=@./un-vrai-devis.txt http://localhost:3001/api/imports
curl http://localhost:3001/api/objects
```

Le second appel doit contenir le hash, le job `READY`, les entités extraites, la classification et la version originale. Envoyer le même fichier une seconde fois retourne `duplicateOf`.

## Langue et traduction

- La langue du contenu extrait est détectée localement avec `franc` et stockée dans les champs d’analyse (`code`, libellé, confiance).
- Une route de traduction réelle est prévue : `POST /api/objects/:id/translate` avec une langue cible. Elle crée une version `TRANSLATION`, sans toucher à l’original.
- Elle requiert une URL d’un fournisseur compatible LibreTranslate dans `TRANSLATION_URL` (et optionnellement `TRANSLATION_API_KEY`). Sans configuration, l’API renvoie explicitement `503` : aucune traduction factice n’est affichée.
