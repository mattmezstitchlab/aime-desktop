# Audit navigation & classement — colonne gauche AIME

Date : 10 août 2026 · Source : vision produit, 15 écrans référencés et moteur P0 actuel.

## Conclusion exécutive

La colonne gauche actuelle contient : **Magic, Projets, Documents, Images, Vidéos, Audio, Web, Design, Code, Contacts, Budget, Timeline, Lieux**, puis Corbeille et Stockage.

Elle couvre bien les **types de matière** mais elle ne couvre pas encore suffisamment les **états de travail** ni les **objets intelligents** qu’AIME crée après import. Ajouter tous les futurs domaines directement dans la sidebar rendrait AIME semblable à un gestionnaire de fichiers. La bonne évolution est une navigation en trois couches :

1. **Travail à faire** — ce qui requiert une validation humaine.
2. **Contextes** — Magic Folders et projets.
3. **Connaissance générée** — objets transversaux extraits par le moteur.

Le classement doit rester une *vue virtuelle sur le graphe*. Aucun ajout à la navigation ne doit déplacer ou dupliquer un fichier original.

---

## Principe de décision

Un item ne mérite la colonne gauche que s’il répond à ces quatre critères :

- il représente une intention fréquente, pas un filtre occasionnel ;
- il peut agréger des AIME Objects de plusieurs types ;
- son contenu évolue avec l’analyse réelle ;
- il déclenche des actions spécifiques utiles.

Un item qui ne répond pas à cela doit rester un filtre, un onglet contextuel de projet, une recherche enregistrée ou une section de la vue Magic.

---

## Ajouts recommandés — P0 / priorité forte

### 1. À réviser / Inbox Intelligence

**Position proposée : tout en haut, entre Importer et Magic.**

**Contenu**
- imports `NEEDS_OCR`, `ERROR` ou `NEEDS_REVIEW` ;
- classifications sous le seuil de confiance ;
- doublons détectés ;
- propositions Magic Folder ;
- associations documentaires à valider ;
- fichiers sans contexte.

**Pourquoi c’est très avantageux**
- transforme l’IA en assistant de travail, pas en tableau décoratif ;
- donne un point d’entrée clair aux validations humaines exigées par le brief ;
- évite que les suggestions soient perdues dans le panneau droit ;
- rend visible la différence entre une déduction et une certitude.

**Actions réelles attendues**
Valider / corriger / refuser / toujours ignorer / fusionner doublon / ouvrir l’original / relancer le job.

**Données nécessaires**
`Suggestion`, `Job`, `Feedback`, scores de confiance et raison explicable.

### 2. Tâches

**Position proposée : après Timeline.**

**Contenu**
Tâches créées manuellement ou extraites d’une conversation, d’un email, d’une note vocale, d’un contrat ou d’une échéance.

**Pourquoi c’est très avantageux**
Le brief précise que : « nouveau devis attendu demain » doit pouvoir devenir « Attendre nouveau devis ». Sans une vue Tâches, AIME comprend mais ne permet pas d’agir.

**Actions réelles attendues**
Créer, assigner, échéancer, marquer fait, lier à un projet / objet / contact, convertir en événement Timeline.

**Données nécessaires**
`Task`, relation `AIMEObject → Task`, statut, échéance, responsable, provenance et confiance.

### 3. Conversations

**Position proposée : après Contacts ou en section Communication.**

**Contenu**
Captures OCRisées, exports WhatsApp, SMS, emails, fils reconstitués et messages extraits.

**Pourquoi c’est très avantageux**
Les conversations sont un cas d’usage central mais elles sont actuellement cachées sous Images ou Documents. Une vue dédiée permet de consulter les décisions, demandes, documents attendus et tâches détectées indépendamment de leur format d’origine.

**Actions réelles attendues**
Créer contact, créer tâche, ajouter à Timeline, rattacher au Magic Folder, marquer une décision, rechercher dans les messages.

**Données nécessaires**
`Conversation`, `Message`, interlocuteurs, date, source, OCR blocks, entités et actions détectées.

### 4. Inspirations / Moodboards

**Position proposée : après Images ou comme item contextuel dans un projet Wedding.**

**Contenu**
Images dont l’intention est inspiration, regroupements stylistiques, palette, textures, thèmes, doublons visuels et planches.

**Pourquoi c’est avantageux**
Pour le mariage, des images de robe, fleurs, lieu et papeterie ont une valeur de décision différente d’une photo documentaire. Les séparer évite de diluer l’usage moodboard dans une galerie générale.

**Risque à éviter**
Ne pas créer la vue tant que la classification visuelle n’est pas réelle ; sinon elle deviendrait une fausse galerie.

**Données nécessaires**
Vision/image tagging, palette, similarité, `Moodboard`, `MoodboardItem` et validation utilisateur.

---

## Ajouts recommandés — P1 / forte valeur quand le moteur correspondant existe

### 5. Prestataires / Organisations

**Position proposée : soit remplacer Contacts par « Personnes & organisations », soit sous-item de Contacts.**

**Contenu**
Personnes, entreprises, prestataires, rôles, coordonnées, contrats, devis, factures et conversations liés.

**Bénéfice**
Un traiteur n’est pas un simple contact : il est une organisation reliée à une chaîne devis → contrat → facture → paiement. Cette vue est essentielle au dashboard mariage.

**Recommandation UX**
Ne pas ajouter un item distinct si Contacts peut être renommé **Contacts** avec onglets **Personnes / Organisations / Prestataires**. Cela limite la largeur cognitive de la sidebar.

### 6. Contrats & paiements

**Position proposée : ne pas créer dans la sidebar globale au départ ; ajouter comme onglets dans un Magic Folder Wedding et raccourci depuis Budget.**

**Contenu**
Devis, contrats, acomptes, factures, paiements, échéances et écarts.

**Bénéfice**
C’est une chaîne métier critique, mais elle serait redondante avec Documents + Budget à l’échelle globale. Elle devient très forte dans le contexte d’un projet.

### 7. Graphe / Relations

**Position proposée : item sous Magic, masqué tant que le graphe n’a pas suffisamment de relations.**

**Contenu**
Vue interactive des nœuds AIME Object, entités, projets, relations et confiance.

**Bénéfice**
Rend visible la promesse fondamentale : le contexte plutôt que le rangement.

**Risque à éviter**
Un graphe décoratif ou illisible n’apporte rien. Ne l’exposer que lorsque les relations sont persistantes, explicables et filtrables.

### 8. Collections enregistrées

**Position proposée : sous Magic Folders, repliable.**

**Contenu**
Recherches sémantiques sauvegardées : « Factures > 1 000 € », « À relancer », « Documents du traiteur », « Importés cette semaine ».

**Bénéfice**
Offre le pouvoir d’un classement personnalisé sans créer de dossiers physiques ni gonfler la sidebar.

**Données nécessaires**
`SavedSearch`, requête, filtres, autorisations et index de recherche.

---

## Ajouts recommandés — P2 / spécialisés

### 9. Sites / Workspaces Web

L’actuel item **Web** peut devenir, lorsque l’analyse HTML/CSS/JS est réellement disponible :
- Captures et URLs ;
- Projets web / workspaces ;
- Prévisualisations ;
- Dépendances et problèmes ;
- Repositories Git.

**Ne pas séparer GitHub dans la sidebar globale** : GitHub est une intégration d’un Workspace Web, pas un type de matière universel.

### 10. Événements

Un événement est différent d’une date brute : mariage, rendez-vous, livraison, cérémonie, réception. À introduire seulement si plusieurs projets utilisent la Timeline ; sinon garder dans Timeline avec un type `Event`.

### 11. Automatisations

Vue réservée aux utilisateurs avancés : règles du type « Toute facture du traiteur rejoint ce Magic Folder et crée une alerte budget ». Très utile à terme, mais uniquement quand actions, permissions et logs sont robustes.

### 12. Partagés / équipe

À ajouter uniquement avec authentification et multi-utilisateur réel. Ce n’est pas un filtre local et ne doit pas être maquetté avant gestion des accès, rôles, activités et conflits.

---

## Éléments à ne pas ajouter comme items globaux

| Candidat | Pourquoi éviter une entrée sidebar globale |
|---|---|
| Devis, Factures, Contrats | Ce sont des filtres de Documents et des vues de projet / Budget. Trois entrées augmenteraient le bruit. |
| Tags | Un système de tags est une facette/recherche, pas un espace principal. |
| Archives | Peut rester dans Corbeille / statut de cycle de vie. |
| Doublons | Doit vivre dans À réviser ; sinon c’est une liste d’erreurs isolée. |
| Traductions | Ce sont des versions d’un document, pas une collection globale. |
| GitHub | Intégration liée aux Workspaces Web. |
| OCR | Étape technique et onglet de détail, jamais une catégorie de bureau. |
| « Fichiers récents » | Bien comme section Magic / accueil, pas comme silo permanent. |

---

## Proposition d’architecture visuelle cible

```text
[ Importer ]

TRAVAIL
  À réviser                  ← P0
  Magic
  Projets

CONNAISSANCE
  Documents
  Images
  Vidéos
  Audio
  Conversations              ← P0
  Inspirations               ← P1
  Web
  Design
  Code

ORGANISATION
  Contacts                   ← onglets Personnes / Organisations
  Budget
  Timeline
  Tâches                     ← P0
  Lieux

[ Collections enregistrées ] ← P1, repliable
[ Corbeille ]
[ Stockage ]
```

Sur les petits écrans, les sections doivent se replier. Les badges ne doivent afficher que des nombres actionnables, par exemple 4 éléments à réviser, jamais des totaux décoratifs.

---

## Ordre d’implémentation recommandé

### Étape 1 — ne pas attendre la vision / IA
1. **À réviser** : branché aux statuts de jobs, suggestions et feedbacks déjà existants.
2. **Tâches** : modèle, API, création manuelle, état et relation source.
3. **Conversations** : affichage une fois l’OCR/capture parser mis en place.

### Étape 2 — après analyse image et graphe robuste
4. Inspirations / Moodboards.
5. Personnes & Organisations avec vue prestataire.
6. Graphe relationnel filtrable.

### Étape 3 — après recherche et multi-projet
7. Collections enregistrées.
8. Workspaces Web / Git.
9. Automatisations et partage.

---

## Mesures de succès

Un ajout est validé seulement s’il permet une action réellement utile :

- **À réviser** : réduire les propositions non traitées à zéro.
- **Tâches** : une phrase dans une conversation devient une tâche traçable et liée.
- **Conversations** : retrouver une décision sans savoir où était la capture initiale.
- **Inspirations** : créer une planche depuis des images reliées sans copies.
- **Prestataires** : ouvrir un fournisseur et voir sa chaîne documentaire complète.
- **Graphe** : expliquer pourquoi deux objets sont liés et laisser l’utilisateur corriger.

AIME conserve ainsi sa règle : **une source originale, plusieurs contextes virtuels**.
