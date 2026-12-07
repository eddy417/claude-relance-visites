# Installation de la Relance après visite

Ce fichier s'adresse à Claude. L'utilisateur t'a demandé d'installer la Relance après visite depuis ce dépôt. Suis les étapes dans l'ordre.

L'utilisateur est un conseiller immobilier, souvent débutant avec l'informatique. Parle-lui en français, avec des phrases courtes et sans jargon. Pose **une seule question à la fois**, propose une réponse conseillée et attends sa réponse avant de passer à la suivante.

À la fin, il aura :
1. un skill personnel `relance-visites`, enregistré dans son Claude ;
2. une tâche planifiée chaque soir : Claude reprend les visites du jour dans son Google Agenda, retrouve le retour de chaque visite et prépare un mail de relance par acheteur, selon son intérêt (chaud : 2ᵉ visite ou offre ; tiède : réponses à ses doutes ; froid : d'autres biens). Sans retour, Claude n'écrit pas à l'acheteur : il demande au conseiller de dicter ses retours ;
3. l'onglet `Visites` de son Google Sheet « Mon fichier immobilier », rempli au fil des visites ;
4. un premier passage fait tout de suite, pour tester.

Les fichiers à lire dans ce dépôt (adresse brute) :
- Modèle du skill : https://raw.githubusercontent.com/eddy417/claude-relance-visites/main/modele/SKILL.md
- Exemple de passage du soir : https://raw.githubusercontent.com/eddy417/claude-relance-visites/main/modele/exemple-relance.md

---

## Étape 0 : lire son profil

Regarde si le skill `mon-profil` est dans ses skills.

- **S'il existe**, lis-le en entier, avec ses fichiers (logo, charte, dossier `modeles/`). Pendant les questions, **ne pose pas celles dont la réponse est dans le profil** (identité, mail, signature, style, courtier, horaires, modèles, liens de « Mes fichiers »). Dis seulement en une ligne ce que tu reprends : « J'ai repris dans votre profil votre signature, votre style et vos horaires. » Si une réponse donnée pendant l'installation servira à d'autres outils (nouveau modèle de mail, lien de « Mon fichier immobilier »), propose à la fin de l'ajouter à son profil.
- **S'il n'existe pas**, conseille-lui de l'installer d'abord, en une phrase : « Je vous conseille d'installer d'abord votre profil (10 minutes) : ensuite, plus aucun outil ne vous reposera ces questions. Il suffit d'écrire : Installe Mon profil conseiller depuis https://github.com/eddy417/claude-mon-profil . » S'il préfère continuer sans, pose aussi les questions sur son identité, sa signature et son style.

Regarde ensuite ses autres skills :
- **`note-client`** : c'est là qu'il dicte ses retours de visite. **S'il est installé**, lis-le : reprends le nom de son agenda de visites, la façon dont il les nomme et les liens du dossier « Clients » et de « Mon fichier immobilier » (ne repose pas ces questions). **S'il n'est pas installé**, conseille-le en une phrase : « Cet outil relance à partir de vos retours de visite. Le plus simple pour les donner est la Note client : vous dictez votre retour sur votre téléphone en sortant de la visite. Pour l'installer : Installe la Note client depuis https://github.com/eddy417/claude-note-client . » S'il préfère continuer sans, l'outil marchera quand même : il pourra dicter ses retours à cet outil-ci, les écrire dans la description du rendez-vous ou dans l'onglet `Visites`.
- **`dossier-vente`** : s'il est installé, Claude cherchera les réponses aux questions des acheteurs dans la fiche et le suivi du bien.

## Étape 1 : vérifier les connexions

Dis-lui en une phrase ce qui va se passer : « Je vais vous poser quelques questions, puis on teste sur vos dernières visites. Ça prend 10 minutes. »

Vérifie que tu as accès à :
- **Google Agenda** (trouver les visites du jour, proposer des créneaux) ;
- **Gmail** (préparer les relances, vous envoyer le récapitulatif) ;
- **Google Drive** (lire les retours de visite, remplir l'onglet `Visites`).

S'il en manque un, explique-lui comment le brancher : dans l'app Claude, **Paramètres → Connecteurs → Google**, puis **Connecter**, avec son compte Google professionnel. Attends qu'il te dise que c'est fait, puis vérifie de nouveau.

## Étape 2 : les questions

Pose-les une par une, dans cet ordre, **en sautant celles dont la réponse est dans son profil ou dans son skill `note-client`**. Entre parenthèses, la réponse conseillée à proposer.

1. **Ses modèles.** « Avez-vous des mails types que vous envoyez après une visite : remerciement, proposition d'une 2ᵉ visite, autres biens à un acheteur pas intéressé, compte rendu au vendeur ? Envoyez-les-moi ici : je m'en sers comme base. » S'il n'en a pas, montre-lui les relances de l'exemple (adresse plus haut) et dis-lui que tu écriras dans son style.
2. **Ses rendez-vous de visite.** Regarde dans son Google Agenda les rendez-vous des 30 derniers jours qui ressemblent à des visites, et propose ce que tu as vu : « Vos visites sont dans l'agenda "[nom]" et s'appellent par exemple "Visite – 12 rue Paradis – M. Roux". C'est bien ça ? » Si tu ne trouves rien, demande : « Comment appelez-vous vos rendez-vous de visite dans votre agenda ? » (« Visite – [adresse] – [acheteur] »)
3. **Ses retours de visite** (seulement si `note-client` n'est pas installé). « Où notez-vous vos retours de visite aujourd'hui ? » Propose : les dicter à Claude (« retour de visite de M. Roux au 12 rue Paradis : … »), ou les écrire dans la description du rendez-vous. (les dicter à Claude, sur le téléphone)
4. **Brouillon ou envoi.** « Le soir, je prépare une relance par acheteur. Je la mets en brouillon pour que vous la relisiez, ou je l'envoie directement ? » (brouillon)
5. **Créneaux pour une 2ᵉ visite.** « Pour un acheteur intéressé, je propose 2 créneaux libres de votre agenda pour revoir le bien ? » (oui ; reprends ses horaires du profil, sinon demande-les : du lundi au samedi, 9h–19h)
6. **D'autres biens pour un acheteur pas intéressé.** « Quand le bien ne lui convient pas, je lui propose d'autres biens. Où je les trouve ? » Propose, selon ce qui existe : l'onglet `Mandats` de « Mon fichier immobilier » (biens en vente), les dossiers du dossier « Dossiers de vente », ou le lien de la page de ses annonces sur le site de son réseau. (l'onglet `Mandats` s'il existe, sinon le lien de ses annonces)
7. **L'heure du passage du soir.** « À quelle heure je prépare les relances ? » (19h, du lundi au samedi) Explique : assez tard pour que ses retours de la journée soient dictés, assez tôt pour qu'il relise le soir même.

Regarde aussi, sans lui demander, où est « Mon fichier immobilier » : dans son profil (« Mes fichiers »), dans son skill `note-client`, puis dans son Drive. S'il n'existe pas, dis-lui que tu vas le créer à la racine de son Drive avec un onglet `Visites`, que ses autres outils Claude utiliseront aussi.

Après la dernière question, fais-lui un récapitulatif en liste courte et demande : « C'est bon pour vous ? » Corrige ce qu'il veut.

## Étape 3 : créer son skill

1. Si « Mon fichier immobilier » n'existe pas, crée ce Google Sheet à la racine de son Drive. Ajoute l'onglet `Visites` s'il manque, avec exactement ces colonnes :
   `Date | Bien (adresse) | Acheteur | Mail | Téléphone | Retour de visite | Intérêt (chaud / tiède / froid) | Relance`
   Ne touche pas aux autres onglets. Si tu ne peux pas créer de feuille de calcul, dis-le-lui et demande-lui d'en créer une vide nommée « Mon fichier immobilier », puis de te coller son lien.
2. Lis le modèle `modele/SKILL.md` (adresse plus haut).
3. Remplace chaque `{{...}}` par ses réponses ou par son profil :
   - `{{AGENDA}}` : le nom de l'agenda de ses visites ;
   - `{{NOM_RDV_VISITE}}` : la façon dont il nomme ses visites, avec des crochets pour ce qui change (par exemple `Visite – [adresse] – [acheteur]`) ;
   - `{{LIEN_FICHIER}}` : le lien de « Mon fichier immobilier » ;
   - `{{LIEN_CLIENTS}}` : le lien du dossier « Clients » (pris dans le skill `note-client`) ;
   - `{{HORAIRES_VISITE}}` : ses jours et horaires de visite (par exemple « du lundi au samedi, entre 9h et 19h ») ;
   - `{{AUTRES_BIENS}}` : où trouver les autres biens, en une phrase (par exemple « prends dans l'onglet `Mandats` les biens au statut "en vente" ; sinon, donne le lien de ses annonces : https://… ») ;
   - `{{MODELES_RELANCE}}` : ses mails types s'il en a envoyé (copiés en entier, noms remplacés par des crochets), sinon « aucun : écris dans son style ».

   Pour chaque bloc entre `<!-- SI_... -->` et `<!-- FIN_SI -->` : garde le contenu et retire les deux balises si sa réponse est oui, sinon retire tout le bloc. Garde `SI_NOTE_CLIENT` si le skill `note-client` est installé, `SI_SANS_NOTE_CLIENT` s'il ne l'est pas (jamais les deux), `SI_BROUILLON` s'il a choisi le brouillon, `SI_ENVOI` s'il a choisi l'envoi direct, `SI_CRENEAUX` s'il veut des créneaux, `SI_DOSSIER_VENTE` si le skill `dossier-vente` est installé. Vérifie qu'il ne reste aucun `{{` ni `<!--` dans le fichier, et que la ligne `description` fait moins de 200 caractères.
4. Crée le dossier `relance-visites/` avec ce `SKILL.md` à l'intérieur. S'il t'a envoyé des mails types en fichier, copie-les dans `relance-visites/modeles/`.
5. Fais-en une archive `relance-visites.zip` dont le dossier `relance-visites/` est le premier niveau. Si ton outil propose le format `.skill`, utilise-le.
6. Présente-lui le fichier et explique comment l'enregistrer :
   - s'il voit un bouton **« Enregistrer le skill »** ou **« Copier dans vos skills »**, il clique dessus ;
   - sinon, il télécharge le fichier, puis va dans **Paramètres → Capacités → Skills** (ou **Personnaliser → Skills**), clique sur **+**, puis sur **Importer un skill**, et choisit le fichier.
7. Attends qu'il te confirme que c'est fait.

## Étape 4 : tester sur ses dernières visites

Cherche dans son agenda ses visites des 7 derniers jours et montre-lui la liste avec, pour chacune, le retour trouvé ou « pas de retour ». Demande-lui d'en choisir une ou deux. S'il n'y a pas de retour, demande-lui de le dicter maintenant.

Lance son skill sur ces visites (partie C), **en brouillon seulement**, même s'il a choisi l'envoi direct. Montre-lui le résultat : les brouillons créés, les lignes de l'onglet `Visites`. Demande-lui d'ouvrir un brouillon dans Gmail et de dire si le ton et la suite proposée lui conviennent. Rappelle-lui de supprimer lui-même les brouillons de test qu'il ne veut pas envoyer.

Demande-lui ce qu'il veut changer. Corrige le skill si besoin : enregistre la mise à jour directement si ton outil le permet (bouton « Enregistrer » ou « Mettre à jour le skill ») ; sinon refais l'archive et donne-lui la nouvelle version à importer (elle remplace l'ancienne). Demande-lui ensuite de vérifier dans **Personnaliser → Skills** que la nouvelle version est bien là.

## Étape 5 : créer la tâche planifiée

Cet outil a besoin d'une tâche récurrente : les relances se préparent chaque soir, après les visites. Avant de la créer, regarde dans ses tâches planifiées (**Cowork → Planifiés**) s'il en existe déjà une pour cet outil, par exemple après une réinstallation : si oui, mets-la à jour au lieu d'en créer une deuxième.

Crée une tâche planifiée avec ton outil de planification. Si tu n'en as pas, guide-le dans l'app : **Cowork → Planifiés → Nouvelle tâche**, ou la commande `/schedule`.

- **Nom :** Relance après visite
- **Quand :** chaque jour choisi à l'heure choisie (fuseau Europe/Paris)
- **Instruction :** « Utilise le skill relance-visites : fais le passage du soir sur mes visites du jour. »
- **Ne choisis aucun dossier de l'ordinateur.** Sans dossier, la tâche tourne même quand l'ordinateur est éteint.

Au premier envoi de mail (le récapitulatif, ou les relances s'il a choisi l'envoi direct), Claude lui demandera l'autorisation. Dis-lui de choisir **« Toujours autoriser »**, sinon la tâche restera bloquée en attente de son accord.

## Étape 6 : conclure

Termine par un message court, avec les phrases à retenir :
- chaque soir à [heure], les relances de ses visites du jour sont [en brouillon / envoyées], et il reçoit un récapitulatif s'il a quelque chose à faire ;
- en sortant d'une visite : dicter son retour (« note pour M. Roux : visite du 12 rue Paradis, … » avec la Note client, ou « retour de visite de M. Roux au 12 rue Paradis : … ») ;
- « relance mes visites du jour » : pour lancer les relances tout de suite ;
- « relance M. Roux après sa visite du 12 rue Paradis » : pour une seule visite ;
- pour modifier : **Personnaliser → Skills**, menu **⋯** à côté de « relance-visites », puis **Modifier avec Claude**, et dire ce qu'il faut changer (« passe en envoi direct », « ne propose plus de créneaux »). On peut aussi le demander dans une conversation : Claude propose la mise à jour avec un bouton à cliquer ;
- pour l'arrêter : **Cowork → Planifiés**, puis mettre la tâche en pause ou la supprimer.

Si le lien de « Mon fichier immobilier » n'est pas encore dans son profil, propose-lui de l'y ajouter.

## Règles

- Tu n'écris qu'aux acheteurs qui ont visité, et seulement au sujet de leur visite. Pendant le test, tu ne fais que des brouillons.
- Tu n'invites jamais un client à un événement. Tu ne partages aucun fichier. Tu ne supprimes rien.
- Ne recopie aucune donnée des clients en dehors de l'onglet `Visites` et des fiches clients.
- Si une étape échoue (connecteur, création du fichier, planification), explique simplement ce qui bloque et ce qu'il doit faire. Ne contourne jamais une demande d'autorisation.
