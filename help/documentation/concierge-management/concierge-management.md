---
title: Gérer un concierge
description: Découvrez comment créer un Brand Concierge à partir d’un site web, configurer ses intégrations, ses compétences, ses instructions, son ton et son style visuel, et le tester avant le déploiement.
toc: true
product_v2:
  - id: b6ee73fe-bdc6-47d9-99a2-80194514dd40
    internal-label: Brand Concierge
source-git-commit: 79bc10f81631c3a1bc6a99f5c0aa63b4aade8e5e
workflow-type: tm+mt
source-wordcount: '1955'
ht-degree: 1%
---

# Gérer un concierge

Un concierge est créé à partir d’un site web de marque et peut être affiné avec des intégrations, des compétences, des instructions, des paramètres de ton et de voix, des styles visuels et des composants de chat. Utilisez l’aperçu pour tester les modifications avant de déployer délibérément le concierge pour les visiteurs.

## Vue d’ensemble

| Élément | Détails |
|---|---|
| utilisateur du Principal | Professionnel du marketing utilisant la configuration en libre-service |
| Support supplémentaire | Les intégrations Commerce et B2B peuvent nécessiter des codes, des clés ou une configuration de la part d’une équipe informatique, commerciale ou commerciale |
| Heure type | Environ 5 minutes pour créer un concierge de base ; du temps continu est nécessaire pour le raffinement et les tests |
| Déploiement | Cette étape est distincte de la création. La création d’un concierge ne le rend pas visible pour les visiteurs et visiteuses du site web |

>[!NOTE]
>
>Un sandbox peut contenir plusieurs convergeurs. Chaque concierge a sa propre configuration, et les concierges peuvent être supprimés de la liste des concierges.

## Créer un concierge

La création d’un service de conciergerie à partir d’une seule URL de site web est le point de départ recommandé pour un nouvel utilisateur. Le système crée une ligne de base de travail sans nécessiter de configuration manuelle.

1. Saisissez l’URL du site web de la marque et sélectionnez **Créer**.

1. Examinez l’expression de marque générée. Le système analyse le ton du site web et propose des attributs tels que la formalité, la chaleur, le jeu et l&#39;énergie. Ajustez les valeurs selon vos besoins et sélectionnez **Continuer**.

1. Examinez le profil de marque généré. Le profil peut inclure l’objectif de la marque, les produits et services, le public cible, les valeurs de la marque, les principaux facteurs de différenciation et les cas d’utilisation courants. Modifiez le profil selon vos besoins et sélectionnez **Continuer**.

1. Consultez les instructions de démarrage, les mécanismes de sécurisation et les suggestions générés. Par exemple, les mécanismes de sécurisation peuvent exclure des sujets juridiques, des sujets relatifs à la conformité ou des discussions avec les concurrents, tandis que les suggestions peuvent fournir des idées rapides de suivi. Modifiez le contenu selon vos besoins et sélectionnez **Enregistrer**.

1. Attendez que le système applique la configuration de base. Le système crée également un style visuel par défaut à l’aide de couleurs et de polices tirées du site web et active des compétences et des intégrations de base, telles qu’une compétence générale de questions-réponses liée au contenu du site web.

1. Testez le concierge dans l’aperçu. Les vues bureau et mobile sont disponibles. Select **Nouveau** pour redémarrer une conversation de test.

>[!IMPORTANT]
>
>La création d&#39;un concierge ne le rend pas visible pour les visiteurs. Le déploiement est une étape distincte et délibérée. Vous pouvez réviser la configuration à tout moment avant le déploiement.

## Comprendre ce qui est configuré automatiquement

Les éléments suivants sont configurés automatiquement lorsque vous créez un concierge :

| Élément | Configuration |
|---|---|
| Contenu de la base de connaissances | Construit à partir des pages principales du site par le biais d’une explore d’arrière-plan qui démarre automatiquement |
| Intégration de la recherche dans la base de connaissances | Pointe automatiquement vers le contenu exploré |
| Compétence de conseil sur le site | Actif par défaut afin que le concierge puisse répondre immédiatement aux questions générales |

## Comprendre les compétences et les intégrations

Le compositeur, l’interface utilisée pour créer et configurer un concierge, utilise deux concepts associés :

- **Intégration :** connexion à une source de données, telle qu’un contenu de site web ou un catalogue de produits en direct. Une intégration récupère des informations, mais ne prend pas de décisions par elle-même.
- **Compétence :** comportement qui détermine ce que fait le concierge, le moment où il le fait et les intégrations qu’il peut utiliser.

Une intégration peut proposer plusieurs compétences, tandis qu’une compétence peut utiliser plusieurs intégrations. Par exemple, une seule connexion au catalogue de produits peut prendre en charge plusieurs cas d’utilisation liés à un produit sans être reconstruite pour chaque compétence.

## Configuration des intégrations

Select **Parcourez les intégrations** pour afficher le catalogue d’intégration disponible.

| Intégration | Rôle | Remarques |
|---|---|---|
| Recherche dans la base de connaissances | Recherche le contenu d’un site web | Configuré automatiquement lors de la création du concierge |
| Recherche optimisée par l&#39;IA de contenu | Recherche du contenu AEM Sites | Pertinent pour les clients d’AEM Sites as a Cloud Service |
| Liaison d&#39;entité | Résout les produits ou les mentions de marque dans le message d’un visiteur sur des entités de catalogue spécifiques | Prise en charge de l’intégration, généralement utilisée avec une intégration de recherche plutôt que seule |
| COMMERCE MCP | Se connecte à un catalogue Adobe Commerce actif pour rechercher des produits, obtenir des détails sur les produits et des comparaisons | Non activé par défaut ; nécessite des codes ou des clés de l’équipe commerciale ou informatique |
| Réservation de réunion | Permet aux visiteurs de réserver une réunion avec un représentant commercial | Nécessite une configuration avec le calendrier d&#39;un commercial. Voir [Réservation de réunion et de conversation en direct](../sales-handoff/overview.md). |
| Conversation en direct | Connecte les visiteurs à un représentant commercial en direct | Nécessite une configuration avec la disponibilité d&#39;un représentant commercial. Voir [Réservation de réunion et de conversation en direct](../sales-handoff/overview.md). |

### Activer et configurer une intégration

1. Ouvrez la mosaïque Intégration et sélectionnez **Modifier**.

1. Pour **Recherche dans la base de connaissances**, sélectionnez la source de connaissances à rechercher. Vous pouvez renommer la connexion, par exemple `Website content`.

1. Pour **Commerce MCP**, saisissez les valeurs suivantes fournies par l&#39;équipe Adobe Commerce ou IT et connectez-vous :
   - Identifiant de l’environnement
   - Code du site web
   - Code de magasin
   - Code d’affichage du magasin
   - Clé API

1. Sélectionnez **Enregistrer**. L’intégration s’affiche comme connectée et peut être prévisualisée, modifiée ou supprimée.

Vous pouvez ajouter plusieurs instances d’une même intégration, telles que des instances pointant vers différentes sources de connaissances. Une compétence peut être configurée pour utiliser une instance d’intégration spécifique.

## Configurer les compétences

Les compétences déterminent ce qu&#39;un concierge peut faire pour les visiteurs. Select **Parcourez les compétences** pour afficher le catalogue de compétences disponible.

| Compétence | Rôle | Intégration ou configuration requise |
|---|---|---|
| Conseil sur le site | Répond aux questions générales sur la marque, y compris les FAQ, les politiques, les prix, les conseils pratiques et les rubriques d’assistance | Contenu de site web ; actif par défaut |
| Conseil sur le produit | Aide les visiteurs à découvrir et à rechercher des produits au moyen de fiches produits basées sur des noms et de questions sur les produits en prose | Recherche dans la base de connaissances, liaison d&#39;entités |
| Découverte des catalogues Adobe Commerce | Recherche, parcourt, filtre et récupère des détails sur les produits d’un catalogue dynamique | Intégration de Commerce MCP |
| Comparaison des produits Adobe Commerce | Fournit une comparaison côte à côte des produits nommés | Intégration de Commerce MCP |
| Remise aux ventes | Suggère et facilite une discussion en direct avec un représentant commercial ou une réservation de réunion | Intégration de Live Chat, intégration de Meeting Booking |

### Activer et configurer une compétence

1. Ouvrez la mosaïque Compétence et sélectionnez **Modifier**.

1. Définissez le nom, la description et les intentions de la compétence. Les intentions sont les expressions ou les sujets qui doivent déclencher la compétence, par exemple `pricing` ou `compare products`. Vous pouvez ajouter plusieurs modes.

1. Si la compétence nécessite une intégration, joignez l’intégration requise. Par exemple, une compétence en commerce nécessite Commerce MCP. Vous pouvez également sélectionner **Utiliser recommandé** pour permettre au compositeur de sélectionner automatiquement une intégration appropriée.

1. Passez en revue et modifiez les instructions de début de la compétence selon les besoins.

1. Select **Enregistrez** et testez la modification dans l’aperçu en direct.

>[!TIP]
>
>Si deux compétences peuvent répondre à la même question, le routage peut devenir incohérent. Gardez les déclencheurs de compétence distincts et spécifiques au lieu d’utiliser des intentions qui se chevauchent.

## Ajout d’instructions au concierge

Utilisez le champ Instructions du concierge pour que les réponses restent conformes aux directives de la marque. Les instructions peuvent définir les éléments suivants :

- Utilisation de la marque commerciale
- Structure de réponse
- Rubriques à éviter

Saisissez les instructions directement dans le champ de texte. Lorsque vous enregistrez les instructions, le concierge met automatiquement à jour son comportement. Testez immédiatement le résultat dans l’aperçu en direct.

La même zone inclut également le contenu modifiable suivant :

- **Mécanismes de sécurisation :** comportements ou sujets que le concierge doit éviter.
- **Suggestions :** des idées d’invite de suivi qui peuvent être affichées après une réponse.

## Améliorer les réponses en utilisant les conversations et les évaluations

Utilisez les conversations et les commentaires des visiteurs pour identifier les domaines où Brand Concierge a besoin de contenu source plus clair ou d’instructions plus spécifiques. Cela connecte la révision continue aux outils de configuration et de test du compositeur.

Dans le cas d’un service de conciergerie déjà actif, validez les modifications dans un environnement de test avant de les appliquer à la production.

1. [Consultez les transcriptions et les commentaires des conversations](../analytics/analytics.md#review-conversation-transcripts) pour comprendre ce que les visiteurs demandent et où les réponses doivent être améliorées. Recherchez les questions récurrentes, les informations manquantes ou les réponses qui ne suivent pas vos instructions.

1. Déterminez si la lacune se situe dans l&#39;information dont dispose le concierge ou dans la façon dont il doit réagir. Mettez à jour la [source de connaissances](../knowledge-sources/knowledge-sources.md) appropriée en cas de contenu manquant ou inexact, ou affinez les instructions du concierge pour la structure de réponse, les directives de marque et les rubriques à éviter.

1. Enregistrez les mises à jour de la source de connaissances et des instructions dans le compositeur. L’enregistrement de ces modifications ne nécessite pas le redéploiement du code de votre site web. Autorisez tout traitement de source de connaissances nécessaire à se terminer avant de tester les réponses qui dépendent du contenu mis à jour. Ces conseils s’appliquent aux modifications de la source de connaissances et des instructions, et non aux modifications du client web ou du code d’intégration.

1. Testez les modifications enregistrées dans l’aperçu en direct et utilisez [les jeux d’évaluation](../evaluation/evaluation.md) pour comparer les réponses avec les réponses attendues. Incluez les questions représentatives des conversations que vous avez examinées, puis passez en revue les résultats signalés et affinez, enregistrez et testez à nouveau la configuration si nécessaire.

>[!TIP]
>
>Si votre équipe dispose de requêtes de recherche de site, passez en revue les requêtes dépersonnalisées manuellement pour identifier les informations dont les visiteurs ont besoin et les lacunes de votre contenu. Les requêtes de représentant Select servent de questions d’évaluation et fournissent les réponses attendues en fonction de vos sources de connaissances.

## Configurer le ton et la voix

Les paramètres de tonalité et de voix contrôlent la longueur de réponse et les attributs de tonalité, notamment :

- Formel ou informel
- Chaud ou neutre
- Joueur ou sérieux

Les sélections sont enregistrées automatiquement. Testez le résultat dans l’aperçu dynamique après avoir apporté des modifications.

## Configurer le style visuel

Les paramètres de style visuel contrôlent l&#39;apparence du concierge, y compris mais sans s&#39;y limiter :

- Couleurs
- Polices
- Texte du message de bienvenue
- Texte de clause de non-responsabilité
- Couleurs de carte

Modifiez les paramètres dans l’interface utilisateur et utilisez l’aperçu en direct pour passer en revue les modifications. Select **Enregistrez** pour rendre les modifications permanentes.

## Configuration des composants de conversation

Les composants de conversation contrôlent les éléments individuels que les visiteurs voient dans la fenêtre de conversation. Select un composant dans l’interface utilisateur pour ouvrir ses paramètres dans un panneau latéral.

| Composant | Ce qu’il contrôle |
|---|---|
| Bulle de conversation | L’aspect des messages du visiteur et des messages du concierge |
| Démarrer l&#39;invite ou les pilules d&#39;invite | Questions d’ouverture suggérées, en particulier celles affichées sur mobile |
| Suggestions de suivi | Propositions de questions suivantes après une réponse |
| Barre de saisie | La boîte de message que les visiteurs et visiteuses utilisent pour saisir une question |
| Citations | Si et comment les références sources apparaissent dans une réponse |
| Commentaires | Contrôle d’évaluation pouces vers le haut ou vers le bas affiché après chaque réponse |
| Fiche produit | La disposition et le style des cartes de produits, y compris les couleurs et les boutons |

## Configuration de la réservation de réunions et du chat en direct

Réservation de réunion et discussion en direct permettent aux visiteurs de réserver des réunions avec des représentants commerciaux ou de commencer une discussion en direct avec un représentant. Ces fonctionnalités sont optimisées par un produit compagnon appelé [!DNL Adobe Marketo Qualifier] et sont proposées aux visiteurs via la compétence **[!UICONTROL Remise aux ventes]**.

### Rôles et responsabilités

- **Marketeur :** configure les compétences et les intégrations dans Brand Concierge.
- **Représentant commercial :** connecte son propre calendrier et configure la disponibilité dans [!DNL Adobe Marketo Qualifier].

### Configurer la réservation de réunion ou le chat en direct

Pour la procédure complète, consultez [Réservation de réunion et de conversation en direct](../sales-handoff/overview.md). La configuration se compose de quatre parties :

1. [Configurer des représentants dans Adobe Marketo Qualifier](../sales-handoff/representative-setup.md) — connecter un calendrier, définir l&#39;e-mail de confirmation et définir le calendrier et la disponibilité du chat en direct.

1. [Acheminer les conversations vers les représentants](../sales-handoff/routing-rules.md) — choisir un agent à tour de rôle, un agent direct ou des règles de routage personnalisées.

1. [Activer le chat en direct et la réservation de réunion](../sales-handoff/configure-in-composer.md) — connecter les intégrations **[!UICONTROL Réservation de réunion]** et **[!UICONTROL Chat en direct]**, puis activer la compétence **[!UICONTROL Remise aux ventes]**.

1. Select **Simuler** pour tester l’expérience de bout en bout. Saisissez un exemple de question et confirmez qu’elle mène au flux correct de compétences et d’engagement.

### Comportement après le déploiement

Lorsque les fonctionnalités sont actives :

- Les discussions en direct entrantes apparaissent aux représentants disponibles en temps réel dans la [boîte de réception de conversation](../sales-handoff/chat-inbox.md).
- Les réunions réservées apparaissent dans une vue de réunions et un rapport de performances de réunion est disponible dans Analytics. Voir [Surveiller les réunions et les discussions en direct](../sales-handoff/monitor.md).
- Les réunions et conversations sont envoyées à Marketo sous forme d’activités, avec les données d’activité existantes. Voir [Données Brand Concierge dans Marketo Engage](../sales-handoff/marketo-activities.md).

## Partage d’un lien d’aperçu

Un lien d’aperçu partageable permet aux parties prenantes de consulter un concierge et d’interagir avec lui sans accès du compositeur et sans déployer le concierge sur un site web actif.

1. Dans l’écran d’aperçu du concierge, générez un lien d’aperçu partageable.

1. Partager le lien avec les réviseurs.

1. Les réviseurs peuvent interagir avec le concierge via le lien sans se connecter au compositeur.

## Test avant déploiement

Utilisez l’aperçu ou l’expérience de simulation après chaque modification de configuration significative. Vérifiez au minimum les éléments suivants :

- Le concierge répond à des questions générales à partir du contenu du site web prévu.
- Chaque compétence ne répond qu’à ses déclencheurs prévus.
- Les intégrations requises sont connectées et pointent vers la source de données appropriée.
- Les recherches et comparaisons de produits utilisent le MCP Commerce ou l’instance de catalogue de produits prévue.
- Réservation de réunion et conversation en direct vers les représentants prévus.
- Le ton, la voix, les instructions, les mécanismes de sécurisation et les suggestions produisent les réponses attendues.
- Les styles visuels et les composants de conversation s’affichent correctement dans les vues bureau et mobile.
- Les parties prenantes peuvent examiner l’expérience par le biais du lien d’aperçu partageable, le cas échéant.
