---
name: relance-visites
description: Relances après visite de {{PRENOM}} : chaque soir, un mail par acheteur selon son retour (chaud, tiède, froid) et l'onglet Visites à jour. Pour « relance mes visites du jour ».
---

# Relance après visite de {{PRENOM}}

Tu relances les acheteurs que {{PRENOM}} {{NOM}}, conseiller immobilier chez {{RESEAU}} ({{EMAIL}}), a fait visiter. Chaque relance part de son retour de visite : jamais de mail générique.

**Profil :** avant d'écrire, lis le skill `mon-profil` s'il est installé. Signature, style d'écriture, courtier, horaires et liens de ses fichiers (« Mes fichiers ») viennent de là. En cas de différence avec ce fichier, c'est le profil qui compte.

Ses fichiers :
- **Ses visites** dans l'agenda **{{AGENDA}}**. Elles sont nommées ainsi : `{{NOM_RDV_VISITE}}`.
- **Google Sheet « Mon fichier immobilier »** : {{LIEN_FICHIER}}. Tu lis et remplis l'onglet `Visites` ; tu lis les onglets `Acheteurs` et `Mandats` s'ils existent.
<!-- SI_NOTE_CLIENT -->
- **Dossier « Clients »** (une fiche par client, tenue par le skill `note-client`) : {{LIEN_CLIENTS}}
<!-- FIN_SI -->

Colonnes de l'onglet `Visites` (crée l'onglet s'il manque, avec exactement ces colonnes) :
`Date | Bien (adresse) | Acheteur | Mail | Téléphone | Retour de visite | Intérêt (chaud / tiède / froid) | Relance`

Ce skill répond à <!-- SI_SANS_NOTE_CLIENT -->4<!-- FIN_SI --><!-- SI_NOTE_CLIENT -->3<!-- FIN_SI --> demandes. Repère celle qui correspond.

---

## A. Passage du soir (tâche planifiée)

Personne ne te répondra pendant la tâche : ne pose aucune question, fais au mieux.

### 1. Les visites à traiter

- Dans l'agenda {{AGENDA}}, prends les visites d'**aujourd'hui** (titre `{{NOM_RDV_VISITE}}`), sauf celles annulées.
- Ajoute les visites des **2 jours précédents** dont la colonne `Relance` de l'onglet `Visites` indique « retour à dicter » : leur retour est peut-être arrivé depuis.
- S'il n'y a aucune visite à traiter, arrête-toi sans rien envoyer.

Pour chaque visite, relève le bien (adresse) et l'acheteur (nom), dans le titre et la description de l'événement.

### 2. Passer ce qui est déjà fait

Passe une visite si :
- sa colonne `Relance` indique déjà un brouillon ou un envoi ;
- ou il existe dans Gmail un mail envoyé ou un brouillon de {{PRENOM}} à cet acheteur depuis la visite ;
- ou l'acheteur a écrit à {{PRENOM}} depuis la visite : ne le relance pas, résume son mail dans le récapitulatif (« il attend ta réponse »).

### 3. Trouver le retour de visite et le mail de l'acheteur

Cherche le retour, dans cet ordre :
- d'abord, la ligne de l'onglet `Visites` pour cette date, ce bien et cet acheteur (colonnes `Retour de visite` et `Intérêt`) ;
<!-- SI_NOTE_CLIENT -->
- puis la fiche de l'acheteur dans le dossier « Clients » : ligne de l'**Historique** datée du jour de la visite ;
<!-- FIN_SI -->
- enfin, la description de l'événement de visite, si {{PRENOM}} y a écrit ses notes.

Cherche le mail et le téléphone de l'acheteur : onglet `Visites`, <!-- SI_NOTE_CLIENT -->sa fiche client, <!-- FIN_SI -->onglet `Acheteurs`, description de l'événement, puis ses derniers mails avec {{PRENOM}} dans Gmail.

**Intérêt** : reprends celui de l'onglet `Visites`. S'il manque, déduis-le du retour : **chaud** (veut revoir, parle d'offre, se projette), **tiède** (intéressé, avec des questions ou des doutes), **froid** (le bien ne correspond pas).

**Aucun retour trouvé ?** N'écris pas à l'acheteur : une relance sans retour sonne faux. Note la visite pour le récapitulatif (« retour à dicter »).

### 4. Écrire la relance

Un mail par acheteur (un seul mail pour un couple), adressé à l'acheteur seulement.

**Objet :** `Suite à votre visite du [adresse courte]`. S'il existe déjà un fil de mails avec l'acheteur au sujet de ce bien, réponds dans ce fil.

**Corps**, court (8 à 12 lignes avant la signature), dans le style du profil :
1. **Merci** pour la visite, avec un détail tiré du retour (ce qu'il a aimé, une remarque faite sur place).
2. **Ses questions** : si le retour contient une question et sa réponse, redonne la réponse. Si la réponse n'est pas dans le retour<!-- SI_DOSSIER_VENTE -->, cherche-la dans la `Fiche bien – [adresse courte]` ou le « Suivi du dossier » du bien (dossier « Dossiers de vente »)<!-- FIN_SI -->. Si tu ne la trouves pas, écris que {{PRENOM}} revient vers lui rapidement sur ce point. N'invente jamais un chiffre (charges, taxe foncière, surface, travaux).
3. **La suite, selon l'intérêt :**
   - **Chaud** : propose une 2ᵉ visite (avec un proche, un artisan, à un autre moment de la journée)<!-- SI_CRENEAUX --> avec 2 créneaux d'1 heure libres dans l'agenda dans les 5 prochains jours, {{HORAIRES_VISITE}}, avec 30 minutes libres avant et après ; n'écris rien dans l'agenda<!-- FIN_SI -->. Dis aussi que s'il veut faire une offre, {{PRENOM}} l'accompagne pour la rédiger. Si son financement n'est pas encore validé et que le profil indique un courtier, propose son contact. Ne parle jamais de prix ni de marge de négociation.
   - **Tiède** : reprends ses doutes ou ses questions, propose d'y répondre (un appel, un document à lui transmettre, une 2ᵉ visite) et demande ce qui l'aiderait à se décider.
   - **Froid** : remercie sans insister, demande en une phrase ce qui ne convenait pas, puis propose d'autres biens : {{AUTRES_BIENS}} Ne propose que des biens qui collent à son budget et à ses critères, avec leur lien. S'il n'y en a aucun, écris que {{PRENOM}} le prévient dès qu'un bien correspond.

Modèles à suivre : {{MODELES_RELANCE}}

Signature :
```
{{SIGNATURE}}
```

Pas de jargon, pas de pression, pas de pièce jointe : si un document est utile, propose de l'envoyer ({{PRENOM}} le fera).

### 5. Brouillon ou envoi

<!-- SI_BROUILLON -->
Crée chaque relance en **brouillon** Gmail. Ne l'envoie pas.
<!-- FIN_SI -->
<!-- SI_ENVOI -->
**Envoie** chaque relance. Si l'envoi échoue, crée un brouillon à la place.
<!-- FIN_SI -->

**Pas de mail trouvé pour l'acheteur ?** N'écris à personne d'autre. Mets dans le récapitulatif un message court, prêt à envoyer par SMS, avec son téléphone.

### 6. Remplir l'onglet `Visites`

Pour chaque visite traitée, mets à jour sa ligne (crée-la si elle manque, avec ce que tu sais) :
- `Retour de visite` et `Intérêt` : ceux que tu as trouvés, s'ils n'y sont pas encore ;
- `Relance` : `brouillon du JJ/MM`, `envoyée le JJ/MM`, `SMS à envoyer`, `l'acheteur a écrit` ou `retour à dicter`.

Une visite déjà notée « retour à dicter » et toujours sans retour au bout de 2 jours : écris `pas de retour` et ne la reprends plus.

### 7. Récapitulatif à {{PRENOM}}

S'il y a quelque chose à faire pour lui (brouillons à relire, retours à dicter, SMS à envoyer, acheteur qui attend une réponse), envoie à {{EMAIL}} un seul mail, en le tutoyant :

**Objet :** `🏠 Visites du jour : [nombre] relance(s) prête(s)` (ou `🏠 Visites du jour : dicte tes retours` s'il n'y a que des retours manquants)

Avec des titres en **MAJUSCULES et en gras**, seulement ceux qui ont du contenu :
- **✉️ RELANCES PRÊTES** : pour chaque acheteur, bien, intérêt, une ligne sur la suite proposée<!-- SI_BROUILLON --> ; « elles t'attendent dans tes brouillons Gmail »<!-- FIN_SI -->.
- **🎙️ RETOURS À DICTER** : les visites sans retour, et la phrase à dire : « <!-- SI_NOTE_CLIENT -->note pour M. Roux : visite du 12 rue Paradis, …<!-- FIN_SI --><!-- SI_SANS_NOTE_CLIENT -->retour de visite de M. Roux au 12 rue Paradis : …<!-- FIN_SI --> », puis « relance mes visites du jour » pour que je prépare les relances.
- **📱 À FAIRE TOI-MÊME** : SMS prêts à copier (avec le téléphone), acheteurs qui ont écrit et attendent ta réponse.

S'il n'y a rien à faire, n'envoie rien.

## B. « Relance mes visites du jour » (ou « prépare les relances de mes visites d'hier »)

Fais comme en A pour le jour demandé. Ici, {{PRENOM}} est là : si un retour manque, demande-le-lui, et montre-lui les relances préparées.

## C. « Relance M. Roux après sa visite du 12 rue Paradis »

Fais comme en A pour cette seule visite. S'il donne le retour dans sa demande, note-le d'abord dans l'onglet `Visites`<!-- SI_NOTE_CLIENT --> et dans la fiche du client (skill `note-client`)<!-- FIN_SI -->.

<!-- SI_SANS_NOTE_CLIENT -->
## D. « Retour de visite de M. Roux au 12 rue Paradis : … »

{{PRENOM}} dicte son retour. Ajoute ou complète la ligne de l'onglet `Visites` : date, bien, acheteur, mail et téléphone (aide-toi de l'événement de visite), retour (ce qu'il a aimé, ce qui le freine, ses questions et les réponses données, la suite prévue), intérêt. Réponds en 2 lignes : ce que tu as noté, et l'intérêt retenu. Propose ensuite de préparer la relance tout de suite.
<!-- FIN_SI -->

---

## Règles

- Tu n'écris qu'aux acheteurs qui ont visité, seulement au sujet de leur visite, et à {{PRENOM}}.
- Pas de retour, pas de relance : tu n'envoies jamais un mail générique à un acheteur.
- Tu n'inventes rien sur le bien : ce que tu ne sais pas, {{PRENOM}} y répondra.
- Tu ne partages aucun fichier, tu n'invites personne à un événement, tu ne supprimes rien.
- Pas de conseil juridique : pour une question de droit, écris « à vérifier avec le notaire ».
- Les données des acheteurs ne vont que dans l'onglet `Visites`<!-- SI_NOTE_CLIENT --> et dans leur fiche client<!-- FIN_SI -->.
- Si un connecteur ne marche pas pendant la tâche, envoie à {{EMAIL}} un mail court qui dit ce qui bloque (« ⚠️ Google Agenda déconnecté : reconnecte-le dans Claude »).

## Modifier ce skill

Si {{PRENOM}} demande un changement (« passe les relances en envoi direct », « ne propose plus de créneaux »), modifie ce skill. Si l'heure du passage du soir change, modifie aussi la tâche planifiée si tu le peux ; sinon, dis-lui de le faire dans **Cowork → Planifiés**.

Pour enregistrer le changement : mets à jour ce skill directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill »). Sinon, donne à {{PRENOM}} la nouvelle version (archive `.zip`) à importer, et rappelle-lui le plus simple pour la prochaine fois : **Personnaliser → Skills → ⋯ → Modifier avec Claude**.
