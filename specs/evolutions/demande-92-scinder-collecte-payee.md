# Demande #92 — Scinder une collecte même quand des inscrits ont déjà payé

- **Épic :** Corrections et évolutions (complexité **M**)
- **Demande :** #92 de la table `demandes` de production — Cyril, 2026-11-30, priorité *normale*.
  Étend #89 (scinder une collecte « les deux versions ») avec le mécanisme d'avoir de #44. Liée à #93.
- **Statut :** à tester — site en ligne et base mise en service le 2026-11-30
- **Version en clair :** [demande-92-scinder-collecte-payee-en-clair.md](demande-92-scinder-collecte-payee-en-clair.md)

## Contexte (demande)

> Le 30/11, EEGW 2026-2, EEHL 2026-1 et EEHP 2026-1 (Laura NCY) avaient été ouverts en collecte « les
> deux versions » alors qu'on ne sait pas si le doré existe. Le bouton « Scinder » (#89) était refusé
> parce que des membres avaient déjà payé (règle du 21/10 : scission seulement sans paiement). Réparé à
> la main le 30/11 : les dorés sont partis dans une pré-collecte « Collecte Dorés », et chaque doré déjà
> payé a donné un avoir (le collecteur doit la somme au membre, remboursée ou déduite plus tard).
>
> Demande : que « Scinder » fasse ça tout seul au lieu de refuser — la version détachée part sans
> paiement dans la nouvelle collecte, et un avoir est créé pour ce qui avait été payé pour elle.

## Constat

- `scinder_collecte()` (#89, en production depuis le 22/10) refuse dès qu'une inscription a
  `statut_paiement <> 'non_paye'`, ou un envoi, des frais de port réglés, une enveloppe, une livraison
  commencée, une ligne `dettes`. Le bouton « Scinder » (`collecteScindable()`) n'apparaît que si
  `chargerCompteursInscriptionsBillet()` ne compte aucune de ces inscriptions.
- **Au 30/11 : 78 collectes « les deux versions » en cours, dont 12 avec des paiements** (10 de ces
  12 sans prix variante : le doré y est facturé au prix normal).
- La réparation du 30/11 (`scripts/reparation-2026-11-30-dores-laura-ncy-*.sql`, jouée par Cyril,
  vérifiée) a fait exactement ce que la demande décrit, sur 3 collectes : 13 dorés déplacés non payés,
  7 avoirs de 3,85 €, une notification par membre concerné. C'est le modèle de cette spec.

## Décisions

- **D1 — Le paiement reste où il est.** L'inscription d'origine garde son statut de paiement (elle
  garde la version qui reste). L'inscription créée dans la nouvelle collecte est **non payée**.
- **D2 — Un avoir par inscription payée qui avait des billets de la version détachée.** Inscription
  `declare` ou `confirme`, `nb_normaux` (ou `nb_variantes`) > 0 pour la version détachée :
  - montant = − quantité × prix effectif de cette version **dans la collecte d'origine** : `prix` pour
    les normaux, `COALESCE(prix_variante, prix)` pour les variantes (la règle de `prixDepuisCollecte()`
    et de #44) ;
  - au nom du **collecteur de la collecte d'origine** (c'est lui qui a encaissé), rattaché à la collecte
    et à l'inscription d'origine ;
  - `motif = 'scission_collecte'`, libellé « Dorés passés dans « Collecte Dorés » — EEGW 2026-2 … »
    (« normaux », « dorés », « anniv » ou « variantes » selon le billet, comme `varianteLabelShort()`) ;
  - `prix_avant` = le prix effectif (trace), `prix_apres` nul : la fiche du membre n'affiche une ligne
    « Prix passé de … à … » que si les deux sont remplis, ce qui serait faux ici.
  Il se solde comme tout avoir de #44 : « remboursé » ou « déduit » par le collecteur.
- **D3 — Prévenir les membres qui ont un avoir, eux seulement.** C'est de l'argent : même règle que
  #44 (R6), notification privée `type='solde'`, au vouvoiement comme celles de #44. Les autres inscrits
  ne sont toujours pas prévenus (#89, Q3 : « c'est juste une collecte qui est scindée »).
- **D4 — Les autres garde-fous de #89 restent** : enveloppe, envoi, frais de port réglés, livraison
  commencée, et **toute ligne `dettes` existante** sur une inscription de la collecte (complément ou
  avoir) — le montant payé n'y vaut plus simplement « quantité × prix », l'avoir serait faux. Plus :
  collecte terminée, périmètre autre que « les deux ».
- **D5 — Paiement déclaré mais pas encore confirmé** : l'avoir est créé aussi. Si le collecteur refuse
  ensuite la déclaration, `annuler_dettes_paiement_annule()` (#44) supprime l'avoir non soldé :
  cohérent, rien n'avait été payé.
- **D6 — Inscription payée qui n'avait que la version détachée** : elle reste dans la collecte
  d'origine, à 0 billet, parce qu'elle porte le paiement et l'avoir. Seules les inscriptions **non
  payées** devenues vides sont supprimées (comme dans #89).
- **D7 — Collecteur d'origine absent** alors qu'il y a un avoir à créer : refus (une ligne `dettes`
  exige un collecteur). N'arrive pas en pratique : on ne paie qu'une collecte ouverte, qui a un
  collecteur.

## Proposition

### Base — `scinder_collecte(p_collecte, p_version, p_nouvelle)`, remplacée

Identique à la version #89 (contrôle admin, transaction unique, nouvelle collecte, recopie des
quantités avec auteur et date, réglage `billets.audit_garder_auteur`, suppression des inscriptions
vides, changement de périmètre), sauf :

1. le garde-fou ne compte plus le paiement (D4) ; message : « Impossible de scinder « … » : N
   inscription(s) sont déjà en enveloppe, envoyées, ou ont un complément de prix ou un avoir en
   cours. » ;
2. **avant** de remettre à 0 les quantités d'origine, création des avoirs (D2) ;
3. une notification privée par membre ayant un avoir (D3) ;
4. la suppression des inscriptions vides se limite aux non payées (D6) ;
5. le compte rendu ajoute `avoirs_crees` et `montant_avoirs`.

### Écran (`admin.js`)

- `chargerCompteursInscriptionsBillet()` : `bloquantes` ne compte plus le paiement ; nouveaux
  compteurs par collecte : `payes`, et pour chaque version les quantités payées
  (`payesNormaux`, `payesVariantes`) et le nombre d'inscriptions concernées.
- `collecteScindable()` : inchangée (elle lit `bloquantes`) — le bouton apparaît donc aussi sur une
  collecte payée.
- Bandeau de la fenêtre de scission (`majInfoScission()`) et question à la création
  (`proposerScission()`) : une phrase de plus quand des billets de la version détachée sont payés —
  « 3 inscrits avaient déjà payé leurs dorés : un avoir de 11,55 € en tout sera créé à leur nom, que
  Laura NCY remboursera ou déduira. Ils seront prévenus. » (montant calculé avec le prix de la
  collecte, comme la base).
- Message de succès : ajoute le nombre d'avoirs et leur montant.
- `proposerScission()` : la phrase « ne peut pas être scindée : N inscription(s) ont déjà un
  paiement… » devient « … sont déjà en enveloppe, envoyées… ». Les lignes `dettes` ne sont pas
  comptées par l'écran : la base refuse avec son message (comme #89).

## Critères d'acceptation

1. Collecte « les deux versions » en Collecte, avec paiements, sans enveloppe ni envoi ni ligne
   `dettes` : « Scinder » apparaît ; scinder les dorés crée la pré-collecte, recopie les dorés de
   chacun **non payés**, laisse les paiements des normaux intacts, crée un avoir par inscription payée
   qui avait des dorés (montant = dorés × prix effectif), et une notification à chacun de ces membres
   seulement.
2. Même chose en détachant les normaux (cas de Lapalisse avec paiements) : avoir = normaux × prix.
3. Sans aucun paiement : comportement de #89 inchangé (aucun avoir, aucune notification).
4. Refus, sans rien écrire : enveloppe, envoi, frais de port réglés, ligne `dettes` existante,
   collecte terminée, collecte d'une seule version.
5. Auteurs (`changed_by`) et dates d'inscription conservés ; pré-inscriptions restées pré-inscriptions.
6. Le statut et la date du billet ne bougent pas quand la nouvelle collecte a la même date de
   pré-collecte.
7. Un paiement déclaré puis refusé par le collecteur fait disparaître l'avoir correspondant.

## Base (scripts non versionnés, `scripts/`)

| Script | Rôle |
|---|---|
| `migration-demande-92-1-constat.sql` | lecture seule : `scinder_collecte` est bien la version #89 (empreinte), table `dettes` et réglage d'audit présents |
| `migration-demande-92-2-migration.sql` | la fonction remplacée |
| `migration-demande-92-3-controle.sql` | une scission avec paiement jouée sur une vraie collecte puis annulée ; puis lecture du catalogue |
| `migration-demande-92-9-retour-arriere.sql` | la version #89, à l'identique (même empreinte) |

## Réalisation

Développée le 2026-11-30, le jour de la demande, sur le feu vert de Cyril. Site : commit `343784c`,
cache `v330`. **Base mise en service par Cyril le 30/11** (constat : empreinte #89 reconnue, 12
collectes payées scindables ; migration ; contrôle) : le contrôle a scindé pour de vrai les dorés de
XEGS 2026-5 (3 inscriptions recopiées, 1 avoir de 5,30 €, paiements intacts) puis tout annulé.
Vérifié par l'API ensuite : aucune collecte ni aucun avoir laissés.

### Site

- `admin.js` — `chargerCompteursInscriptionsBillet()` : `bloquantes` sans le paiement ; nouveaux
  compteurs `payes`, `payesNormaux`, `payesVariantes`, `nbPayesN`, `nbPayesV` ;
  `phraseAvoirsScission()` (nouvelle, même calcul que la base ; prévient que la base refusera s'il
  manque un prix ou un collecteur) dans `majInfoScission()` et `proposerScission()` ; motif de
  blocage de `proposerScission()` réécrit ; message de réussite de `scinderCollecte()` avec les avoirs.
- `sw.js` — cache `v330`.

### Base

`scinder_collecte()` remplacée (`scripts/migration-demande-92-2-migration.sql`, non versionné) :
garde-fou sans le paiement, avoirs et notifications avant la remise à zéro des quantités,
suppression des seules inscriptions vidées **non payées**, compte rendu `avoirs_crees` /
`montant_avoirs`. Retour arrière (`-92-9-`) = la version #89 recopiée à l'identique (empreinte
`8ca45aaf4bfdbef9771b1a40e3400e2d` vérifiée sur le banc).

### Vérification

- `scripts/banc-62/banc-92-93/test.sh` (voir #93 pour le montage) : refus d'avant #92 sur EEHL
  (le cas du 30/11) ; constat PRET puis DEJA FAIT ; migration rejouable ; un membre refusé ;
  **dorés d'EEHL payés** (4 recopiés non payés, auteurs et pré-inscriptions conservés, 2 avoirs de
  3,85 € au nom de Laura NCY, libellé « Dorés passés dans « Collecte Dorés » — EEHL 2026-1
  BUDMERICE », 2 notifications et pas une de plus, billet inchangé ; déclaration refusée ensuite →
  avoir supprimé) ; **normaux d'EEHP payés** vers une collecte ouverte à 4 € (7 avoirs, 30,80 €, au
  prix d'origine ; 5 inscriptions payées vidées gardées) ; sans paiement = #89 ; 7 refus sans effet
  (dettes existantes sur EEGW, enveloppe, envoi, frais de port, terminée, une seule version, sans
  collecteur) ; contrôle 3/3 ; retour arrière à l'empreinte #89 ; contre-épreuve. **48/48** avec #93.
- `scripts/banc-62/test-92-93-site.mjs` : bouton sur collecte payée, bandeaux normaux (15,40 €) et
  dorés (7,70 €), prix variante (9,00 €), question à la création, rien sans paiement, « Attention »
  sans prix ni collecteur, pas de bouton si envoyé, appel et message de réussite. **21/21** avec #93.
  `test-89-site.mjs` adapté (l'inscription bloquante est désormais un billet envoyé) : **25/25**.
- **Pas vérifié** : une vraie scission avec paiement en prod (la première dira si la lecture de
  l'avoir côté membre et collecteur est claire), vrai navigateur, téléphone.
