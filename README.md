# Bennoo — Une cérémonie, toute la famille, un seul endroit.

Bennoo (anciennement **NioFar**) est une application web qui permet aux familles d'organiser
ensemble leurs événements : mariage, baptême / ngenté, communion, anniversaire, cérémonie
religieuse, réunion familiale, cérémonie traditionnelle ou événement personnalisé.

Elle s'adresse aux familles du **Sénégal et de la diaspora** (France, Belgique, Italie, Espagne,
Canada, États-Unis…) qui organisent elles-mêmes, sans organisateur professionnel.

**Parcours :** Créer → Organiser → Financer → Inviter → Coordonner → Célébrer → Conserver.

---

## Sommaire

1. [État d'avancement](#1-état-davancement)
2. [Fonctionnement de l'application](#2-fonctionnement-de-lapplication)
3. [Rôles et confidentialité](#3-rôles-et-confidentialité)
4. [Technique](#4-technique)
5. [Données stockées](#5-données-stockées)
6. [Règles de sécurité Firestore expliquées](#6-règles-de-sécurité-firestore-expliquées)
7. [Mise en place de Firebase](#7-mise-en-place-de-firebase)
8. [Voir et mettre en ligne l'application](#8-voir-et-mettre-en-ligne-lapplication)
9. [Feuille de route](#9-feuille-de-route)
10. [Décisions prises](#10-décisions-prises)
11. [Limites connues](#11-limites-connues)
12. [Maquettes et suivi](#12-maquettes-et-suivi)

---

## 1. État d'avancement

| Élément | État |
| --- | --- |
| Étape 1 : comptes (email et Google), familles, invitations, événements | **Codée et essayée** sur le projet Firebase réel (connexion Google, accueil) |
| Étapes 2 à 4 : tâches et calendrier, budget, dépenses, contributions, invités et réponses | **Codées et essayées** le 02/11/2026 côté organisateur et invité sans compte ([rapport de test](docs/rapport-de-test-2026-11-02.md)) ; rôles trésorier et membre à essayer avec un second compte |
| Règles de sécurité Firestore | Étape 1 testée sur l'émulateur (18 tests) ; étapes 2 à 4 **écrites, non testées sur émulateur** (indisponible dans l'environnement de développement) : à vérifier avec le scénario de test |
| Liaison avec le projet Firebase | **Faite** : projet `bennoo-4186e`, configuration en haut de `js/app.js` (sans Google Analytics) |
| Étape 5 : application installable, pages légales, suppression de compte, transmission de la famille, quitter / archiver un événement, renommer la famille | **Codée** le 05/11/2026 ; règles Firestore à republier ; à essayer |
| Étape 6 : album photos | **Prévue** (forfait Blaze) |

Aucune donnée d'exemple n'est présentée comme réelle : tout ce qui s'affiche vient du projet Firebase.

---

## 2. Fonctionnement de l'application

### Écrans disponibles (étape 1)

| Écran | Ce que l'on peut faire | Maquette |
| --- | --- | --- |
| Lancement | Découvrir Bennoo, commencer ou se connecter | Planche 1 — écran 1 |
| Présentation (3 écrans) | Comprendre l'application ; « Suivant » ou « Passer » | Planche 1 — écran 2 |
| Inscription | Prénom, nom, email, mot de passe (8 caractères min.), acceptation des conditions, ou **Continuer avec Google** | Planche 1 — écran 3 |
| Vérification de l'email | Lien reçu par email, bouton « J'ai cliqué sur le lien », renvoi de l'email | — |
| Connexion | Email et mot de passe, afficher / masquer le mot de passe, ou **Continuer avec Google** | Écrans principaux — 2 |
| Mot de passe oublié | Réception d'un lien de réinitialisation (réponse identique que le compte existe ou non) | — |
| Accueil personnel | « Bonjour Awa 👋 », événements à venir et passés, bouton « + Créer » ; création de la première famille | Planche 1 — écran 4 |
| Family Hub | Nom de la famille, nombre de membres et d'événements, onglets Membres / Événements | Planche 2 — écran 1 |
| Inviter un membre | Lien valable 7 jours, envoi sur WhatsApp, copie, désactivation | Écrans principaux — 5 |
| Rejoindre une famille | Ouvrir le lien reçu, créer son compte ou se connecter, rejoindre | — |
| Détail d'un membre | Rôle, date d'arrivée ; un administrateur change le rôle ou retire le membre ; quitter la famille | Planche 2 — écran 2 |
| Créer un événement (5 étapes) | 1. Type · 2. Nom et description · 3. Date, lieu, ville · 4. Devise, budget prévu, invités prévus · 5. Participants choisis parmi la famille | Écrans principaux — 6 |
| Tableau de bord de l'événement | J - n, avancement de l'organisation (tâches terminées), invités confirmés, tâches restantes, budget global, contributions confirmées, prochaines tâches | Écrans principaux — 7 |
| Tâches (liste) | Filtres Toutes / À faire / En cours / Terminées avec compteurs, case à cocher, échéance, responsable ; checklist proposée selon la cérémonie | Écrans principaux — 8 |
| Calendrier | Mois par mois, jours avec tâches marqués, jour de l'événement en doré, tâches du jour choisi | Écrans principaux — 9 |
| Détail / création d'une tâche | Statut (À faire, En cours, Terminée), échéance, responsable, description ; modification et suppression par l'organisateur | Planche 4 — « Détail d'une tâche » |
| Budget | Budget global, part financée, contributions confirmées et en attente, dépenses engagées et payées, reste à financer ; répartition par catégorie | Écrans principaux — 10, planche 4 |
| Dépenses | Filtres Toutes / Payées / À payer ; ajout, modification, suppression (montant, catégorie, fournisseur, date, statut) | Planche 3 — 3 |
| Comptes prestataires | Profil prestataire, validation par l'administrateur, annuaire par catégorie, demande de devis et réponse, devis recopié dans le carnet. **Codé le 18/12/2026, à essayer** (règles à publier, administrateur à créer) | — |
| Prestataires | Carnet par catégorie (organisateur et trésorier) : devis, coordonnées, statut, le moins cher signalé ; appel / WhatsApp / e-mail ; « Retenir » crée la dépense à payer. **Codé le 18/12/2026, à essayer** (règles à publier) | — |
| Contributions | Filtres Promises / Déclarées / Confirmées ; déclaration par chacun, anonyme ou non ; confirmation par le trésorier ; don reçu d'un proche sans compte | Planche 3 — 4 |
| Invités | Foyers, nombre de places, téléphone ; lien personnel par WhatsApp ou copie ; réponses et compteurs | Écrans principaux — 11 |
| Carton d'invitation | Qui invite, message ; aperçu violet et doré tel que l'invité le voit | Écrans principaux — 11 « Aperçu » |
| Réponse d'un invité (RSVP) | Page ouverte depuis le lien personnel, **sans compte** : oui / non, nombre de personnes, petit mot | — |
| Participants | Liste avec rôles ; l'organisateur ajoute, change le rôle ou retire | — |
| Modifier l'événement | Réservé à l'organisateur ; le carton d'invitation publié suit automatiquement | — |
| Paramètres | Profil, familles, confidentialité, langue, déconnexion | Écrans principaux — 13 |
| Mon profil | Nom affiché, téléphone au format international | — |
| Conditions et confidentialité | Ce que voient les autres, où sont les données | — |

Sur téléphone, la navigation est une barre en bas (Accueil, Famille, Tâches, Budget, Plus), comme
dans les maquettes. Sur ordinateur, elle devient une barre latérale violette (maquette « Version desktop »).

### Ajouts du 30/10/2026 pour coller aux maquettes

| Élément | Où |
| --- | --- |
| Photos d'illustration (Unsplash, libres de droits) : lancement, présentation, bandeau de la famille, bandeau et vignettes des événements | Partout ; crédits dans « Conditions » |
| Photo de couverture au choix (3 ou 4 photos selon le type d'événement) | Création (étape 2) et « Modifier » |
| Carte du lieu (Google Maps, chargée seulement au clic) | Création (étape 3) et aperçu de l'événement |
| Accueil : recherche, événement à venir mis en avant (photo, avancement, chiffres, prochaines tâches), barre d'avancement sur chaque événement, **activité récente** | Accueil (2 colonnes sur grand écran, maquette 14) |
| « Mes tâches » (assignées à moi / toutes) et « Budget » (anneau par événement) | Barre de navigation |
| Vue **Kanban** des tâches | Tâches → Kanban |
| Anneau du budget et répartition par **provenance** (hôtes, famille, amis, diaspora, autres) | Budget |
| Contributions **Argent / En nature** | Budget → Contributions |
| **Comités** (nom et membres) | Participants de l'événement ; onglet Comités de la famille |
| Partage d'une invitation : **QR code**, lien, WhatsApp, e-mail, SMS, « Plus » | Invités → Partager |
| Carton d'invitation avec ornements dorés | Invités → Carton |
| **Compte à rebours vivant** (jours, heures, minutes, secondes) sur la photo de l'événement | Aperçu |
| **Étapes franchies** : 10 badges qui se débloquent selon les vraies données (date fixée, 5 tâches, mi-parcours, première contribution, 50 % financé, carton publié, premiers invités…) | Aperçu |
| **Save the date** : image 1080 × 1350 (photo, date, ville) créée dans le navigateur, à partager sur WhatsApp ou télécharger | Aperçu |
| **Programme du jour J** : déroulé heure par heure, géré par l'organisateur (collection `programme`) | Aperçu |
| **Feuille de route** : tâches par période avant le jour J, avec avancement | Tâches → Étapes |
| **Inspirations « Préparer… »** : cartes photo par cérémonie qui ouvrent l'assistant avec le type choisi | Accueil |
| Bandeaux photo des rubriques Mes tâches et Budget, états vides illustrés | Tâches, Budget, Invités |
| **Aide intégrée** : encadré repliable « À quoi sert cette page ? » en haut de chaque page (textes dans `HELP`, js/app.js) ; choix replié/ouvert mémorisé sur l'appareil | Toutes les pages |
| **Page de bienvenue** : but de Bennoo, 5 étapes, vie privée ; affichée une fois après la première connexion sur l'appareil, puis depuis Plus → Guide de Bennoo | `#/bienvenue` |
| **Visuel du 19/11/2026** : icônes au trait (violet et or) à la place des émojis de l'interface, qui changeaient d'un téléphone à l'autre ; carton d'invitation v3 — sceau aux initiales des hôtes, arabesques dorées aux quatre coins (Royal, Ivoire), bandeaux géométriques (Wax), photo en arche (Photo), titre masqué quand il répète les noms, talon détachable « Réservé pour » sur la page de l'invité, ouverture animée (désactivée si « réduire les animations ») | Partout, carton |
| **Album photos de l'événement** : onglet Souvenirs → Album ; chaque participant ajoute jusqu'à 20 photos d'un coup (légende facultative), agrandit, télécharge, retire les siennes ; l'organisateur peut tout retirer | `#/evenement/…/souvenirs` |
| **Livre d'or (messages et témoignages)** : onglet Souvenirs → Messages ; les participants publient directement ; les invités écrivent depuis leur lien de réponse et l'organisateur publie ou écarte leur message | `#/evenement/…/souvenirs/messages`, page de réponse |
| **Messages de la famille** : onglet Messages de chaque famille, lu par tous ses membres ; l'auteur ou un administrateur supprime | `#/famille/…/messages` |
| **Langues : français, anglais, wolof (bêta)** — choix sur l'appareil (Paramètres, écran de lancement, connexion, inscription, page de réponse des invités). Le code reste en français ; `js/i18n.js` traduit à l'affichage grâce aux dictionnaires `js/i18n/en.js` (≈ 870 textes + motifs pour les phrases avec nombres ou noms) et `js/i18n/wo.js` (≈ 430 textes de l'interface). Texte absent du dictionnaire = reste en français. Dates, heures et montants suivent la langue (mois et jours en wolof). Vérifier la couverture : `node outils/i18n-couverture.js en` (ou `wo`) | Partout |
| Visuel revu le 04/11/2026 : fond blanc, cartes fines, accueil comme la maquette 4 (photo + barre d'avancement, activité récente sur ordinateur seulement), bandeau photo de l'événement avec le titre dessous (maquette 7), tête de famille à photo ronde (maquette 5), chiffres courts « 4 200 000 F », anneau du budget coloré par provenance, lancement « Commencer » + « Déjà un compte ? Se connecter » | Partout |

### Types d'événements

Mariage · Baptême / Ngenté · Communion · Anniversaire · Cérémonie religieuse ·
Réunion familiale · Cérémonie traditionnelle · Événement personnalisé.

### Montants

Les montants sont saisis en **FCFA** (sans centimes) ou en **euros** (avec centimes) et stockés
en nombres entiers, sans arrondi. Exemple : « 4 200 000 » FCFA ; « 12,50 » €.

---

## 3. Rôles et confidentialité

### Rôles dans une famille

| Rôle | Droits |
| --- | --- |
| Propriétaire | Créateur de la famille ; ce rôle ne peut ni changer ni être retiré |
| Administrateur | Crée les liens d'invitation, change le rôle des membres (admin / membre), retire un membre |
| Membre | Voit les membres de la famille, crée des événements, peut quitter la famille |

### Rôles dans un événement

| Rôle | Droits |
| --- | --- |
| Organisateur | Modifie l'événement, gère les participants, crée et attribue les tâches, gère les dépenses, gère les invités et le carton ; voit les contributions **sans** le nom des anonymes |
| Trésorier | Gère les dépenses, **confirme les contributions**, enregistre les dons reçus, voit le nom des contributeurs anonymes |
| Membre | Voit les tâches, change le statut de celles dont il est responsable, voit les **totaux** du budget, déclare ses propres contributions |

Il reste **toujours au moins un organisateur** : un organisateur ne peut changer que le rôle des autres.

### Confidentialité (décisions du 29/10/2026)

- **Un événement n'est visible que de ses participants**, même à l'intérieur de la famille.
- **Le profil** (dont le téléphone) n'est visible que par son propriétaire.
- **Un simple membre ne voit que les totaux** du budget et des contributions, plus ses propres contributions.
- **Une contribution peut être anonyme** : nom visible du seul contributeur et du trésorier ; l'organisateur
  voit « Contributeur anonyme ».
- **La page d'un invité** n'affiche que le carton et son propre foyer ; la liste des invités est réservée
  aux organisateurs.
- **Pas de paiement dans l'application** : on donne comme d'habitude, on déclare, le trésorier confirme.
- Ces protections sont appliquées par **Firebase lui-même** (règles Firestore) : masquer un bouton
  dans l'écran n'est jamais considéré comme une protection suffisante.

---

## 4. Technique

Application web **statique** : HTML, CSS et JavaScript, sans étape de compilation, comme les
applications Lumen et Yond. Elle fonctionne sur téléphone et ordinateur.

```
index.html        page principale (charge Firebase depuis cdnjs et la police Poppins)
css/styles.css    tous les styles (violet profond, lavande, blanc, doré — d'après les maquettes)
js/app.js         toute la logique : Firebase, données, écrans, navigation
images/logo.svg   logo Bennoo
firestore.rules   règles de sécurité à coller dans la console Firebase
maquettes/        maquettes de référence (voir maquettes/README.md)
```

**Services utilisés**

| Service | Rôle | Coût |
| --- | --- | --- |
| Firebase Authentication | Comptes, mots de passe, sessions, emails de vérification et de réinitialisation | Gratuit |
| Cloud Firestore (édition Standard) | Base de données en ligne | Gratuit jusqu'à 1 Gio, 50 000 lectures et 20 000 écritures par jour |
| GitHub Pages ou Firebase Hosting | Mise en ligne du site | Gratuit (GitHub Pages sur dépôt privé : compte payant) |
| Firebase Cloud Storage (étape 6) | Photos de l'album | Forfait Blaze (carte bancaire) obligatoire |

**Navigation** : adresses de la forme `#/famille/<id>`, `#/evenement/<famille>/<événement>`… ;
elles fonctionnent sur tout hébergement statique et en ouvrant simplement `index.html`.

**Sécurité côté écran** : tout texte saisi est affiché comme du texte (jamais interprété comme du
code), les jetons d'invitation sont tirés au hasard (32 octets, impossibles à deviner), les messages
d'erreur ne révèlent jamais si un compte existe.

---

## 5. Données stockées

Les **mots de passe et sessions** sont gérés par Firebase Authentication : Bennoo ne les voit jamais.
Firestore contient uniquement :

```
users/{uid}                                       profil : nom affiché, téléphone, langue
families/{famille}                                nom, créateur, date de création
families/{famille}/members/{uid}                  rôle (owner, admin, member), nom, date d'arrivée
families/{famille}/invites/{jeton}                lien d'invitation : nom de la famille, expiration
families/{famille}/posts/{id}                     message à la famille : texte, auteur, photo de l'auteur, date
families/{famille}/events/{événement}             type, titre, description, date, lieu, ville,
                                                  devise, budget prévu, invités prévus, statut
families/{famille}/events/{événement}/participants/{uid}   rôle (organizer, treasurer, member), nom
  …/participants/{uid}/myContributions/{id}       index personnel « mes contributions »
  …/tasks/{id}                                    titre, description, échéance, statut, responsable
  …/expenses/{id}                                 libellé, catégorie, montant, fournisseur, date, statut
  …/contributions/{id}                            argent ou en nature, montant / valeur, objet, provenance, statut,
                                                  anonyme, nom (vide si anonyme), origine (soi / trésorier), précision
  …/contributions/{id}/private/identity           qui a contribué (contributeur et trésorier seulement)
  …/summary/budget, …/summary/guests              totaux partagés avec tous les participants
  …/committees/{id}                               comité : nom, membres
  …/guests/{jeton}                                foyer, téléphone, places, réponse, nombre présent, mot,
                                                  message pour le livre d'or (wish, wishState : pending / published / hidden)
  …/photos/{id}                                   album : miniature JPEG (< 80 000 caractères), légende, auteur, taille
  …/photos/{id}/full/image                        album : grande image JPEG (< 900 000 caractères), lue à l'ouverture
  …/messages/{id}                                 livre d'or : texte, auteur, kind (participant / guest)
  …/public/invitation                             carton : titre, type, date, lieu, qui invite, message
```

**Photos sans Cloud Storage** (décision du 06/11/2026) : Cloud Storage exige l'offre Blaze depuis le
3 février 2026. Les photos sont donc réduites dans le navigateur (≈ 1 600 px pour l'affichage, ≈ 420 px
pour la miniature) et rangées dans Firestore. Avantages : gratuit, aucune configuration, mêmes règles de
sécurité que le reste. Limites : qualité réduite (pas l'original), 1 Go gratuit au total (≈ 3 000 à
5 000 photos), chaque ouverture d'album lit les miniatures (48 par page). Alternative : passer en Blaze
et utiliser Cloud Storage (originaux, quotas plus larges, mais carte bancaire et règles Storage en plus).

Les totaux partagés (`summary`) sont recalculés par l'organisateur ou le trésorier chaque fois qu'il
ouvre l'aperçu, le budget ou les invités : un simple membre voit donc les chiffres de la dernière visite
d'un responsable (la date de mise à jour est affichée).

---

## 6. Règles de sécurité Firestore expliquées

> Explication complète, règle par règle, avec le tableau « qui peut faire quoi », les limites et les tests à faire après publication : [docs/regles-firestore.md](docs/regles-firestore.md).

Le fichier [`firestore.rules`](firestore.rules) est **la** sécurité de Bennoo : le site est public,
c'est Firebase qui décide, à chaque lecture et chaque écriture, si elle est autorisée.
**Principe de base : tout ce qui n'est pas explicitement autorisé est refusé.**

### Conditions communes

| Condition | Signification |
| --- | --- |
| Connecté | La personne a un compte et est connectée |
| Email vérifié | La personne a cliqué sur le lien de vérification ; **obligatoire pour toute action dans une famille**, pour qu'un lien transféré ne permette pas d'agir sous une fausse adresse |
| Données valides | Seuls les champs prévus sont acceptés, avec des longueurs et valeurs bornées (ex. nom de 1 à 80 caractères, budget entier positif, devise FCFA ou EUR) |
| Dates du serveur | Les dates de création et de modification sont celles du serveur, pas celles du téléphone |

### Règle par règle

**Profil (`users`)**
- Chacun lit, crée et modifie **uniquement son propre profil**.
- Téléphone au format international (`+221…`, `+33…`) ou vide.
- Personne ne peut lister les profils ni en supprimer.

**Famille (`families`)**
- Visible uniquement par **ses membres**.
- Création : la famille et l'appartenance « propriétaire » de son créateur sont enregistrées
  ensemble ; impossible de créer une famille au nom de quelqu'un d'autre.
- Seuls le propriétaire et les administrateurs peuvent renommer la famille.
- Impossible de lister toutes les familles ou d'en supprimer une depuis l'application.

**Membres (`members`)**
- Visibles uniquement par les membres de la même famille.
- On ne peut s'ajouter soi-même à une famille **qu'avec un lien d'invitation valide et non expiré**,
  et seulement avec le rôle « membre » (jamais administrateur ni propriétaire).
- Un administrateur peut passer un autre membre d'administrateur à membre et inversement ;
  **le propriétaire ne peut jamais être modifié ni retiré**.
- Chacun peut modifier son propre nom affiché et quitter la famille.

**Liens d'invitation (`invites`)**
- L'identifiant du lien **est** un jeton secret de 43 caractères : seul qui possède le lien peut le lire.
- Seuls le propriétaire et les administrateurs créent, listent et désactivent les liens.
- Durée : 7 jours (au plus 8 jours acceptés, pour tolérer une horloge de téléphone décalée).
- Un lien ne peut pas être modifié après sa création.

**Événements (`events`)**
- Visibles **uniquement par leurs participants**, même pour les autres membres de la famille.
- Tout membre de la famille peut créer un événement ; il en devient automatiquement organisateur.
- Seul un organisateur peut le modifier ; le créateur et la date de création ne changent jamais.
- Pas de liste globale des événements, pas de suppression depuis l'application.

**Participants (`participants`)**
- Visibles par les participants du même événement.
- Un organisateur ajoute **uniquement un membre de la famille**, avec le nom qu'il porte dans la famille.
- Un organisateur change le rôle **des autres** uniquement : il reste donc toujours un organisateur.
- Un participant peut se retirer lui-même, sauf s'il est organisateur.

**Étape 5 : départs et suppression**
- Chacun peut **supprimer son profil** (`users`).
- **Transmission de la famille** : en un seul lot, le propriétaire devient administrateur en désignant
  (`transferTo`) le membre qui devient propriétaire ; impossible sans cette désignation.
- **Organisateur qui part** : il repasse membre en désignant (`handoverTo`) un **autre organisateur**
  existant, puis se retire. Il reste donc toujours un organisateur.
- **Anonymisation** : un participant peut seulement remplacer son nom par « Compte supprimé ».

**Listes « Mes familles » et « Mes événements »**
- Chacun ne peut lister, à travers toutes les familles, **que ses propres** appartenances et participations.

### Ce qui n'est pas dans Firestore

Comptes, mots de passe, sessions, emails de vérification et de réinitialisation : gérés et protégés
par **Firebase Authentication**, sans règle à écrire.

**Tâches (`tasks`)**
- Visibles par tous les participants de l'événement.
- Créées, modifiées et supprimées par un organisateur ; le responsable doit être un participant.
- Le responsable d'une tâche peut **seulement** changer son statut.

**Dépenses (`expenses`)**
- Lues et gérées **uniquement par l'organisateur et le trésorier**. Montant entier strictement positif,
  catégorie et statut dans les listes prévues.

**Prestataires (`vendors`, ajouté le 18/12/2026)**
- Lus et gérés **uniquement par l'organisateur et le trésorier**. Nom, catégorie, devis, téléphone,
  e-mail, notes, statut (contacté, devis reçu, retenu, écarté). « Retenir » crée la dépense à payer
  dans le même lot. Détail : [docs/regles-firestore.md](docs/regles-firestore.md), 6.9 bis.

**Comptes prestataires (`pros`, `quoteRequests`, `admins`, ajoutés le 18/12/2026)**
- Tout compte Bennoo peut créer un profil prestataire (Plus → Espace prestataire). Il apparaît dans
  l'annuaire **après validation par un administrateur** (document `admins/{uid}` créé dans la console).
- L'organisateur ou le trésorier envoie une demande de devis depuis Budget → Prestataires → Annuaire ;
  le prestataire répond (montant ou refus) et la réponse remplit le carnet. Détail : 6.9 ter.

**Contributions (`contributions`)**
- Lues par l'organisateur et le trésorier ; chacun lit **les siennes**.
- Un participant déclare pour lui-même (« promise » ou « déclarée », jamais « confirmée »), sous son
  propre nom ou anonymement ; il peut la modifier ou la retirer tant qu'elle n'est pas confirmée.
- **Seul le trésorier confirme**, corrige ou supprime, et peut enregistrer le don d'un proche sans compte.
- L'identité d'un contributeur anonyme est dans un document séparé (`private/identity`) que seuls
  le contributeur et le trésorier peuvent lire.

**Totaux (`summary`)**
- Lus par tous les participants ; écrits par l'organisateur ou le trésorier (budget) et l'organisateur
  (invités), uniquement avec des nombres entiers positifs.

**Invités (`guests`) et carton (`public/invitation`)**
- La liste des invités est réservée aux organisateurs.
- Chaque foyer a un jeton secret de 43 caractères : avec son lien, on lit **son** invitation et on y
  répond (oui avec 1 à « places » personnes, ou non), sans compte, sans pouvoir changer autre chose.
- Le carton est lisible avec le lien ; seul un organisateur le publie.

---

## 7. Mise en place de Firebase

1. **Créer le projet** « bennoo » sur [console.firebase.google.com](https://console.firebase.google.com),
   séparé des projets Lumen et Yond.
2. **Authentication → Méthode de connexion** : activer « Adresse e-mail / Mot de passe » et **« Google »**
   (choisir l'adresse email d'assistance du projet).
   Dans les paramètres : mot de passe de 8 caractères minimum, protection contre l'énumération
   des emails activée.
3. **Firestore Database → Créer** : édition **Standard**, mode **production**, région en **Europe**
   (`eur3` ou `europe-west1` — ce choix est définitif). Une seule base (celle par défaut).
4. **Firestore → Règles** : remplacer tout le contenu par celui de `firestore.rules`, puis **Publier**.
5. **Firestore → Index → Champ unique** : ajouter deux exceptions sur le champ `uid`,
   portée « Groupe de collections », ordre croissant : une pour `members`, une pour `participants`.
   Sans elles, « Mes familles » et « Mes événements » restent vides.
6. **Paramètres du projet → Vos applications → Web** : créer l'application et copier le bloc
   `firebaseConfig` en haut de `js/app.js`. Ces valeurs ne sont pas secrètes.
7. **Authentication → Paramètres → Domaines autorisés** : ajouter le domaine du site
   (par exemple `eugenepascal.github.io`).

---

## 8. Voir et mettre en ligne l'application

- **Sur son ordinateur** : télécharger le dépôt et ouvrir `index.html` dans le navigateur.
- **GitHub Pages** : Settings → Pages → branche `main`, dossier `/ (root)`. Pour un dépôt privé,
  GitHub demande un compte payant ; sinon rendre le dépôt public, comme Lumen et Yond.
- **Firebase Hosting** (recommandé, adresse `https://bennoo-4186e.web.app`) : le site et la connexion
  Google sont à la même adresse, donc plus d'avertissements « Cross-Origin-Opener-Policy » et une
  connexion fiable sur iPhone. Le dépôt contient `firebase.json`, `.firebaserc` et
  `.github/workflows/firebase-hosting.yml` : chaque modification de `main` est mise en ligne
  automatiquement, dès que le secret GitHub `FIREBASE_SERVICE_ACCOUNT_BENNOO_4186E` existe.
  Pour le créer une fois : `git clone https://github.com/eugenepascal/Bennoo && cd Bennoo`, puis
  `npx firebase-tools login` et `npx firebase-tools init hosting:github` (dépôt `eugenepascal/Bennoo`,
  pas de script de build, mise en ligne au push sur `main` : oui ; ne pas écraser `firebase.json`).
  Mise en ligne manuelle possible : `npx firebase-tools deploy --only hosting`.
  Sur cette adresse, `authDomain` devient automatiquement `bennoo-4186e.web.app` (voir `js/app.js`).

---

## 9. Feuille de route

| Étape | Contenu | État |
| --- | --- | --- |
| 1 | Comptes, familles, invitations, création d'événement, tableau de bord simple | Codée et essayée |
| 2 | Tâches : responsable, échéance, statut, checklist selon la cérémonie, calendrier | Codée — à essayer |
| 3 | Budget, dépenses, contributions (promise → déclarée → confirmée), anonymat, totaux | Codée — à essayer |
| 4 | Invités par foyer, lien personnel WhatsApp, QR code, réponse (RSVP) sans compte | Codée — à essayer |
| 5 | Tableau de bord complet, installation sur téléphone, pages légales, suppression de compte | Codée — à essayer |
| 6 | Album photos de l'événement (forfait Firebase Blaze) | Prévue |
| — | Avant l'ouverture au public : tests avec 5 familles, avis juridique (CDP Sénégal, RGPD) | Prévue |

**Après la V1** : connexion par téléphone et Apple · paiements en ligne (Wave, Orange Money,
carte, via un prestataire agréé) · notifications automatiques (push, email, WhatsApp) · Diaspora Mode
(voyage, hébergement, accueil des proches) · plan de table · documents partagés · Family Passport et
arbre familial · Bennoo Copilot (assistant IA) · Yond Live (jour J, programme, carte, gamification) ·
wolof complet relu par des locuteurs natifs · Bennoo Pro (avis des familles, agenda des réservations, photos des prestataires ; le carnet, les comptes prestataires, l'annuaire et les demandes de devis existent déjà).

---

## 10. Décisions prises

| Date | Décision | Raison |
| --- | --- | --- |
| 27/10/2026 | NioFar devient **Bennoo** | Nouveau nom du produit |
| 29/10/2026 | Connexion **par email** d'abord ; téléphone, Google, Apple plus tard | Simplicité ; les SMS sont payants |
| 29/10/2026 | Un simple membre ne voit que **les totaux** ; contributions **anonymes** possibles | Confidentialité au sein des familles |
| 29/10/2026 | **Aucun paiement** dans l'application en V1 : le membre déclare, le trésorier confirme | Bennoo ne détient jamais d'argent |
| 29/10/2026 | **Firebase** plutôt que Supabase pour la V1 | Pas de serveur à gérer, gratuit au départ, déjà utilisé pour Lumen et Yond |
| 30/10/2026 | Application **statique** (index.html + css + js), comme Lumen et Yond | Simple à lire, à modifier et à mettre en ligne |
| 30/10/2026 | Firestore **édition Standard**, région Europe | Gratuit au départ ; règles et index prévus pour cette édition |
| 30/10/2026 | Ajout de la **connexion avec Google** | Demandée par le porteur du projet ; gratuite, email déjà vérifié par Google |
| 06/11/2026 | **Traduction à l'affichage** (dictionnaire clé = texte français) plutôt que remplacer chaque texte du code par une clé | Aucune réécriture des écrans ; repli automatique en français. Limite : un texte saisi par un utilisateur identique à un texte de l'interface (ex. une tâche « Réserver la salle ») s'affiche traduit. Alternative écartée pour l'instant : clés `t("tasks.title")` partout (plus propre, mais ~1 200 textes à toucher) |
| 06/11/2026 | Langue gardée **sur l'appareil** (localStorage), pas dans le profil | Pas de changement des règles Firestore ; limite : à refaire sur chaque appareil |

---

## 11. Limites connues

- **Wolof en bêta** : environ la moitié des textes (navigation, boutons, statuts, titres) ; les aides longues, messages d'erreur détaillés et pages légales restent en français. Traductions faites sans locuteur natif : **à relire** avant ouverture au public. Les pages légales anglaises sont une traduction ; la version française fait foi.
- **Sans Cloud Functions** (offre gratuite), les totaux visibles des simples membres sont recalculés quand
  l'organisateur ou le trésorier ouvre l'aperçu, le budget ou les invités : ils peuvent avoir un peu de
  retard (la date de mise à jour est affichée).
- **Trésorier obligatoire pour confirmer** : l'organisateur ne confirme pas les contributions (décision
  sur l'anonymat). Il faut désigner un trésorier dans l'onglet Participants.
- **Justificatifs de dépenses, photos personnelles (profil, couverture, album), rappels automatiques** : prévus
  plus tard (stockage de fichiers = forfait Blaze).
- **Photos d'illustration** : banque Unsplash, chargées depuis images.unsplash.com ; si le site n'est pas
  joignable, un dégradé violet s'affiche à la place.
- **Comités** : simple regroupement de participants (nom + membres) ; pas encore de tâches par comité.
- **Photos** : le stockage de fichiers Firebase exige le forfait Blaze (carte bancaire) depuis février 2026.
- **Illustrations** : les maquettes utilisent des photos de familles ; l'application utilise pour
  l'instant des dégradés, le logo et des emojis. Des photos haute définition libres de droits peuvent
  être ajoutées dans `images/`.
- **Suppression de compte** : Plus → Supprimer mon compte. Bloquée tant que la personne est propriétaire d'une famille avec d'autres membres (la transmettre d'abord) ou seule organisatrice d'un événement à plusieurs (nommer un autre organisateur). Une contribution confirmée reste dans les comptes du trésorier, sans lien avec le compte ; le nom devient « Compte supprimé » là où la ligne doit rester.
- **Pages légales** : textes de travail avec des mentions à compléter (éditeur, contact, droit applicable), à faire valider.
- **Téléphone des membres** : le téléphone reste privé ; les boutons « Appeler » et « Message » des
  maquettes demanderont l'accord explicite de chaque membre pour partager son numéro.
- **Conditions d'utilisation** : texte provisoire de la phase de test, à valider juridiquement.
- **Données personnelles** : obligations auprès de la CDP (Sénégal, loi 2008-12) et RGPD à faire valider.

---

## 12. Maquettes et suivi

- Maquettes : dossier [`maquettes/`](maquettes/) (écrans principaux, 6 planches thématiques,
  écrans complémentaires NioFar) et son [README](maquettes/README.md).
- Suivi des tâches : tableau Trello « BENNOO 💜 — Développement & Roadmap ».
