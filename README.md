voila le vrai projet avec les maquettes qu'on a actuellement, et donc quel est le lien pour que Arena puisse reprendre les maquettes frames ici ? PROJET : AI✦ME — AIME
VERSION : MVP PRODUCTION / FUNCTIONAL PROTOTYPE

IMPORTANT :
LES MAQUETTES UI EXISTENT DÉJÀ.

NE PAS REDESIGNER L'INTERFACE.
NE PAS MODIFIER ARBITRAIREMENT LES FRAMES.
NE PAS CRÉER UN NOUVEAU DESIGN SYSTEM.

Le travail demandé est de transformer les maquettes existantes en une véritable application fonctionnelle derrière l'interface.

Les 15 écrans Figma fournis constituent la référence visuelle et UX.

L'objectif est de construire LE MOTEUR AIME derrière ces écrans.

============================================================
1. CONCEPT FONDAMENTAL
============================================================

AI✦ME signifie AI + ME.

AIME est un bureau intelligent augmenté par l'intelligence artificielle.

Ce n'est PAS simplement :

- un Google Drive
- un Dropbox
- un Notion
- un gestionnaire de fichiers
- un OCR
- un chatbot
- un générateur de documents

AIME doit comprendre les fichiers comme des OBJETS INTELLIGENTS.

Un fichier importé n'est que la matière première.

Exemple :

Un PDF contenant un devis n'est pas seulement :

devis.pdf

AIME doit comprendre :

DOCUMENT
→ DEVIS
→ PRESTATAIRE
→ PERSONNE
→ MONTANT
→ DATE
→ PROJET
→ MARIAGE
→ CATÉGORIE BUDGET
→ RELATIONS AVEC D'AUTRES DOCUMENTS
→ ACTIONS POSSIBLES

Un même fichier peut donc appartenir simultanément à plusieurs contextes sans être dupliqué.

============================================================
2. PHILOSOPHIE PRODUIT
============================================================

Règle fondamentale :

IMPORTER ≠ STOCKER.

IMPORTER = COMPRENDRE.

AIME doit toujours suivre ce pipeline :

INPUT
↓
INGESTION
↓
OCR / EXTRACTION
↓
RECONNAISSANCE
↓
CLASSIFICATION
↓
STRUCTURATION
↓
NORMALISATION
↓
RELATIONS
↓
CONTEXTE
↓
PROPOSITIONS
↓
ACTION

L'utilisateur apporte la matière.

AIME fait le travail de compréhension.

============================================================
3. IMPORT UNIVERSEL
============================================================

Le point d'entrée principal est l'import.

L'utilisateur doit pouvoir importer pratiquement n'importe quelle matière numérique :

DOCUMENTS
- PDF
- DOC
- DOCX
- TXT
- RTF
- ODT

TABLEURS
- XLS
- XLSX
- CSV
- TSV

DONNÉES
- JSON
- XML
- YAML

IMAGES
- JPG
- JPEG
- PNG
- WEBP
- HEIC
- TIFF

CAPTURES
- screenshots
- captures de SMS
- captures WhatsApp
- captures email
- captures de sites
- captures de réseaux sociaux

WEB
- URL
- page web
- capture web

DESIGN
- SVG
- PSD
- AI
- FIG si techniquement possible
- exports graphiques

CODE
- HTML
- CSS
- JS
- TS
- PY
- PHP
- JSON
- YAML
- etc.

AUDIO
- MP3
- WAV
- M4A

VIDEO
- MP4
- MOV
- WEBM

ARCHIVES
- ZIP

TEXTE COPIÉ
- presse-papiers
- texte brut

PHOTO PRISE DIRECTEMENT DEPUIS LE TÉLÉPHONE

============================================================
4. PIPELINE D'INGESTION
============================================================

Créer une architecture d'import centralisée.

Chaque fichier entrant doit recevoir un identifiant unique.

Créer un objet :

AIME\_OBJECT

avec au minimum :

id
originalName
mimeType
extension
size
createdAt
source
storagePath
hash
status
confidence
classification
extractedContent
metadata
relations
projectIds
magicFolderIds
versionHistory

NE JAMAIS perdre le fichier original.

Conserver :

ORIGINAL
+
VERSION NORMALISÉE
+
DONNÉES EXTRAITES
+
TRANSFORMATIONS

============================================================
5. OCR — FONCTION CENTRALE
============================================================

L'OCR doit être une fonctionnalité réelle.

Il doit fonctionner sur :

- PDF scanné
- photo de document
- capture d'écran
- photographie
- document imprimé
- document manuscrit si possible
- facture
- devis
- contrat
- attestation
- courrier
- tableau
- formulaire
- conversation

Le système doit détecter :

texte
paragraphes
titres
tableaux
colonnes
listes
dates
montants
emails
téléphones
adresses
URLs
noms
entreprises
références
numéros de facture
numéros de devis
conditions
signatures
mentions importantes

L'OCR ne doit PAS simplement produire un bloc de texte.

Il doit essayer de reconstruire la STRUCTURE.

============================================================
6. RECONSTRUCTION DOCUMENTAIRE
============================================================

C'est une fonctionnalité majeure.

Si l'utilisateur importe :

PHOTO D'UN DEVIS

AIME doit produire :

1. image originale
2. OCR
3. structure détectée
4. document propre
5. document éditable

Exemple :

PHOTO
↓
OCR
↓
DETECTION :
- titre
- logo
- informations entreprise
- client
- tableau
- lignes
- quantités
- prix
- TVA
- total
↓
DOCUMENT ÉDITABLE

L'utilisateur doit pouvoir modifier directement :

titre
nom
adresse
date
quantité
prix
description
TVA
total

Le document reconstruit doit conserver autant que possible :

- hiérarchie
- tableaux
- alignements
- blocs
- typographie approximative
- logos
- images
- espacements

Créer un éditeur documentaire réel.

============================================================
7. TYPES DE DOCUMENTS
============================================================

AIME doit classifier sémantiquement les documents.

Ne PAS classer uniquement par extension.

Un PDF peut être :

Devis
Facture
Contrat
Attestation
Bon de commande
Relevé
Courrier
Présentation
Brief
Cahier des charges
Planning
Compte rendu
Formulaire
Note
Ticket
Billet
Justificatif
Invitation
Faire-part
Menu
Programme
Catalogue
etc.

Pour le mariage, reconnaître notamment :

Devis traiteur
Devis photographe
Devis DJ
Devis fleuriste
Devis salle
Contrat prestataire
Facture
Acompte
Justificatif
Faire-part
Liste invités
Menu
Planning
Timeline
Budget
Réservation
Adresse du lieu
Contrat de location
etc.

============================================================
8. DOCUMENT → OBJET AIME
============================================================

Chaque élément analysé doit devenir un AIME OBJECT.

Exemple :

devis-traiteur.pdf

devient :

Objet AIME
TYPE : Devis

DONNÉES :

Prestataire :
Laurent Traiteur

Montant :
2 800 €

Date :
12/04/2026

Échéance :
12/05/2026

Projet :
Mariage Léa & Tom

Catégorie :
Traiteur

Statut :
À valider

CONFIANCE :
94 %

RELATIONS :

→ Mariage Léa & Tom
→ Budget
→ Prestataire Laurent Traiteur
→ Facture correspondante
→ Contrat correspondant

============================================================
9. CLASSIFICATION PAR INTENTION
============================================================

AIME doit posséder deux couches de classement.

COUCHE 1 :
TYPE TECHNIQUE

PDF
IMAGE
VIDEO
AUDIO
CODE
DATA
etc.

COUCHE 2 :
INTENTION / SIGNIFICATION

Devis
Facture
Contrat
Photo
Inspiration
Conversation
Planning
Contact
Budget
Logo
Asset
Site web
etc.

Le type technique ne doit jamais empêcher le classement sémantique.

============================================================
10. CAPTURE D'ÉCRAN DE CONVERSATION
============================================================

Cas extrêmement important.

L'utilisateur importe une capture de :

SMS
WhatsApp
Messenger
email
conversation Instagram
etc.

AIME doit :

1. détecter qu'il s'agit d'une conversation
2. OCRiser le contenu
3. détecter les interlocuteurs
4. reconstruire les messages
5. identifier les personnes
6. détecter les dates
7. détecter les lieux
8. détecter les montants
9. détecter les décisions
10. détecter les demandes
11. détecter les tâches
12. détecter les échéances

Exemple :

“Bonjour, pour le mariage du 15 juin nous pouvons vous proposer 2 800 €...”

AIME doit comprendre :

Projet :
Mariage

Date :
15 juin

Personne :
Prestataire X

Montant :
2 800 €

Type :
Proposition commerciale

Action potentielle :
Comparer le devis

Puis proposer :

“J'ai trouvé une proposition de prestataire liée au mariage.”

“Créer un objet Devis ?”

“Ajouter au Magic Folder Mariage ?”

============================================================
11. RECONNAISSANCE DE CONTEXTE
============================================================

AIME doit rechercher les connexions entre les nouveaux éléments et les éléments déjà présents.

Exemple :

Import 1 :
devis-traiteur.pdf

Import 2 :
facture-traiteur.jpg

Import 3 :
capture WhatsApp

Import 4 :
contact-vcard

Import 5 :
budget.xlsx

AIME doit détecter :

Même prestataire
Même projet
Même période
Même montant
Même adresse
Même téléphone
Même email
Même événement

Puis proposer :

“Même contexte détecté.”

============================================================
12. MAGIC FOLDER
============================================================

Le Magic Folder est LE CŒUR de l'intelligence AIME.

Ce n'est PAS un dossier classique.

Un Magic Folder est un contexte dynamique.

Exemple :

MAGIC FOLDER
“Mariage Léa & Tom”

Il peut contenir virtuellement :

43 documents
128 images
7 contrats
12 devis
5 factures
3 conversations
2 vidéos
1 budget
4 liens web

Mais aucun fichier n'est nécessairement déplacé physiquement.

AIME crée des relations.

Un même objet peut appartenir à :

Mariage Léa & Tom
Budget
Prestataire
Timeline
Documents
Projet

sans duplication.

============================================================
13. DÉTECTION AUTOMATIQUE DES MAGIC FOLDERS
============================================================

AIME doit pouvoir dire :

“Je pense avoir trouvé un contexte commun.”

Exemple :

9 fichiers semblent appartenir au même mariage.

Afficher :

9 éléments
3 prestataires
2 lieux
1 budget
3 conversations

Confiance :
94 %

Nom proposé :

Mariage Léa & Tom

Explication :

“Ces éléments partagent plusieurs personnes, dates, montants et références communes.”

Actions :

Créer le Magic Folder
Modifier
Refuser

Si refus :

“Compris. Je ne regrouperai pas ces éléments de cette manière.”

Cette information doit pouvoir influencer les futures suggestions.

============================================================
14. GRAPHE GLOBAL
============================================================

Créer un moteur de relations.

Chaque élément peut être relié à :

Personne
Entreprise
Projet
Mariage
Lieu
Date
Montant
Document
Image
Conversation
Site
Asset
Tâche
Timeline
Budget
etc.

Le graphe doit évoluer automatiquement.

PLUS L'UTILISATEUR IMPORTE DE MATIÈRE,
PLUS AIME COMPREND LE CONTEXTE.

Le graphe ne doit donc jamais être statique.

============================================================
15. UNE VUE GRAPH UNIQUE
============================================================

Prévoir une vue centrale de type :

AIME GRAPH

Cette vue montre l'évolution du projet.

Exemple :

MARIAGE LÉA & TOM

au centre.

Autour :

Prestataires
Budget
Lieu
Invités
Documents
Photos
Timeline
Conversations
Contrats
Factures
Devis

Chaque nouvel import peut ajouter :

un nœud
une relation
une catégorie
une proposition
une action.

Le graphe doit pouvoir évoluer progressivement.

============================================================
16. MARIAGE = PREMIER CAS D'USAGE
============================================================

Le produit doit utiliser le mariage comme démonstrateur principal.

Mais le moteur ne doit PAS être codé exclusivement pour le mariage.

Créer une architecture générique :

Project
Context
Entity
Relation
Task
Document
Person
Place
Event
Budget
Timeline
MagicFolder

Le mariage devient simplement :

ProjectType = WEDDING

============================================================
17. MARIAGE — DÉDUCTION AUTOMATIQUE
============================================================

AIME doit pouvoir reconnaître qu'un ensemble de fichiers concerne un mariage.

Signaux :

- mots “mariage”
- noms des mariés
- date
- lieu
- prestataires
- devis
- contrats
- invités
- robe
- traiteur
- DJ
- photographe
- fleurs
- cérémonie
- réception
- budget
- faire-part

Puis proposer :

“Je pense qu'il s'agit de l'organisation d'un mariage.”

Créer :

MAGIC WEDDING

============================================================
18. DASHBOARD MARIAGE
============================================================

Une fois le Magic Folder accepté :

créer automatiquement un dashboard contextuel.

Sections :

Vue globale
Budget
Prestataires
Invités
Lieu
Timeline
Checklist
Documents
Contrats
Devis
Factures
Photos
Inspirations
Conversations

AIME doit alimenter ces sections automatiquement.

============================================================
19. BUDGET
============================================================

Si AIME trouve :

Devis :
2 800 €

Facture :
3 200 €

Budget prévu :
3 000 €

AIME doit détecter :

Écart :
+200 €

et expliquer :

“Le montant facturé dépasse le budget prévu de 200 €.”

Ne pas seulement afficher l'information.

Proposer une action :

Comparer les documents
Contacter le prestataire
Mettre à jour le budget
Marquer comme validé

============================================================
20. COMPARAISON DE DOCUMENTS
============================================================

AIME doit pouvoir comparer deux versions.

Exemple :

Devis V1
2 800 €

Devis V2
3 200 €

Identifier :

prix modifié
quantité modifiée
prestation ajoutée
prestation supprimée
date modifiée
conditions modifiées

Afficher un diff visuel.

Puis produire un résumé humain :

“Le devis V2 augmente de 400 € principalement à cause de l'ajout de X.”

============================================================
21. DOCUMENT → ACTION
============================================================

AIME ne doit pas uniquement comprendre.

Il doit proposer ce qu'on peut faire.

Exemple :

Devis détecté :

Actions :

Comparer
Classer
Ajouter au budget
Créer une tâche
Créer un contrat
Créer une facture
Envoyer
Archiver
Transformer en document éditable

============================================================
22. CHAÎNE DOCUMENTAIRE
============================================================

Créer des transformations intelligentes.

Exemple :

DEVIS
↓
VALIDÉ
↓
CONTRAT
↓
ACOMPTE
↓
FACTURE
↓
PAIEMENT

AIME doit pouvoir détecter qu'un document correspond potentiellement à l'étape suivante.

============================================================
23. OCR + ÉDITION
============================================================

L'édition doit être réellement exploitable.

Ne pas afficher uniquement :

“Texte extrait”

Créer un document structuré.

Exemple :

FACTURE

[LOGO]

Entreprise
Adresse
Email

Facture n° :
2026-042

Date :
12/08/2026

CLIENT
...

TABLEAU

Description | Quantité | Prix | Total

...

TOTAL HT
TOTAL TVA
TOTAL TTC

Chaque élément doit être éditable.

============================================================
24. EXPORT
============================================================

Permettre de transformer les documents reconstruits vers :

PDF
DOCX
TXT
CSV
XLSX selon le contexte

Pour les documents visuels :

PDF propre

Pour les données :

CSV/XLSX

Pour le texte :

TXT/DOCX

Préserver également l'original.

============================================================
25. IMAGES
============================================================

Lorsqu'une image est importée :

AIME doit déterminer si c'est :

Photo
Capture
Document
Logo
Illustration
Plan
Moodboard
Inspiration
Portrait
Asset
Justificatif
etc.

Pour les photos :

détection du contenu
objets
personnes
lieux
couleurs
date si disponible
contexte

============================================================
26. MOODBOARD
============================================================

Si plusieurs images semblent appartenir à une même direction artistique :

AIME doit proposer :

“Moodboard détecté.”

Puis :

regroupement
thèmes
palette
styles
textures
mots-clés

Exemple :

Mariage
Élégant
Naturel
Ivoire
Vert sauge
Doré

Créer une planche visuelle.

============================================================
27. WEB
============================================================

Si l'utilisateur importe :

URL
capture de site
HTML
CSS
JS
assets

AIME doit essayer de comprendre qu'il s'agit d'un projet web.

Détecter :

pages
composants
assets
styles
scripts
dépendances
structure

Puis proposer :

“Projet Web détecté.”

Créer un Magic Folder :

Projet Web

avec :

HTML
CSS
JS
Images
Fonts
Assets
Pages
Documentation

============================================================
28. PROJET WEB
============================================================

Si suffisamment d'éléments sont présents :

AIME doit pouvoir proposer :

“Ces fichiers semblent constituer un site web.”

Actions :

Prévisualiser
Organiser
Réparer
Reconstituer
Créer projet
Exporter
Publier

Prévoir une architecture compatible avec un futur push GitHub.

============================================================
29. GITHUB
============================================================

Préparer l'architecture pour GitHub.

AIME doit pouvoir associer :

Project
Repository
Branch
Commit
Files

Le MVP peut commencer par une simulation fonctionnelle si les credentials GitHub ne sont pas disponibles.

Mais l'architecture doit permettre ensuite :

Créer repository
Initialiser
Commit
Push
Synchroniser
Voir historique

============================================================
30. AUDIO
============================================================

Pour un fichier audio :

détecter :

Musique
Voix
Interview
Réunion
Note vocale
Podcast
etc.

Transcription si possible.

Puis extraire :

personnes
dates
actions
idées
tâches
projets

Une note vocale peut donc devenir une tâche ou un projet.

============================================================
31. VIDÉO
============================================================

Détecter :

durée
type
audio
personnes
transcription
sujets

Créer éventuellement :

Résumé
Transcript
Moments importants
Personnes
Projet associé

============================================================
32. CODE
============================================================

Analyser les fichiers code.

Détecter :

langage
framework
dépendances
structure
fichiers liés
erreurs évidentes
documentation manquante

Pour un ensemble HTML/CSS/JS :

reconnaître automatiquement :

“Projet Web”

============================================================
33. DESIGN
============================================================

Pour PSD / AI / SVG / assets :

détecter :

dimensions
palette
typographies si détectables
versions
éléments similaires
assets réutilisables

Créer des relations entre les assets.

============================================================
34. CONTACTS
============================================================

Extraire automatiquement les personnes depuis :

documents
emails
conversations
devis
factures
signatures
cartes de visite
fichiers VCF

Créer un objet :

PERSON

avec relations.

Exemple :

Laurent Traiteur

→ devis
→ facture
→ contrat
→ téléphone
→ email
→ mariage

============================================================
35. TIMELINE
============================================================

Toute date détectée peut potentiellement alimenter la Timeline.

Exemples :

date mariage
date rendez-vous
date livraison
date acompte
date facture
date échéance

AIME doit pouvoir détecter les conflits.

Exemple :

“Deux événements semblent avoir lieu simultanément.”

============================================================
36. ACTIONS INTELLIGENTES
============================================================

AIME doit posséder un moteur de suggestions.

Une suggestion doit toujours avoir :

WHAT
WHY
ACTION

Exemple :

“3 documents semblent être des versions du même devis.”

Pourquoi :
Même prestataire + même référence + dates proches.

Action :
Comparer

============================================================
37. NIVEAU DE CONFIANCE
============================================================

Chaque analyse importante doit avoir un score.

Exemple :

Type :
Devis — 98 %

Prestataire :
Laurent Traiteur — 96 %

Projet :
Mariage Léa & Tom — 91 %

Ne jamais présenter une déduction comme une certitude absolue.

============================================================
38. VALIDATION HUMAINE
============================================================

L'utilisateur reste toujours décisionnaire.

Pour toute action importante :

AIME propose.

L'utilisateur accepte.

OU

modifie.

OU

refuse.

AIME apprend de la décision.

============================================================
39. MÉMOIRE
============================================================

Créer une mémoire persistante.

AIME doit se souvenir :

des classifications
des corrections
des refus
des regroupements
des préférences
des projets
des relations
des transformations

Exemple :

Si l'utilisateur corrige :

“Ce type de document est toujours un contrat.”

AIME peut réutiliser cette information dans le contexte approprié.

============================================================
40. RECHERCHE SÉMANTIQUE
============================================================

La recherche globale ne doit pas être uniquement basée sur les noms de fichiers.

L'utilisateur doit pouvoir rechercher :

“Tous les documents concernant le traiteur du mariage”

“Les factures dépassant 1 000 €”

“Les conversations où le photographe est mentionné”

“Les fichiers concernant la salle”

“Tout ce qui a été importé cette semaine”

AIME doit retourner les objets pertinents.

============================================================
41. BUREAU
============================================================

Respecter exactement l'architecture des maquettes.

Sidebar gauche :

Magic
Projets
Documents
Images
Vidéos
Audio
Web
Design
Code
Contacts
Budget
Timeline
Lieux

Corbeille / stockage en bas.

Zone centrale :

contenu.

Panneau droit :

AIME Intelligence.

NE PAS remplacer cette architecture.

============================================================
42. AIME INTELLIGENCE
============================================================

Le panneau droit est dynamique.

Il ne doit jamais afficher la même chose partout.

Il dépend du contexte.

DOCUMENTS :

“2 doublons détectés.”

“3 devis liés au même prestataire.”

IMAGES :

“12 images semblent appartenir au même événement.”

AUDIO :

“Nouvelle transcription disponible.”

BUDGET :

“Dépassement détecté.”

TIMELINE :

“Conflit potentiel.”

LIEUX :

“3 documents mentionnent ce lieu.”

PROJETS :

“7 nouveaux éléments peuvent être rattachés.”

============================================================
43. ARCHITECTURE DE DONNÉES
============================================================

Prévoir les entités :

User
Project
AIMEObject
File
Document
DocumentVersion
DocumentBlock
OCRResult
ExtractedEntity
Person
Company
Place
Event
Date
Amount
Task
TimelineEvent
BudgetItem
Relation
MagicFolder
Suggestion
Transformation
Conversation
ConversationMessage
DesignAsset
WebProject
Repository
ImportJob
AIAnalysis

Relations :

AIMEObject ↔ AIMEObject
AIMEObject → Project
AIMEObject → Person
AIMEObject → Company
AIMEObject → Place
AIMEObject → Event
AIMEObject → Budget
AIMEObject → Timeline
AIMEObject → MagicFolder

============================================================
44. IMPORT JOB
============================================================

Chaque import doit avoir un état :

QUEUED
PROCESSING
OCR
ANALYZING
CLASSIFYING
LINKING
READY
NEEDS\_REVIEW
ERROR

Afficher une progression élégante.

============================================================
45. TRAITEMENT MULTI-FICHIERS
============================================================

IMPORTANT :

AIME doit pouvoir analyser plusieurs fichiers simultanément.

Exemple :

Utilisateur importe :

12 PDF
4 photos
1 XLSX
3 captures WhatsApp
2 JPG
1 DOCX

AIME ne doit pas traiter chaque fichier comme une île.

Il doit faire :

ANALYSE INDIVIDUELLE

puis

ANALYSE COLLECTIVE.

C'est cette seconde analyse qui permet de découvrir les Magic Folders.

============================================================
46. ANALYSE COLLECTIVE
============================================================

Après traitement :

AIME doit rechercher :

mêmes personnes
mêmes entreprises
mêmes lieux
mêmes dates
mêmes montants
mêmes références
mêmes mots-clés
mêmes événements
mêmes projets

Puis calculer des groupes potentiels.

Exemple :

Cluster A
9 fichiers
Mariage

Cluster B
6 fichiers
Projet Web

Cluster C
4 fichiers
Documents administratifs

============================================================
47. MAGIC FOLDER DYNAMIQUE
============================================================

Un Magic Folder doit continuer à vivre.

Après création :

nouvel import

→ analyse

→ si correspondance suffisante

→ proposer :

“Ce fichier semble appartenir à Mariage Léa & Tom.”

Ajouter

Ignorer

Toujours ignorer

============================================================
48. DOSSIERS VIRTUELS
============================================================

Un fichier ne doit jamais être physiquement copié uniquement parce qu'il appartient à plusieurs contextes.

Exemple :

devis-traiteur.pdf

appartient à :

Documents
Devis
Mariage
Budget
Laurent Traiteur

UNE SEULE SOURCE.

PLUSIEURS CONTEXTES.

============================================================
49. CORBEILLE / ARCHIVES
============================================================

Créer une vraie gestion :

Archiver
Restaurer
Supprimer
Suppression définitive

Conserver l'historique.

============================================================
50. VERSIONING
============================================================

Lorsqu'un document est transformé :

Original
Version 1
Version 2
Version éditée

Ne jamais écraser silencieusement l'original.

Afficher :

Historique

============================================================
51. PRIORITÉ DE DÉVELOPPEMENT
============================================================

P0 — OBLIGATOIRE

1. Import universel
2. Stockage fichier
3. OCR
4. Extraction texte
5. Classification
6. AIME Object
7. Métadonnées
8. Relations
9. Magic Folder
10. Bureau
11. AIME Intelligence
12. Document éditable
13. Recherche

P1

14. Multi-fichiers
15. Analyse collective
16. Budget
17. Timeline
18. Contacts
19. Conversations
20. Moodboard
21. Comparaison documents

P2

22. Projet Web
23. GitHub
24. Audio
25. Vidéo
26. Code
27. Design

============================================================
52. MODE DEMO
============================================================

L'application doit fonctionner immédiatement même sans clé API.

Créer un environnement DEMO.

L'utilisateur doit pouvoir importer de vrais fichiers.

Mais si une API IA/OCR externe n'est pas disponible :

utiliser un fallback local ou des données simulées cohérentes.

NE JAMAIS laisser un écran vide.

Le produit doit être démontrable.

============================================================
53. IA / ARCHITECTURE
============================================================

Construire les fonctions IA de manière modulaire.

Créer des services séparés :

ocrService
classificationService
extractionService
relationService
magicFolderService
documentReconstructionService
suggestionService
searchService
timelineService
budgetService
webAnalysisService

Ne pas mélanger toute la logique dans les composants UI.

============================================================
54. IMPORTANT — COÛTS IA
============================================================

Ne pas appeler inutilement une API IA.

Avant d'utiliser un modèle distant :

faire tout ce qui peut être fait localement de manière déterministe.

Exemples :

extension
MIME
hash
taille
dimensions
métadonnées
structure CSV
structure JSON
détection basique HTML
etc.

L'IA intervient lorsque l'interprétation sémantique est nécessaire.

============================================================
55. UX DE L'IMPORT
============================================================

L'écran d'import doit rester extrêmement simple.

L'utilisateur ne doit pas choisir :

“Quel type de fichier ?”

“Dans quel dossier ?”

“Quelle catégorie ?”

“Quel projet ?”

Il dépose simplement la matière.

AIME répond :

“J'ai compris.”

============================================================
56. EXEMPLE COMPLET — MARIAGE
============================================================

SIMULER CE SCÉNARIO DE BOUT EN BOUT :

Utilisateur importe :

photo\_devis.jpg
contrat.pdf
budget.xlsx
capture\_whatsapp.png
lieu.jpg
faire\_part.png
liste\_invites.xlsx
facture.pdf

AIME analyse.

Il détecte :

1 Devis
1 Contrat
1 Budget
1 Conversation
1 Lieu
1 Faire-part
1 Liste invités
1 Facture

Puis :

Personnes :
Léa
Tom
Laurent Traiteur
etc.

Puis :

Dates.

Puis :

Montants.

Puis :

Relations.

Puis :

MAGIC FOLDER :

“Mariage Léa & Tom”

Confiance :
94 %

Puis création automatique du contexte :

BUDGET
PRESTATAIRES
DOCUMENTS
INVITÉS
LIEU
TIMELINE
CONVERSATIONS
INSPIRATIONS

============================================================
57. EXEMPLE — PHOTO DE DEVIS
============================================================

Importer :

photo.jpg

AIME :

détecte document
→ OCR
→ détecte devis
→ extrait prestataire
→ extrait montant
→ extrait date
→ reconstruit document

Puis :

“J'ai identifié un devis.”

Actions :

Voir
Éditer
Comparer
Ajouter au budget
Ajouter au mariage

============================================================
58. EXEMPLE — CAPTURE WHATSAPP
============================================================

Importer :

whatsapp.png

AIME :

détecte conversation
→ OCR
→ reconstruit messages
→ détecte personnes
→ détecte dates
→ détecte demandes

Puis :

“Cette conversation semble liée au mariage.”

Propositions :

Créer contact
Ajouter au Magic Folder
Créer tâche
Ajouter à Timeline

============================================================
59. EXEMPLE — LOT DE FICHIERS WEB
============================================================

Importer :

index.html
style.css
script.js
logo.svg
hero.jpg

AIME :

détecte :

Projet Web

Puis :

“Ces 5 fichiers semblent constituer un site.”

Créer :

Projet Web

Structure :

/index.html
/css
/js
/assets
/images

Puis :

Prévisualiser
Analyser
Réparer
Publier

============================================================
60. EXEMPLE — PHOTOS
============================================================

Importer 30 images.

AIME détecte :

15 décorations
7 lieux
5 tenues
3 portraits

Proposition :

“Moodboard potentiel détecté.”

Créer automatiquement :

Décoration
Lieu
Tenue
Palette

============================================================
61. RÈGLE ABSOLUE
============================================================

AIME NE DOIT JAMAIS ÊTRE UN SIMPLE FILE MANAGER.

Le fichier est le point d'entrée.

Le contexte est le produit.

============================================================
62. CE QUI DOIT ÊTRE VISIBLE DANS LE PROTOTYPE
============================================================

Le prototype doit permettre de démontrer clairement :

IMPORTER
↓
COMPRENDRE
↓
CLASSER
↓
EXTRAIRE
↓
RECONSTRUIRE
↓
RELIER
↓
REGROUPER
↓
PROPOSER
↓
TRANSFORMER
↓
AGIR

============================================================
63. MAQUETTES EXISTANTES
============================================================

Les 15 écrans fournis sont la source de vérité visuelle.

Respecter :

- dimensions
- proportions
- sidebar
- trois colonnes
- couleurs
- typographie
- spacing
- composants
- hiérarchie
- AIME Intelligence
- navigation

Ne pas recréer une autre interface.

Le développement doit s'insérer DERRIÈRE ces maquettes.

============================================================
64. OBJECTIF FINAL
============================================================

Lorsque je dépose un fichier dans AIME, je ne veux jamais avoir à me demander :

“Où dois-je le ranger ?”

AIME doit répondre :

“Je sais ce que c'est.”

Puis :

“Je sais avec quoi il est lié.”

Puis :

“Je pense savoir dans quel contexte il appartient.”

Puis :

“Voici ce que je te propose d'en faire.”

Et l'utilisateur décide.

============================================================
65. CRITÈRE DE RÉUSSITE
============================================================

Le produit sera considéré comme réussi lorsque le scénario suivant fonctionne réellement :

JE PRENDS UNE PHOTO D'UN DEVIS.

→ IMPORT

→ OCR

→ RECONNAISSANCE

→ CLASSIFICATION “DEVIS”

→ EXTRACTION DES DONNÉES

→ RECONSTRUCTION DU DOCUMENT

→ DOCUMENT ÉDITABLE

→ DÉTECTION DU PRESTATAIRE

→ DÉTECTION DU MONTANT

→ DÉTECTION DE LA DATE

→ DÉTECTION DU PROJET

→ RELATION AVEC D'AUTRES DOCUMENTS

→ PROPOSITION MAGIC FOLDER

→ AJOUT AU BUDGET

→ APPARITION DANS LE DASHBOARD MARIAGE

→ HISTORIQUE

→ POSSIBILITÉ DE MODIFIER

→ POSSIBILITÉ D'EXPORTER.

C'est ce flux qui constitue le cœur de l'application.

NE PAS SE LIMITER À UNE DÉMONSTRATION VISUELLE.

CONSTRUIRE LE MOTEUR FONCTIONNEL DERRIÈRE LES MAQUETTES. https://figma.com/design/v8zt6fehOOdClp3HzKsiG8

Ce que le fichier contient pour Arena :
15 frames, toutes 1440×900, page unique (0:1) :

ID	Nom	Rôle
73:1108	screen-import	Accueil — étoile fuchsia, drop zone
77:5	screen-import-recognition	Pipeline d'ingestion — analyse IA en cours
65:7	screen-magic	Centre de commande IA — suggestions/actions
65:178	screen-projets	Magic Folders (Mariage Léa & Tom, etc.)
57:30	screen-documents	Liste fichiers + classification IA
57:219	screen-images	Grille images + reconnaissance
57:360	screen-videos	Grille vidéos + transcription
57:504	screen-audio	Liste audio + waveforms + transcription
57:774	screen-web	Captures web + extraction données
65:367	screen-design	Assets design + versions
65:551	screen-code	Fichiers code + dépendances
65:1037	screen-contacts	Contacts extraits automatiquement
65:1277	screen-budget	Budget 35 000€ + alertes dépassement
65:1488	screen-planning	Timeline + conflits agenda
65:1697	screen-lieux	Lieux + cartes
Structure commune à respecter :
Colonne gauche (240px) — Sidebar BUREAU (13 items) + Corbeille + Stockage
Zone centrale — Contenu avec filtres (onglets fuchsia)
Colonne droite (~280px) — Panneau "AIME Intelligence" contextuel
Design tokens :
Fond : #0B0B0C / Cartes : #141416 / Accent : #EC008C
Font : Inter (Extra Bold → Regular)
Active state sidebar : point fuchsia 6px, pas de surlignage
