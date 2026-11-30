# Épic — Corrections et évolutions

Épic « fourre-tout » qui regroupe les corrections et petites/moyennes évolutions
issues des **demandes d'amélioration** (table `demandes`, écran `admin-demandes.html`),
par opposition aux gros chantiers structurants qui ont leur propre épic/PRD.

## But

Avant de développer une demande passée en **Prêt à dev**, on rédige ici une courte
spec (contexte, analyse/décisions, critères d'acceptation). Une fois développée, on
complète la section **Réalisation** (fichiers touchés + commit). Ça permet de :

- ne pas partir en dev sans avoir un minimum analysé la demande ;
- garder la trace de ce qui a été **spécifié** et **fait**, et de faire le lien
  demande ↔ spec ↔ commit si on doit corriger plus tard.

## Convention

- Un fichier par demande : `demande-<id>-<slug>.md`.
- Le numéro de demande fait le lien avec la table `demandes` (et l'écran admin-demandes).
- Après dev, la demande passe en `a_tester` (voir la convention de traitement des demandes).

## Demandes de complexité « L »

Les demandes estimées **L** sont de gros chantiers : elles ne se traitent jamais « au fil de l'eau »
avec les S/M, et **on n'attaque pas le dev directement**. Le parcours (Prêt à analyser → Analyse à
valider → Prêt à dev, depuis #59) et la spec en deux documents sont décrits dans
[CONVENTION-DEMANDES.md](CONVENTION-DEMANDES.md), § « Les demandes de complexité L » : c'est lui qui
fait foi. Ce paragraphe disait auparavant de passer la demande en `en_cours` pendant l'analyse, ce
qui n'est plus vrai.

## Demandes rattachées

| Demande | Titre | Complexité | Statut | Spec | Commit |
|---|---|---|---|---|---|
| [#5](demande-5-signalement-erreur-billet.md) | Signaler une erreur sur un billet + boîte aux lettres admin | L → M | À tester | ✅ | — |
| [#16](demande-16-refonte-collectes.md) | Refonte collectes : découplage billet ↔ collecte (epic 13 v2) | L | **Terminée** (prod 2026-09-06) | ✅ | merge `prepa-bascule-prod-16` (69 commits) |
| [#44 (prod)](demande-44-solde-membre-collecteur.md) | Solde membre ↔ collecteur après un changement de prix | L | **En cours** — analyse, 3 questions ouvertes | ✅ | — |
| [#22](demande-22-tableau-doubles-recherches.md) | Doubles, ventes et echanges entre membres (3 lots) | L | **Analyse à valider** — reprise le 11/09 ; le 14/09, ses annonces s'appuieront sur la mise en vente de #1 ; le 30/09, d'abord entre admins ; le 08/10, derniers points tranchés — validable ([cadrage commun](demande-22-et-1-cadrage-doubles-et-vente.md)) | ✅ | — |
| [#1](demande-1-vente-du-rab.md) | Vente du rab / numéros spéciaux (collecteur) ([en clair](demande-1-vente-du-rab-en-clair.md)) | L | **Analyse à valider** — reprise le 14/09 d'après Jean-Philippe : le rab mis en vente, attribution directe et ordre des travaux tranchés par Cyril — validable ([cadrage commun](demande-22-et-1-cadrage-doubles-et-vente.md)) | ✅ | — |
| [#63](demande-63-carte-membres-stats.md) | Carte des membres sur la page Statistiques ([en clair](demande-63-carte-membres-stats-en-clair.md)) | M | À tester — **migration + rattrapage à jouer d'abord** | ✅ | `8572c0b` |
| [#2](demande-2-drapeau-filtre-pays-membres.md) | Drapeau + filtre/compteur par pays (Gestion Membres) | M | À tester | ✅ | `7592acc` |
| [#3](demande-3-bouton-facebook-carte-billet.md) | Bouton Facebook sur la carte billet (admin) | S | À tester | ✅ | `7592acc` |
| [#4](demande-4-somme-due-menu.md) | Somme due dans la barre de menu (membre) | M | À tester | ✅ | `7592acc` |
| [#7](demande-7-export-csv-nom-totaux.md) | Export CSV : nom de fichier (amorce/millésime) + ligne totaux | S | À tester | ✅ | `00ba372` |
| [#8](demande-8-recap-amorce-millesime.md) | Amorce + millésime dans le récap individuel | S | À tester | ✅ | `00ba372` |
| [#9](demande-9-preference-terminaisons.md) | Préférence profil « terminaisons souhaitées » | M | À tester | ✅ | `00ba372` |
| [#10](demande-10-paiements-declares-en-tete.md) | Paiements déclarés en tête (Vérification paiement) | S | À tester | ✅ | `25ddee1` |
| [#11](demande-11-historique-paiements-valides.md) | Historique des paiements validés (date de validation) | M | À tester | ✅ | `25ddee1` |
| [#12](demande-12-bug-date-precollecte.md) | Bug : date pré-collecte en sortant de « Masqué » | S | À tester | ✅ | `25ddee1` |
| [#14](demande-14-archivage-collectes-reparties.md) | Archiver les collectes réparties (section repliable) | M | À tester | ✅ | `5572556` |
| [#15](demande-15-ordre-cheque-contacts.md) | Champ « Ordre du chèque » dans mes contacts | S | À tester | ✅ | `5572556` |
| [#19](demande-19-selection-multiple-envois-recus.md) | Sélection multiple + choix statut distribué/reçu (historique envois) | S | À tester | ✅ | `9d4786e`, `d6dbf0b` |
| [#20](demande-20-annuler-paiement-confirme.md) | Annuler un paiement confirmé (+ refus déclaration existant) | S | À tester | ✅ | `f4b5cce` |
| [#23](demande-23-mode-vacances-profil.md) | Mode « vacances / absent » sur le profil + badge collecteur | M | À tester | ✅ | `e4dde41` |
| [#24](demande-24-collecte-nb-max.md) | Plafond de billets sur une collecte (initiale comprise) | M → S | À tester (repris le 2026-09-06) | ✅ | `87156d1` + `e27c519` |
| [#25](demande-25-envoi-mode-adresse-prix-auto.md) | Mode d'envoi selon l'adresse + prix auto à l'expédition | M | À tester | ✅ | `eea5267` |
| [#26](demande-26-ecran-stats-admin.md) | Écran de statistiques (admin) | M | À tester | ✅ | `8660c38` |
| [#27](demande-27-vacances-date-fin.md) | Date de fin optionnelle sur le mode vacances | M | À tester | ✅ | `5613657` |
| [#28](demande-28-notifications-membres.md) | Notifications « nouveautés » pour tous les membres + page dédiée | M | À tester | ✅ | `f3a2710` |
| [#29](demande-29-tag-cible-notifications.md) | Badge de cible sur les cartes de nouveautés | S | À tester | ✅ | `0d92625` |
| [#30](demande-30-pagination-notifications.md) | Pagination de la page Nouveautés | S | À tester | ✅ | `5c1f1e1` |
| [#31](demande-31-export-exclure-billets-projet.md) | Export xlsx : exclure les billets « Jamais édité, projet » | S | À tester | ✅ | `49f18cd` |
| [#33](demande-33-notification-ciblee-membre.md) | Notification ciblée à un membre (par email) + suivi des demandes | S | À tester | ✅ | `a2cec3a` |
| [#36](demande-36-collecte-base-doublon-carte-admin.md) | Bug : collecte de base en double sur la carte admin (multi-collecte) | S | À tester | ✅ | `cae0736` |
| [#38](demande-38-modifier-collecte.md) | Modifier une collecte existante (page d'édition billet) | S | À tester | ✅ | `2ba34c5` |
| [#39](demande-39-filtre-collecteur-billets.md) | Bug : filtre collecteur vide sur billets.html | S | À tester | ✅ | `e3d1301` |
| [#40](demande-40-badge-statut-par-collecte.md) | Badge de statut cliquable par collecte + statut billet dérivé | M | À tester | ✅ | `0e6e5f4` |
| [#41](demande-41-page-billet-statut-modale.md) | Statut « hérité » à la création + édition collecte en modale | M | À tester | ✅ | `0e6e5f4` |
| [#43](demande-43-affichage-billets.md) | Cadrage affichage billets.html (unicité, surfaçage, multi-collecte) | L | À tester | ✅ | — |
| [#44](demande-44-affichage-billet-vs-collecte.md) | Dissocier billet / collecte(s) : 2 plans, accordéon multi-collecte, anti-double-inscription | L | À tester | ✅ | `be1a9b0`, `0a44038`, `606aa63` |
| [#45](demande-45-changement-statut-collecte-inline.md) | Changement de statut collecte : mini-formulaire inline cohérent (mono & multi) | M | À tester | ✅ | `ea284c7` |
| [#46](demande-46-message-prix-collecte-catalogue.md) | Bug : message prix / version / FDP absent sur les collectes « variante » + quantites/montants (mes-inscriptions, mes-collectes) | S → M | À tester | ✅ | `22257a0`, `b08331c` |
| [#47](demande-47-lisibilite-tag-precollecte-accordeon.md) | Bug : tag « Pré collecte » illisible dans l'accordéon « autres collectes » (+ couleur unifiée sur les 3 surfaces) | S | À tester | ✅ | `2377ee1`, `c060ce3` |
| [#48](demande-48-inscriptions-par-collecte.md) | Inscriptions par collecte côté admin + fin du rattachement au billet dans les vues collecteur | M | À tester | ✅ | `91055d1` |
| [#49](demande-49-audit-billet-vs-collecte.md) | Audit « billet vs collecte » : blacklist destructive, bénéficiaire, gardes de paiement, ouvert/fermé, formulaire rapide | M | À tester | ✅ | `5b21f3b` |
| [#40 (prod)](demande-40-valeur-enveloppe-assurance.md) | Valeur des billets de l'enveloppe, pour choisir l'assurance | S | À tester | ✅ | `e27c519` |
| [#34 (prod)](demande-34-ordre-fige-verification-paiement.md) | Ne pas re-trier la vérification paiement après une validation | S | À tester | ✅ | `e27c519` |
| [#36 (prod)](demande-36-entete-inscriptions-amorce-millesime.md) | Amorce + millésime-version + nom dans l'entête des inscriptions | S | À tester | ✅ | `e27c519` |
| [#37 (prod)](demande-37-numero-suivi-cliquable.md) | Numéro de suivi cliquable vers le suivi La Poste | S | À tester | ✅ | `e27c519` |
| [#38 (prod)](demande-38-liste-pays-drapeau.md) | Liste déroulante de pays + drapeau (profil et gestion des membres) | S | À tester | ✅ | `e27c519` |
| [#39 (prod)](demande-39-date-du-statut-carte-admin.md) | Date du statut courant sur la carte billet (admin) | S | À tester | ✅ | `e27c519` |
| [#41 (prod)](demande-41-pays-obligatoire-creation-billet.md) | Pays obligatoire à la création d'un billet | S | À tester | ✅ | `e27c519` |
| [#43 (prod)](demande-43-export-xlsx-billets-filtres.md) | Export Excel de la liste de billets affichée | S | À tester | ✅ | `e27c519` |
| [#32 (prod)](demande-32-tri-par-amorce.md) | Trier par amorce dans Mes collectes et Mes inscriptions | M | À tester | ✅ | `5b9c984` |
| [#35 (prod)](demande-35-heure-de-validation-paiement.md) | Heure de validation dans l'historique des paiements | S | À tester | ✅ | `b482cc0` |
| [#45 (prod)](demande-45-perimetre-frais-de-port-expedition.md) | Périmètre des versions dans le formulaire d'expédition (nb de billets / frais de port) | S | À tester | ✅ | `00c6ce6` |
| [#42 (prod)](demande-42-historique-paiements-chronologique.md) | Historique des paiements par date (absorbe #47) | M | À tester | ✅ | — |
| [#46 (prod)](demande-46-cloche-accroche-et-ancre.md) | Cloche : accroche tronquée + clic vers la page Nouveautés ancrée | S | À tester | ✅ | — |
| [#48 (prod)](demande-48-cloture-par-le-demandeur.md) | Seul le demandeur clôt sa demande | S | À tester | ✅ | — |
| [#49 (prod)](demande-49-qui-doit-tester.md) | Voir qui doit tester, sans survoler | S | À tester | ✅ | — |
| [#50](demande-50-icones-image-et-fiche-carte-billet.md) | Deux icônes sur la carte billet : l'image en modale, la fiche toujours accessible | S | À tester | ✅ | — |
| [#51](demande-51-ecran-composition-notifications.md) | Écran de composition des notifications (diffusion + envoi ciblé) | M | À tester — ⚠ **migration à jouer** pour l'envoi ciblé | ✅ | `5a6d966` + — |
| [#52 (prod)](demande-52-modale-contact-mobile.md) | Bug mobile : le bas de la modale « Nouveau contact » inatteignable | S | À tester | ✅ | `7e1668e` |
| [#53 (prod)](demande-53-menu-mobile-contraste.md) | Menu sur téléphone : titres invisibles (1,0:1) et hiérarchie illisible | M | À tester | ✅ | `8d4899b` |
| [#54 (prod)](demande-54-mode-sombre.md) | Mode sombre / mode clair (4 étapes) | ~~L~~ → M | À tester | ✅ | `68b9394` → `1ffb71f` |
| [#55 (prod)](demande-55-menu-violet-fonce-et-traits.md) | Le violet foncé ne voulait plus dire « titre de rubrique » (retour sur #53) | S | À tester | ✅ | `3fa09cb` |
| [#56 (prod)](demande-56-menu-mobile-repliable.md) | Sous-menus repliables sur téléphone | M | À tester | ✅ | `3fa09cb` |
| [#58 (prod)](demande-58-fiche-demande-documents-et-commentaires.md) | Fiche demande pleine page : documents de spec lisibles et commentables par les admins | M | À tester (migration jouée le 2026-09-10) | ✅ | `eb4d8fa` |
| [#59 (prod)](demande-59-flux-analyse-et-validation-spec.md) | Flux d'analyse des demandes L et validation de spec par un admin | M | À tester (migration jouée le 2026-09-10) | ✅ | `def28c1` |
| [#60 (prod)](demande-60-spec-en-clair-et-technique.md) | Une spec en deux registres : « en clair » et « technique » | M | À tester | ✅ | — |
| [#61 (prod)](demande-61-journal-replie-en-bas.md) | Le journal de traitement descend et se replie | S | À tester | ✅ | — |
| [#62 (prod)](demande-62-migration-email-membre.md) | Migrer un membre vers une nouvelle adresse email ([en clair](demande-62-migration-email-membre-en-clair.md)) | L | À tester — étapes 0 et 1 **en production** le 17/09 (contrôles 8/8 et 20/20 ; site de l'étape 0 : `333b89b`) ; étapes 0 à 2 **en production** ; **les 6 étapes sont faites** (20/09) : numéros en base, règles d'accès, les 12 écrans, adresses recopiées retirées, et l'écran « Changer l'adresse / Désactiver / Réactiver » | ✅ | `ed4cb0a` |
| [#64 (prod)](demande-64-garde-fou-jwt-enveloppes.md) | Garde-fou « hors du site » sur le trigger des enveloppes (débloque la maintenance, **pas** le renommage de #62 depuis l'écran) | S | À tester (migration jouée le 2026-09-11) | ✅ | `dac0c8b` |
| [#65 (prod)](demande-65-copie-billet-pays.md) | La copie d'un billet perd son pays, puis son département ([en clair](demande-65-copie-billet-pays-en-clair.md)) | S | À tester | ✅ | `1046fc9` |
| [#66 (prod)](demande-66-verification-billets-import.md) | Fiabiliser les versions des billets : import d'un fichier externe et écran de vérification ([en clair](demande-66-verification-billets-import-en-clair.md)) | L | À tester — écran « Qualité des billets » avec #69, migration jouée le 15/09 (contrôle 13/13) | ✅ | `186492a` + `d0e941d` |
| [#68 (prod)](demande-68-tour-analyse-a-valider.md) | Gestion des demandes : savoir qui doit agir sur une analyse à valider ([en clair](demande-68-tour-analyse-a-valider-en-clair.md)) | S | À tester — complément après tests (étiquette par personne) | ✅ | `7166263`, `1099d79` |
| [#69 (prod)](demande-69-incoherences-billets.md) | L'écran « Incohérences des billets » : un catalogue de contrôles et un lien vers chaque fiche ([en clair](demande-69-incoherences-billets-en-clair.md)) | L | À tester — écran « Qualité des billets » avec #66, migration jouée le 15/09 (7 176 constats) | ✅ | `d0e941d` |
| [#67 (prod)](demande-67-fichiers-joints-demande.md) | Joindre des fichiers de données à une demande ([en clair](demande-67-fichiers-joints-demande-en-clair.md)) | L | À tester — pas de pièce jointe : le chemin du fichier est écrit dans la demande ; règle ajoutée à la convention | ✅ | `72bd23d` |
| [#70 (prod)](demande-70-billet-dans-modale-collecte.md) | La fenêtre d'une collecte rappelle de quel billet il s'agit ([en clair](demande-70-billet-dans-modale-collecte-en-clair.md)) | S | À tester | ✅ | `f66242a` |
| [#71 (prod)](demande-71-chiffres-onglets-mes-collectes.md) | Les chiffres des onglets de « Mes collectes » dès l'arrivée ([en clair](demande-71-chiffres-onglets-mes-collectes-en-clair.md)) | M | À tester | ✅ | `a774077` |
| [#72 (prod)](demande-72-veille-comptes-inactifs.md) | Mettre en veille les comptes inactifs, faire compléter les fiches ([en clair](demande-72-veille-comptes-inactifs-en-clair.md)) | L | En cours — lots 1 à 3 en ligne (migration jouée le 24/09) ; à tester quand le lot 4 (automatisme) le sera, après Q2/Q3 | ✅ | `1d367c4` |
| [#73 (prod)](demande-73-retirer-qr-code-images.md) | Retirer le QR code des images de billets ([en clair](demande-73-retirer-qr-code-images-en-clair.md)) | S | À tester | ✅ | `316cdf2` |
| [#74 (prod)](demande-74-notifications-telephone.md) | De vraies notifications sur le téléphone ([en clair](demande-74-notifications-telephone-en-clair.md)) | L | Analyse à valider | — | — |
| [#75 (prod)](demande-75-fichier-btc.md) | Construire le fichier de billets-touristiques.com pour la vérification #66 ([en clair](demande-75-fichier-btc-en-clair.md)) | L | Analyse à valider — outil fait et essayé sur 10 billets, extraction complète en attente | — | — |
| [#78 (prod)](demande-78-boutons-fiche-membre.md) | Les boutons ne dépassent plus des fiches de Gestion des membres ([en clair](demande-78-boutons-fiche-membre-en-clair.md)) | S | À tester | ✅ | `72d33be` |
| [#79 (prod)](demande-79-date-heure-inscription.md) | Date et heure d'inscription sur les collectes ([en clair](demande-79-date-heure-inscription-en-clair.md)) | S | À tester | ✅ | `49f0666` |
| [#80 (prod)](demande-80-suppression-doublon-billet.md) | Supprimer un billet en doublon, et ne plus en créer ([en clair](demande-80-suppression-doublon-billet-en-clair.md)) | M | À tester | ✅ | `b574b62` |
| [#81 (prod)](demande-81-envoi-hors-collecte.md) | Créer un envoi hors collecte ([en clair](demande-81-envoi-hors-collecte-en-clair.md)) | L | Analyse à valider | — | — |
| [#82 (prod)](demande-82-historique-envois-en-cours-termines.md) | Historique des envois : « En cours » et « Terminés » ([en clair](demande-82-historique-envois-en-cours-termines-en-clair.md)) | S | À tester | ✅ | `2c225b4` |
| [#83 (prod)](demande-83-normaux-variantes-enveloppes-separees.md) | Mettre les normaux et les variantes d'une inscription dans des enveloppes différentes ([en clair](demande-83-normaux-variantes-enveloppes-separees-en-clair.md)) | L | Analyse à valider | — | — |
| [#84 (prod)](demande-84-recapitulatif-enveloppes.md) | Récapitulatif des enveloppes en préparation ([en clair](demande-84-recapitulatif-enveloppes-en-clair.md)) | M | À tester | ✅ | `1ca79c8` |
| [#86 (prod)](demande-86-relance-frais-de-port.md) | Relancer les frais de port impayés ([en clair](demande-86-relance-frais-de-port-en-clair.md)) | S | À tester | ✅ | `147f9cc` |
| [#87 (prod)](demande-87-partager-une-collecte.md) | « Partager » présente une collecte, et chaque collecte a son bouton ([en clair](demande-87-partager-une-collecte-en-clair.md)) | S | À tester | ✅ | `8c02a48` |
| [#88 (prod)](demande-88-collectes-en-cours-depliees.md) | Plusieurs collectes en cours : ne plus en cacher une dans l'accordéon ([en clair](demande-88-collectes-en-cours-depliees-en-clair.md)) | S | À tester | ✅ | `735544d` |
| [#89 (prod)](demande-89-scinder-collecte-deux-versions.md) | Scinder une collecte « les deux versions » au lieu d'en créer une seconde ([en clair](demande-89-scinder-collecte-deux-versions-en-clair.md)) | L | À tester — base mise en service le 22/10 | ✅ | `3e166e0` |
| [#90 (prod)](demande-90-a-cadrer-par-demandeur.md) | « À cadrer par … » comme « À tester par … » ([en clair](demande-90-a-cadrer-par-demandeur-en-clair.md)) | S | À tester | ✅ | `e55b646` |
| [#92 (prod)](demande-92-scinder-collecte-payee.md) | Scinder une collecte même quand des inscrits ont déjà payé ([en clair](demande-92-scinder-collecte-payee-en-clair.md)) | M | À tester — base mise en service le 30/11 | ✅ | `343784c` |
| [#93 (prod)](demande-93-retour-precollecte-faux-avoirs.md) | Repasser une collecte payée en « Pré collecte » crée de faux avoirs ([en clair](demande-93-retour-precollecte-faux-avoirs-en-clair.md)) | M | À tester — base mise en service le 30/11 | ✅ | `343784c` |

> ⚠ **Deux séries de numéros cohabitent dans ce dossier.** Les specs `demande-36` et
> `demande-38` à `demande-49` viennent de la table `demandes` de la **copie de test** utilisée
> pendant le cycle #16 (juillet 2026), dont la numérotation a divergé de la production. Toutes
> les autres viennent de la table de **production**. En cas de doute, l'en-tête de chaque spec
> précise l'origine. Les numéros de prod déjà repris ici sous une autre demande sont suffixés
> « (prod) » dans ce tableau.
