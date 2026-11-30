# Demande #93 — en clair

> **Pour qui ce document est écrit.** Pour vous, admin, qui créez et modifiez les collectes. Aucune
> connaissance technique n'est nécessaire.
> Reflète la version technique du commit `e048557` (30/11/2026).

## Ce qui s'est passé

Sur le billet **EEGW 2026-2** (Laura NCY), la collecte était ouverte, et neuf membres avaient déjà
payé. Les 24 et 25 novembre, elle a été repassée trois fois de « Collecte » à « Pré collecte », puis
remise en « Collecte ».

Or, repasser une collecte en pré-collecte **efface son prix** : on ne saisit pas de prix en
pré-collecte. Le site a compris « le prix a baissé de 3,85 € à rien ». Il a donc créé, pour chaque
membre qui avait payé, un **avoir** (« le collecteur vous doit 3,85 € »), avec une notification.
Remettre le prix ensuite n'a rien annulé.

Résultat : **10 faux avoirs, 53,90 € en tout**, affichés à Laura NCY en « Vous devez ». Jean-Pierre
avait reçu trois notifications et croyait qu'on lui devait 23,10 €. Tout a été corrigé à la main
le 30 novembre, et les membres concernés ont été prévenus.

## Ce qui change

**Dès qu'au moins un inscrit a payé** (paiement déclaré ou confirmé), une collecte **ne peut plus
revenir en pré-collecte**, et son prix **ne peut plus être effacé**.

- Dans la fenêtre « Modifier » de la collecte, le statut « Pré collecte » est **grisé**, avec une
  explication : « Des inscrits ont déjà payé (9) : la collecte ne peut plus revenir en pré-collecte.
  Pour mettre une version en attente, utilisez « Scinder ». »
- Par n'importe quel autre chemin (pastilles de statut de la liste, etc.), la modification est
  refusée avec le même motif, et **rien n'est enregistré** : ni avoir, ni notification.

## Pourquoi bloquer plutôt que garder le prix

La demande proposait deux pistes. On a retenu le blocage : une pré-collecte où des gens ont déjà
payé n'a pas de sens, et le site n'y montre ni prix ni paiement. Ce que l'admin voulait faire, c'était
**mettre la version dorée en attente** alors que les normaux étaient déjà payés. Pour ça, il y a
désormais « Scinder », même sur une collecte payée (demande #92).

## Ce qui ne change pas

- Une collecte où **personne n'a payé** peut toujours revenir en pré-collecte.
- Sur une collecte payée, on peut toujours changer le nom, les dates, le collecteur, le plafond, et
  **changer le prix** : un vrai changement de prix crée toujours les compléments et avoirs prévus
  (#44).
- Effacer le seul prix des dorés reste possible : ils reprennent alors le prix des normaux, et c'est
  traité comme un changement de prix.
