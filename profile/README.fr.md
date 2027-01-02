<!-- SPDX-FileCopyrightText: 2026 Libre AI contributors -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Libre AI

Du code open source publié dans cette organisation GitHub : un produit, le kit qui sert à construire, et une petite expérimentation.

## Produit

[issue-reporting](https://github.com/libre-ai/issue-reporting) est une extension de navigateur pour décrire un problème constaté sur une page web. Elle fait trois choses, sur le poste de la personne :

- elle capture la zone visible d’un onglet, ou une vidéo d’une source choisie, seulement sur demande ;
- elle masque : la personne recadre, noircit ou retire ce qui ne doit pas être remis, puis relit le résultat exact ;
- elle exporte une archive chiffrée, que la personne remet elle-même.

Elle n’envoie rien : il n’y a ni serveur, ni compte, ni ticket. Elle est expérimentale. La [version 0.1.0](https://github.com/libre-ai/issue-reporting/releases/tag/v0.1.0) est publiée, et aucune n’est soumise à un magasin : elle s’installe à la main dans Chrome et Firefox ; Safari n’est pas qualifié : il n’a jamais été essayé sur un appareil Apple. Licence du code : EUPL-1.2. Son README est en français.

## Kit

[factory](https://github.com/libre-ai/factory) se pose sur les agents de code que vous avez déjà, comme Claude Code, Codex ou Pi. Elle leur donne des règles communes et des savoir-faire, et crée des projets neufs avec leurs contrôles. Elle montre ce qu’elle va écrire avant de l’écrire, n’écrase rien, et se retire en laissant vos fichiers comme avant. Essayée sous Linux seulement ; règles en français. Licence : Apache-2.0.

## Expérimentation

[pipeau](https://github.com/libre-ai/pipeau) est une petite expérimentation faite pour le plaisir. Ce n’est pas un produit. Elle passe au crible les affirmations d’une présentation, d’une page web, d’un document ou de la transcription d’une vidéo. Un agent d’IA lit et juge ; la commande `pipeau verify`, quand on la lance, contrôle que chaque citation est présente dans la source, pas que l’affirmation en découle. Bun est requis, et rien n’est publié sur npm ni en binaire. Licence du code : Apache-2.0. Son README est en français.

## Règles

[project-governance](https://github.com/libre-ai/project-governance) contient les [règles communes](https://github.com/libre-ai/project-governance/blob/main/RULES.md) (en français), la [stack](https://github.com/libre-ai/project-governance/blob/main/STACK.md), la [stratégie](https://github.com/libre-ai/project-governance/blob/main/STRATEGIE.md) et deux contrôles d’intégration continue réutilisables. Le premier contrôle la signature des commits, la conformité REUSE et la licence déclarée par les paquets. Le second refuse les chemins propres à une machine et les liens symboliques qui ne restent pas dans le dépôt.

## Contribuer

Lisez le [guide de contribution](https://github.com/libre-ai/.github/blob/main/CONTRIBUTING.md) (en anglais). Signalez une faille comme l’indique la [politique de sécurité](https://github.com/libre-ai/.github/blob/main/SECURITY.md) (en anglais), pas dans une issue publique.

[English](https://github.com/libre-ai/.github/blob/main/profile/README.md)
