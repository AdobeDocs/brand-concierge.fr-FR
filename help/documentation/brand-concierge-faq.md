---
title: Questions fréquentes
description: Obtenez des réponses aux questions fréquentes sur Adobe Brand Concierge.
role: User,Admin
level: Beginner
TQID: https://experienceleague.adobe.com/R-s7wgJ5jtCXnBiLMVdW-6db7cTgSgaJwq4x6IlEJqY
product_v2:
  - id: b6ee73fe-bdc6-47d9-99a2-80194514dd40
    internal-label: Brand Concierge
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 3b8de3b1e81e084333b7f6d2602494d13152780b
workflow-type: tm+mt
source-wordcount: '2782'
ht-degree: 1%
---
# Questions fréquentes

Lisez cette section pour obtenir des réponses aux questions fréquentes sur Brand Concierge.

## Général

### Pourquoi utiliser Brand Concierge ? Quel problème cela résout-il ?

Adobe Brand Concierge est une plateforme conversationnelle agentique qui aide les marques à engager les acheteurs par le biais de conversations personnalisées et à les guider de la découverte de produits ou de services à l&#39;étape suivante de leur parcours d&#39;achat. Au lieu d’exiger que les acheteurs parcourent plusieurs pages et connectent eux-mêmes les informations, il leur permet de décrire leurs besoins, d’explorer les options et de prendre des actions pertinentes dans la conversation.

Brand Concierge associe vos sources de connaissances configurées au contexte de conversation et aux données client disponibles par le biais d’intégrations configurées afin de rendre l’expérience pertinente pour l’acheteur. Les visiteurs peuvent poser des questions, comparer des offres et continuer l’exploration en fonction de leurs intérêts et de leurs besoins. Une fois les compétences et les intégrations appropriées configurées, ils peuvent également ajouter des produits à un panier par le biais de l’intégration native Adobe Commerce MCP (Model Context Protocol), remplir des formulaires grâce à une intégration standard, organiser une réunion ou contacter un représentant humain.

Votre équipe configure les sources de connaissances, l’expression de la marque, les compétences et les intégrations qui façonnent cette expérience. Brand Concierge évalue également les conversations et recommande des mises à jour pour aider votre équipe à l’améliorer au fil du temps. L’objectif est de simplifier le parcours d’achat en connectant les actions de découverte, de prise de décision et de conversion dans une expérience de conversation cohérente et alignée sur la marque.

### En quoi Brand Concierge est-il différent des chatbots ?

Brand Concierge utilise l’IA générative pour répondre aux questions des visiteurs à partir des sources de connaissances configurées par le concierge, plutôt que de s’appuyer sur des réponses fixes et scriptées ou des résultats web génériques. Pour plus d’informations sur la configuration du contenu utilisé pour répondre aux questions, consultez [Création et gestion de sources de connaissances pour Brand Concierge](knowledge-sources/knowledge-sources.md).

### Puis-je utiliser Brand Concierge pour le B2C et le B2B ?

Oui. Les cas d’utilisation incluent :

* **B2C :** découverte de produits, assistance d’achat, assistance clientèle, recommandations personnalisées.
* **B2B:** évaluations guidées, comparaisons de fonctionnalités, planification de réunions, routage des représentants commerciaux, réservation de consultations.

### Quels secteurs d’activité peuvent utiliser Brand Concierge ?

Brand Concierge peut être utilisé dans un large éventail de secteurs, notamment la vente au détail et le commerce électronique, les voyages et l’hôtellerie, les services financiers, les soins de santé (avec contrôles de conformité), les médias et le divertissement, ainsi que la technologie et les logiciels. Pour résumer, tout secteur qui aide les clients à trouver des informations et à prendre des décisions peut tirer parti de la mise en œuvre de Brand Concierge.

### Brand Concierge doit-il être sur le même domaine que mon site web ?

Non. Brand Concierge est indépendant du domaine : l’instance n’a pas besoin de correspondre au domaine du site sur lequel elle est déployée.

## Données et confidentialité

### Les données clients sont-elles protégées ?

Oui. Brand Concierge garantit la sécurité des données client en se conformant au RGPD et au CCPA, en traitant les données sur l’infrastructure sécurisée d’Adobe, en vous permettant de contrôler l’utilisation des données et en protégeant les conversations par le biais du chiffrement et de la journalisation d’audit.

Toutes les conversations ont lieu sur vos propriétés, et non sur des serveurs tiers.

### Les données client restent-elles dans ma région ?

Oui. Brand Concierge intègre la résidence des données. Ainsi, les données personnelles collectées au cours d’une conversation (par exemple, un nom, une adresse e-mail ou une adresse postale) restent locales, conformément aux réglementations régionales applicables.

### Quelles sources de données puis-je connecter ?

Vous pouvez connecter les types de sources de données suivants à Brand Concierge :

| Type de Source de données | Sources/Détails disponibles |
|------------------|---------------------------|
| **Produit et contenu** | Catalogues de produits<br>Systèmes d’inventaire<br>Bases de connaissances et documentation<br>Contenu de site web via le chargement d’URL CSV<br>Contenu Adobe Experience Manager<br>Données Adobe Commerce |
| **Données client** | Profils Adobe Experience Platform<br>Données de comportement d’Adobe Analytics<br>Attributs de client propriétaires<br>API tierces (configurées) |
| **Format de fichier CSV** | Une colonne contenant les URL du site Web<br>Brand Concierge explore les URL et extrait automatiquement le contenu<br>Traitement des mises à jour de statut en temps réel<br>Plusieurs fichiers CSV peuvent être chargés pour différentes zones de contenu |

Toutes les données suivent vos règles de gouvernance.

### Les clients peuvent-ils se désabonner de la personnalisation ?

Oui. Les clients qui se désinscrivent reçoivent des réponses utiles sans personnalisation comportementale. Vous configurez la gestion des désinscriptions pour qu&#39;elle corresponde à vos politiques de confidentialité.

### Y a-t-il des implications en matière de consentement ou de confidentialité ?

Oui. **Données de conversation :** si la conversation comprend des informations personnelles ou identifiables, la collecte, le stockage et l’utilisation doivent respecter votre consentement et votre politique de confidentialité (par exemple, le RGPD et le CCPA). **Analytics :** lorsque le Concierge envoie des événements à Experience Platform ou à analytics, ces événements peuvent être soumis à votre consentement et à votre gouvernance actuels (par exemple, chaînes de consentement, libellés d’utilisation des données). Nous vous recommandons de traiter Concierge comme toute autre expérience digitale propriétaire : de vous assurer que la bannière de consentement et les préférences de votre site couvrent les données et analyses de conversation et de chat, et d’aligner les données d’événement sur votre stratégie de consentement. Faites vérifier la conformité et la conformité avant la mise en production.

## Profils et personnalisation

### Les visiteurs peuvent-ils continuer une conversation lorsqu’ils passent d’une page à l’autre ?

Les conversations persistantes permettent aux visiteurs de poursuivre une conversation Brand Concierge sur plusieurs pages au sein du même domaine et de la même session. Une session se termine après 30 minutes d’inactivité et un changement de jour calendaire démarre une nouvelle session. Cette continuité ne s’étend pas sur plusieurs domaines et est différente de la mémoire de conversation à plus long terme. Confirmez l’activation de la conversation autocollante pour votre déploiement avant de vous fier à la continuité entre les pages.

### Concierge utilise-t-il les profils client (par exemple, Real-Time CDP) pour personnaliser les réponses ? Que se passe-t-il si le visiteur est à mi-chemin d’un parcours ?

Brand Concierge peut personnaliser les réponses à l’aide du contexte de conversation et des données client disponibles via les intégrations configurées. Cela inclut la recherche et la personnalisation de profil par le biais d’une intégration native à Adobe Real-Time Customer Data Platform (Real-Time CDP). Les données client disponibles dépendent des intégrations configurées pour le déploiement d’. Les réponses prenant en compte l’état du parcours ne sont actuellement pas prises en charge.

## Déploiement et calendrier

### Combien de temps faut-il généralement pour mettre en ligne ?

Grâce à un travail parallèle et à une collaboration active, de nombreuses implémentations sont mises en service en 6 à 9 semaines environ. L’évaluation peut commencer rapidement une fois que vos entrées (URL, catalogue, directives de la marque) sont prêtes. Après la configuration de l’accord et de la production, vous passez à l’optimisation de la qualité et au déploiement contrôlé (par exemple, 5 %, puis mise à l’échelle à 100 % sur une semaine environ).

## Configuration et contrôle

### L’ajout d’une URL de site web inclut-il chaque page liée et PDF ?

Non. Une source de connaissances Liens de site web explore les URL que vous fournissez individuellement, dans un fichier CSV ou par le biais d’un plan du site. Il n’ingère pas automatiquement tous les liens d’une page ajoutée. Pour inclure un PDF lié à partir de cette page, indiquez également l’URL de PDF. Cette portée s’applique aux liens de site web, et non à l’index AEM Content AI connecté. Voir [Créer une source de connaissances sur les liens de sites web](knowledge-sources/knowledge-sources.md#create-a-website-links-knowledge-source).

### Brand Concierge va-t-il répéter mot pour mot une FAQ approuvée ?

Pas nécessairement. Brand Concierge compose les réponses à partir de ses sources de connaissances configurées ; une FAQ fournit des informations, et non un script de réponse fixe. Ne traitez pas l’ingestion des FAQ ou les instructions de réponse comme une garantie de rédaction textuelle. Voir [Créer et gérer des sources de connaissances pour Brand Concierge](knowledge-sources/knowledge-sources.md).

### Puis-je améliorer les réponses sans redéployer le code de mon site web ?

Oui. Examinez les conversations et les commentaires, identifiez les informations de source manquantes ou les lacunes dans les instructions, et enregistrez les modifications de source de connaissances ou d&#39;instructions correspondantes dans le compositeur. Autorisez le traitement de la source requise à se terminer, puis testez les modifications enregistrées dans les jeux d’aperçu et d’évaluation. Pour un concierge déjà actif, validez dans un environnement de test avant d’appliquer les modifications à la production. Ces modifications de configuration enregistrées ne nécessitent pas de redéploiement du code du site web ; les modifications apportées au client web ou au code d’intégration sont distinctes. Voir [Amélioration des réponses à l’aide de conversations et d’évaluations](concierge-management/concierge-management.md#improve-responses-using-conversations-and-evaluations).

### Comment les requêtes de recherche de site peuvent-elles améliorer mon concierge ?

Passez en revue manuellement les requêtes de recherche de site dépersonnalisées pour identifier les informations dont les visiteurs ont besoin et les lacunes de votre contenu. Les requêtes de représentant Select servent de questions d’évaluation et fournissent les réponses attendues en fonction de vos sources de connaissances. Utilisez les résultats pour affiner le contenu source ou les instructions et effectuez un nouveau test. Voir [Amélioration des réponses à l’aide de conversations et d’évaluations](concierge-management/concierge-management.md#improve-responses-using-conversations-and-evaluations).

### Comment puis-je contrôler la voix de la marque ?

Vous pouvez contrôler la voix de votre marque directement dans l’interface utilisateur en configurant des éléments tels que le ton (du formel au décontracté), la langue (du simple au technique) et la personnalité (par exemple, serviable, enthousiaste ou professionnel). En outre, vous pouvez définir des modèles de réponse à l’aide de modèles et d’exemples, et établir des mécanismes de sécurisation pour appliquer les règles de conformité et les limites. Commencez par les invites de référence d&#39;Adobe et adaptez ces paramètres pour refléter l&#39;identité unique de votre marque.

### Existe-t-il des mécanismes de sécurisation intégrés en plus de ceux que je configure ?

Oui. Les mécanismes de sécurisation, ainsi que les filtres de contenu et de blasphème, sont appliqués au niveau du système, quelle que soit votre propre configuration. Tout ce qui est spécifique à votre marque ou à votre secteur peut être superposé grâce aux instructions que vous configurez.

### Que se passe-t-il lorsque Brand Concierge ne peut pas répondre à une question ?

Vous pouvez configurer des comportements de secours afin de déterminer comment Brand Concierge répond lorsqu’il ne peut pas répondre à une question. Les options comprennent l&#39;affichage d&#39;un message « Je ne peux pas m&#39;en empêcher », la suggestion d&#39;autres questions, l&#39;établissement d&#39;un lien vers des ressources en libre-service ou l&#39;escalade automatique de la demande à un agent humain. Choisissez ce qui convient le mieux à votre marque.

### Puis-je personnaliser le design visuel ?

Oui. Personnalisez tous les éléments visuels, notamment :

* Couleurs et branding
* Polices et typographie
* Styles de bouton
* Positionnement du widget
* Dispositions de cartes
* Formatage de la réponse

Les SDK fournissent des composants par défaut et des options de personnalisation complètes.

### Combien de temps la configuration prend-elle ?

La durée de la configuration peut dépendre de votre type d’implémentation. Une implémentation de base comprenant un catalogue de produits existant, un contenu de FAQ standard et des paramètres par défaut peut prendre entre 3 et 5 jours pour être configurée. D’un autre côté, les implémentations avancées avec des intégrations personnalisées, une personnalisation complète, des workflows complexes et des règles de conformité personnalisées peuvent prendre entre 2 et 4 semaines.

### Comment fonctionnent l’aperçu et le test ?

Brand Concierge comprend des outils de test intégrés :

| Outil de test | Fonctionnalités |
|--------------|----------|
| **Mode de prévisualisation** | Simuler des conversations client<br>Ajuster les paramètres en temps réel<br>Voir les modifications instantanément<br>Partager les liens de prévisualisation avec votre équipe |
| **Tester La Vue** | Évaluer les réponses avec les pouces levés/baissés<br>Fournir des commentaires structurés sur 4 catégories<br>Ajouter des commentaires détaillés<br>Suivre les commentaires dans le tableau de bord |

Tous les tests sont effectués avant le déploiement sur les clients.

### Les clients peuvent-ils planifier des réunions avec notre équipe ?

Oui. Les clients peuvent planifier des réunions avec votre équipe ou commencer une conversation en direct avec un représentant en utilisant la compétence **Remise aux ventes** avec les intégrations **Réservation de réunion** et **Discussion en direct**. Les représentants connectent leur calendrier et définissent leur disponibilité dans Adobe Marketo Qualifier. Vous choisissez comment les visiteurs sont acheminés vers eux, puis vous activez la compétence dans le compositeur et définissez les intentions qui la déclenchent. Une fois la configuration effectuée, les clients peuvent demander une réunion ou une conversation en direct au cours d’une conversation sans quitter la conversation. Voir [Réservation de réunion et de conversation en direct](sales-handoff/overview.md).

### Comment sont générées les paires questions/réponses initiales dans ma base de connaissances ?

En mode de génération automatique, Brand Concierge s’appuie sur le contenu extrait de votre propre site pour générer un ensemble initial de paires questions/réponses. Ensuite, vous pouvez examiner et modifier les questions/réponses générées en fonction de votre propre expertise avant qu’elles ne soient mises en ligne.

### Ma base de connaissances reste-t-elle à jour au fur et à mesure que mon site change ?

Oui. Le contenu peut être actualisé régulièrement ou manuellement à tout moment, de sorte que le contenu supprimé ou obsolète (liens rompus, pages retirées, modifications de prix ou produits abandonnés) puisse être effacé de la base de connaissances.

### Qui gère l’ingénierie rapide ?

Les consultants Adobe gèrent l’ingénierie rapide en arrière-plan :

1. Vous pouvez répondre aux questions relatives à la configuration dans la page Compétences.
1. Fournissez des connaissances sur les produits, les règles métier et évitez les mots-clés.
1. Envoyez vos entrées.
1. Les consultants Adobe utilisent vos réponses pour concevoir des invites optimisées.
1. Les modifications sont répercutées automatiquement dans votre concierge.

Votre concierge peut ainsi utiliser les modèles d’invite d’IA correspondant aux bonnes pratiques tout en conservant les exigences spécifiques de votre marque.

## Expression et ton de la marque

### Si je définit « ludique et enthousiaste » dans l’expression de la marque, l’IA va-t-elle en faire trop ?

Ça peut. Certains clients ont signalé que l’IA a tendance à surcharger l’enthousiasme lorsqu’elle est définie sur « ludique et enthousiaste », par exemple, des points d’exclamation doubles ou des superlatifs forts. Pour les publics réglementés ou médicaux (par exemple, les pharmaciens, la nutrition en début de vie), nous recommandons de diminuer l&#39;enthousiasme et le jeu tout en gardant le ton conversationnel et décontracté. Utilisez des paramètres modérés et ajustez en fonction des commentaires ; pour les secteurs réglementés, privilégiez la « conversation » à l’enthousiasme.

## Performances et analyse

### Comment puis-je mesurer le succès ?

Vous pouvez mesurer le succès à l’aide du tableau de bord Brand Concierge. Utilisez le tableau de bord pour effectuer le suivi de mesures telles que :

| Mesure | Ce qu’il suit |
|--------|----------------|
| **Engagement** | Volume de la conversation, durée de la session |
| **Satisfaction** | Scores de sentiment, évaluations |
| **Conversion** | Taux d’achat pour les utilisateurs assistés et non assistés |
| **Rubriques** | Questions et requêtes les plus courantes |
| **Remise** | Taux d’escalade et raisons |
| **Performances** | Précision de la réponse, temps de résolution |

Vous pouvez également intégrer à Adobe Analytics pour une analyse plus approfondie.

### À quelle vitesse Brand Concierge répond-il à un visiteur ?

Le temps de réponse standard est d’environ 2 à 3 secondes.

### Que dois-je faire si le sentiment tombe ?

Si vous constatez une baisse du sentiment, recherchez les causes sous-jacentes en examinant les requêtes récentes qui ont échoué, en recherchant les lacunes dans le contenu, en analysant les commentaires négatifs, en testant le ton approprié et en vérifiant les problèmes techniques. Une fois les causes profondes identifiées, il convient de les traiter rapidement et de continuer à surveiller les améliorations possibles.

## Intégration et aspects techniques

### Pourquoi le concierge fonctionne-t-il en aperçu du compositeur mais n’apparaît pas sur mon site web ?

Un aperçu fonctionnel du compositeur ne remplace pas la configuration de la surface de déploiement. Ajoutez et enregistrez les règles de domaine et de chemin d’accès prévues afin qu’elles incluent la page de site web que vous testez. Vérifiez également le script installé et la configuration prévue du flux de données. Une réponse HTTP réussie seule n’établit pas que le concierge a été sélectionné pour la page. Voir [Configuration de la surface](deployment/deployment.md#configure-the-surface) et [Vérification du déploiement](deployment/deployment.md#verify-the-deployment).

### Comment dois-je évaluer le chargement du script et son impact sur mon site web ?

Mesurez les pages représentatives avec et sans Brand Concierge Web SDK et le client Web, y compris les premières et les renouvelées visites. Comparez les octets de script transférés, la réactivité de la page et le temps écoulé entre l’ouverture du concierge et son état prêt. Si vous évaluez le chargement pendant une période d’inactivité ou lors de la première interaction, évaluez la réactivité de la page par rapport à l’attente supplémentaire lorsque le visiteur ouvre le concierge. Conservez le script documenté, la configuration et l’ordre d’initialisation ; ne supposez pas une taille de lot fixe, une latence ou un paramètre de délai. Voir [Installation de Web SDK et de Web Client](developer-customization-guide.md#installation).

### L’intégration native de Commerce nécessite-t-elle une exportation de catalogue ?

Non. Le chemin de découverte natif d’Adobe Commerce utilise Catalog Service et Live Search via Commerce MCP. Lorsqu’une compétence appelle l’intégration, elle recherche des informations par le biais des services Commerce connectés plutôt qu’en utilisant un workflow d’exportation/importation de catalogue. Configurez la connexion Commerce appropriée et associez-la aux compétences ayant besoin d’un accès au catalogue. Les informations renvoyées reflètent les données disponibles par l’intermédiaire de ces services, y compris leur indexation et leur traitement de mise à jour ; une recherche en direct ne garantit pas qu’une modification en amont est déjà disponible. Voir [Configuration des intégrations](concierge-management/concierge-management.md#configure-integrations).

### Brand Concierge peut-il effectuer des transactions spécifiques à l’entreprise ?

Les actions spécifiques à l’entreprise dépendent des intégrations et des fonctionnalités principales disponibles pour le concierge. Si le service requis n’est pas disponible par le biais d’une intégration existante, une assistance technique est nécessaire pour le connecter via une API, un MCP ou une intégration d’agent telle que A2A. Configurez les compétences appropriées pour utiliser cette intégration. L’ajout d’une instruction d’annulation ou de remboursement seul ne crée pas la fonctionnalité principale ou n’établit pas la prise en charge native de cette transaction. Voir [Fonctionnalités et limites](skills-and-integrations.md#capabilities-and-limits-the-self-serve-boundary).

### Brand Concierge peut-il fonctionner en tant que système de génération augmentée par récupération (RAG) sur mon contenu et mes données ?

Oui. Brand Concierge crée une couche RAG à partir des connaissances qu’il ingère. Lorsqu’une source de connaissances est créée à partir d’URL ou d’un plan de site, Brand Concierge gratte le contenu et crée une base de données vectorielle en arrière-plan.

### Ai-je besoin d’autres produits Adobe ?

Non, mais ils améliorent les performances :

| Option d’intégration | Fonctionnalités |
|-------------------|--------------|
| **Autonome** | Fonctionne avec votre catalogue de produits et votre contenu. |
| **Avec Adobe Experience Platform** | Profils client unifiés<br>Personnalisation avancée<br>Cohérence cross-canal |
| **Avec Adobe Commerce** | Inventaire en temps réel<br>Historique des commandes<br>Intégration du panier |
| **Avec Adobe Experience Manager** | Gestion de contenu<br>Mises à jour dynamiques<br>Prise en charge multisite |

### Comment fonctionne l’intégration d’Adobe Commerce et prend-elle en charge Commerce en tant que PaaS ?

Brand Concierge se connecte à Adobe Commerce via le protocole MCP (Model Context Protocol) d’Adobe Commerce. Cela inclut une prise en charge native pour les clients qui exécutent Commerce en tant que PaaS, couvrant un large éventail de cas d’utilisation de base en libre-service ; des variations plus complexes ou personnalisées peuvent nécessiter un travail supplémentaire en arrière-plan.

### Brand Concierge prend-il en charge les achats autres que la navigation dans les catalogues et les recommandations ?

Brand Concierge prend en charge la découverte de produits et l’ajout de produits à un panier par le biais de l’intégration native Adobe Commerce MCP (Model Context Protocol). Les compétences appropriées et l’intégration de Commerce MCP doivent être configurées pour le déploiement. Le passage en caisse est une amélioration prévue ultérieurement.

### Que se passe-t-il si mon site n’est pas sur Adobe ?

Brand Concierge fonctionne avec n’importe quelle plateforme. JavaScript SDK s’intègre à n’importe quel site web et les SDK mobiles fonctionnent avec n’importe quel serveur principal d’application.

### Comment fonctionne la remise de l’agent ?

Lorsque la remise de l’agent est déclenchée, Brand Concierge transmet à l’agent l’historique complet des conversations, le profil et l’ID du client, l’intention identifiée, les détails des produits abordés et toutes les tentatives de résolution. Cela garantit que les agents disposent d’un contexte complet et peuvent poursuivre la conversation en toute simplicité, sans que les clients aient à répéter les informations.

### Puis-je prendre en charge plusieurs langues ?

Brand Concierge prend en charge 10 langues de réponse par texte : anglais, espagnol, français, allemand, italien, portugais brésilien, chinois simplifié, chinois traditionnel, japonais et coréen. Select le langage de réponse lors de la création du concierge. Cette liste décrit les réponses textuelles, et non la prise en charge du langage vocal. Voir [Fonctionnalités multilingues](../getting-started/multilingual-capabilities.md).

### Puis-je effectuer le suivi des événements personnalisés de Brand Concierge dans mes propres analyses ?

Oui. Le concierge expose les fonctions de rappel côté client qui se déclenchent lorsqu’un visiteur ou une visiteuse y participe. C’est donc à vous de choisir les événements que vous choisissez de déclencher ou de suivre.
