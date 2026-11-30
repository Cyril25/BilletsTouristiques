# Demande #93 — Repasser une collecte payée en « Pré collecte » crée de faux avoirs

- **Épic :** Corrections et évolutions (complexité **M**)
- **Demande :** #93 de la table `demandes` de production — Cyril, 2026-11-30, priorité *haute*.
  Liée à #44 (avoirs et compléments après un changement de prix) et #92 (scinder une collecte payée).
- **Statut :** en cours (dev)
- **Version en clair :** [demande-93-retour-precollecte-faux-avoirs-en-clair.md](demande-93-retour-precollecte-faux-avoirs-en-clair.md)

## Contexte (demande)

> Sur EEGW 2026-2, la collecte a été repassée de « Collecte » à « Pré collecte » puis remise en
> « Collecte », trois fois les 24 et 25/11. Repasser en pré-collecte vide le prix : la base crée alors
> un avoir « Baisse du prix » et une notification « Un avoir de … vous est dû » pour chaque membre qui
> a payé. Remettre le prix ne les annule pas (la base y voit une première mise à prix). Résultat :
> 10 faux avoirs (53,90 €) affichés au collecteur en « Vous devez », et un membre qui croyait qu'on lui
> devait 23,10 €. Corrigé à la main le 30/11.
>
> Demande : bloquer ce retour en pré-collecte quand des inscrits ont payé, ou ne plus vider le prix.

## Constat

**Le mécanisme, relu dans le code et la base le 30/11 :**

1. Fenêtre « Modifier » d'une collecte (`admin-billet.html`) : choisir « Pré collecte » appelle
   `toggleCollectePrixFields()`, qui **vide** les champs prix (`prixEl.value = ''`) — on ne saisit
   pas de prix en pré-collecte. `modifierCollecte()` envoie alors `categorie='Pré collecte'`,
   `prix=null`.
2. Rien ne refuse ce retour en arrière, même avec des paiements.
3. `creer_dettes_changement_prix()` (#44, `AFTER UPDATE OF prix, prix_variante`) compare les prix
   effectifs `COALESCE(prix, 0)` : 3,85 → 0 = « Baisse du prix » pour chaque inscription déclarée ou
   confirmée, avec sa notification privée.
4. Au retour en Collecte, 0 → 3,85 tombe dans la règle « première mise à prix »
   (`v_prix_avant = 0 AND v_pv_avant = 0 → RETURN`) : **aucune ligne ne compense**.

Sur EEGW : trois allers-retours (24/11 21:28 et 21:32, 25/11 15:56) → 10 avoirs (dettes 24 à 33),
53,90 €, et 10 notifications, dont 6 lues. Réparé le 30/11 par script, joué par Cyril
(`scripts/reparation-2026-11-30-dores-laura-ncy-*.sql`, non versionnés), dans la même opération que
la mise des dorés en pré-collecte.

**Terrain au 30/11 :** aucune collecte en « Pré collecte » n'a d'inscription payée. Trois collectes
terminées et payées n'ont pas de prix (anciennes, reprises de la bascule #16) : non concernées, la
règle ne vise que le passage d'un prix à vide.

## Décision

Des deux pistes de la demande, **le blocage** : une pré-collecte qui contient des paiements n'a pas
de sens (le site n'y affiche ni prix ni paiement), et garder le prix laisserait la collecte dans cet
état incohérent. Le bon chemin pour « mettre une version en attente » sur une collecte déjà payée
est la scission (#92).

`creer_dettes_changement_prix()` n'est pas modifiée : elle fait ce que #44 a décidé pour un vrai
changement de prix. C'est l'état d'entrée (une collecte payée sans prix) qui ne doit plus pouvoir
exister.

## Proposition

### Base

Un déclencheur `BEFORE UPDATE OF categorie, prix, prix_variante ON collectes`,
`check_collecte_retour_precollecte_paye()`, qui refuse, **dès qu'au moins une inscription de la
collecte a un paiement déclaré ou confirmé** :

- **R1** — de faire passer la collecte en « Pré collecte » depuis un autre statut ;
- **R2** — d'effacer le prix d'une version ouverte : `prix` qui devient nul quand le périmètre n'est
  pas `variante` ; prix effectif des variantes (`COALESCE(prix_variante, prix)`) qui devient nul quand
  le périmètre n'est pas `normal`. Vider `prix_variante` seul reste permis : le doré reprend le prix
  normal, et c'est un vrai changement de prix, que #44 traite.

Messages (affichés tels quels par l'écran) :
- R1 : « Impossible de repasser « Collecte initiale » en pré-collecte : 9 inscrit(s) ont déjà payé. »
  suivi, sur une collecte « les deux versions », de « Pour mettre une version en attente, utilisez
  « Scinder ». » ;
- R2 : « Impossible d'effacer le prix de « … » : 9 inscrit(s) ont déjà payé. »

Vaut pour **tous les chemins** : fenêtre « Modifier », pastilles de statut de la liste, API, éditeur
SQL. Pas d'exception quand le jeton est absent (contrairement aux contrôles d'accès) : c'est une règle
de cohérence des données, pas de droits. Une réparation qui en aurait vraiment besoin désactive le
déclencheur dans sa propre transaction.

Ne se déclenche pas sur `UPDATE … SET scope` (#89, #92) ni sur la création d'une collecte.

### Écran (`admin.js`, `admin-billet.html`)

- `chargerCompteursInscriptionsBillet()` compte aussi, par collecte, les inscriptions payées (`payes`).
- `editerCollecte()` : si la collecte a des inscriptions payées et n'est pas déjà en pré-collecte,
  l'option « Pré collecte » du statut est **désactivée**, avec une ligne d'explication sous le champ
  (`#collecte-categorie-paye-hint`), qui renvoie à « Scinder » sur une collecte « les deux
  versions ». `sortirEditionCollecte()` la réactive.
- `modifierCollecte()` affiche le motif renvoyé par la base au lieu de « Erreur lors de la
  modification ».
- Les pastilles de statut de la liste affichaient déjà `'Erreur : ' + error.message` : rien à faire.

## Critères d'acceptation

1. Collecte « Collecte » avec au moins un paiement déclaré ou confirmé : le passage en « Pré
   collecte » est refusé, par l'écran comme par l'API ou l'éditeur SQL ; aucun avoir, aucune
   notification n'est créé.
2. Même collecte : effacer le prix (périmètre normal ou les deux) est refusé ; vider le seul prix
   variante est accepté et traité par #44 comme un changement de prix.
3. Collecte sans aucun paiement : retour en pré-collecte et effacement du prix restent possibles.
4. Changer le nom, les dates, le collecteur, le plafond d'une collecte payée : inchangé.
5. Fenêtre « Modifier » d'une collecte payée : « Pré collecte » grisé et expliqué ; la fenêtre d'une
   collecte non payée n'est pas touchée ; après fermeture, l'option est de nouveau active.
6. La scission (#89/#92) et la création d'une collecte en pré-collecte fonctionnent comme avant.

## Base (scripts non versionnés, `scripts/`)

| Script | Rôle |
|---|---|
| `migration-demande-93-1-constat.sql` | lecture seule : fonction et déclencheur absents, aucune collecte en pré-collecte avec paiement |
| `migration-demande-93-2-migration.sql` | la fonction, le déclencheur |
| `migration-demande-93-3-controle.sql` | essai du refus sur une vraie collecte payée, annulé dans la foulée ; puis lecture du catalogue |
| `migration-demande-93-9-retour-arriere.sql` | suppression du déclencheur et de la fonction |

## Réalisation

*(à compléter)*
