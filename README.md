# Events Café — Gestion d'événements

Application web pour gérer tes prestations événementielles (calendrier, stock en
temps réel) **et** un formulaire client séparé. Tout est synchronisé entre toi,
ton frère et le formulaire grâce à **Firebase** (gratuit, temps réel).

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Le tableau de bord (toi + ton frère) : calendrier, événements **par commande (organisateur → ses clients)**, stock, livraisons, devis |
| `formulaire.html` | **Le** formulaire de commande à envoyer aux clients (FR/EN) : multi-clients, catalogue, prix, réassort |
| `firebase-config.js` | Tes clés Firebase (à remplir **une seule fois**) |
| `firebase-rules.json` | Les règles de sécurité de la base (à publier dans Firebase) |
| `GUIDE_INSTALLATION.md` | **Commence ici** : le pas-à-pas complet |

## 🆕 Formulaire de commande unique (multi-clients)

`formulaire.html` remplace l'ancien formulaire **et** l'ancienne réservation. Il est pensé
pour les traiteurs / organisateurs qui commandent pour **plusieurs clients** sur un salon :

1. L'organisateur renseigne sa société, son téléphone et son e-mail (SIRET/TVA et adresse de
   facturation facultatifs) puis l'événement (ponctuel ou mensuel).
2. Il ajoute ses **clients un par un** : entreprise, stand, emplacement, contact sur place,
   produits, réassort éventuel (nombre, date, quantités, suppléments) → **Valider ce client**
   → **Ajouter un client**.
3. Chaque client devient **une fiche** dans le dashboard, reliée aux autres par un numéro de
   commande. Onglet **Événements → « Par commande »** : l'organisateur et tous ses clients,
   avec le matériel de chacun, le total estimé et le statut de toute la commande.

Le formulaire **n'affiche aucun prix** (tout est « Sur devis ») : les tarifs dépendent de chaque client.
Le catalogue est le tableau `ITEMS` de `formulaire.html`.
### Devis / facture d'une commande
Dans **Événements → Par commande**, le bouton **Devis / Facture** ouvre un éditeur : lignes par client
(désignation, quantité, prix modifiables), lignes générales (installation, remise…), remise globale,
livraison, TVA, remarque. Les prix partent du tarif du client enregistré (Clients & Tarifs), sinon du tarif
de base, sinon des tarifs de référence (`REF_PRICES` dans `index.html`). **PDF / Imprimer** génère le document
(pas de numéro de devis ni de signature ; numéro facultatif pour une facture), **Ouvrir l'e-mail** prépare le
message, **Marquer envoyé** met la commande à jour. Tout est enregistré sur la commande.

### Devis & factures (système unique)
Un seul éditeur pour **toutes** les commandes : celles reçues du formulaire (un devis pour tout l'organisateur,
même avec 10 stands) comme les événements créés dans le dashboard. Ouvrir via **Événements** (bouton Devis),
la fiche d'un événement, l'onglet **Devis & Factures**, ou le panneau « À faire ».
- Prix proposés : profil du client (Clients & Tarifs) > tarif de base > tarifs de référence (`REF_PRICES`). Tout est modifiable ligne par ligne ;
  on peut ajouter des produits du catalogue, des lignes libres, une remise, la livraison, un acompte.
- Aperçu en direct, 3 jeux de couleurs, conditions à cocher, **PDF** aux couleurs EauService Events (sans numéro de devis ni signature).
- **Aucun envoi depuis le dashboard** : on télécharge le PDF et on l'envoie à la main.
- Paramètres (entreprise, SIRET, TVA, IBAN, mentions légales) : bouton ⚙️ de l'onglet Devis & Factures, synchronisés avec Firebase (`config/quote`).
- L'onglet Devis & Factures suit tout : à préparer, devis en cours, à facturer, impayés (avec message de relance à copier), encaissé du mois, export CSV.

### Tableau de bord
Indicateurs cliquables, panneau **À faire** (retards, livraisons du jour, devis à préparer, locations terminées, factures, impayés,
**alertes de stock par date** sur 60 jours) et **recherche globale** (Ctrl/Cmd+K ou bouton 🔍).

### Accusé de réception au client
Désactivé pour l'instant : dans `formulaire.html`, `SEND_CLIENT_ACK=false`. Passer à `true` pour le réactiver.

### Suivi des commandes (onglet Événements)
Six statuts, dans cet ordre : **Devis à envoyer → À livrer → Livré → À facturer → Non payé → Payé**.
Le haut de l'onglet affiche une tuile par statut avec le nombre de commandes (un clic filtre). La vue
« En cours » classe les commandes par étape, la vue d'une étape les classe par échéance (en retard,
aujourd'hui, demain…). Chaque commande a un bouton **étape suivante**, et on peut en cocher plusieurs pour
changer leur statut d'un coup. Il n'y a plus d'onglet Livraisons (ni livreurs, ni bons, ni carte).
Les anciens statuts « Devis envoyé » et « Confirmé » sont lus comme « À livrer ».

Le système « Réappro / Créneaux » (carte, créneaux horaires) a été supprimé : le réassort se
demande désormais directement dans le formulaire, client par client.

> 🔧 Les blocs `reservations` et `slots` de `firebase-rules.json` ont été retirés : tu peux
> republier les règles (facultatif, ils ne sont plus utilisés).

> 📧 **Accusé de réception client (email propre)** : le client reçoit son propre
> accusé via un **modèle EmailJS dédié**. Crée un 2ᵉ modèle sur EmailJS (To = `{{to_email}}`,
> Subject = `{{subject}}`, Contenu = uniquement `{{message}}`) puis colle son ID dans
> `templateClient` (fichier `firebase-config.js`, recette complète en commentaire). Ainsi
> **le client reçoit uniquement son accusé** et **toi uniquement la demande**.

## Comment ça marche

1. Un client remplit `formulaire.html` → sa demande arrive **automatiquement** dans
   ton tableau de bord (statut « Devis à envoyer »).
2. Toi et ton frère ouvrez la **même URL** (`index.html`) : toute modification
   (statut, matériel, nouvel événement) est visible **en temps réel** des deux côtés.
3. Le **stock** se recalcule tout seul : le matériel des événements non « rendus »
   est compté comme loué, donc indisponible.

## Mise en route rapide

1. Crée un projet **Firebase** gratuit + active **Realtime Database** (5 min).
2. Colle tes clés dans `firebase-config.js`.
3. Mets le dossier en ligne (GitHub Pages — déjà prêt ici, ou Netlify Drop).
4. Partage l'URL `…/` (tableau de bord) avec ton frère et `…/formulaire.html`
   avec tes clients.

Tout est détaillé dans **GUIDE_INSTALLATION.md**.

> Sans Firebase configuré, l'app fonctionne en « mode local / démo » pour que tu
> puisses voir le rendu — mais les données ne sont alors pas partagées.

## Pourquoi Firebase et pas Google Sheets ?

L'API Google Sheets nécessite une configuration payante/complexe pour l'écriture.
Firebase Realtime Database est **gratuit** (jusqu'à ~100 connexions simultanées et
1 Go), **instantané**, et parfait pour un usage à deux + formulaire client.


## 📱 Sur téléphone

L'app est responsive et **installable** (icône sur l'écran d'accueil, plein écran).
Voir le guide dédié : **GUIDE_TELEPHONE.md**.
- iPhone (Safari) : Partager → « Sur l'écran d'accueil »
- Android (Chrome) : menu ⋮ → « Installer l'application »

Toi et ton frère pouvez l'installer chacun : les données restent synchronisées en
temps réel via Firebase.
