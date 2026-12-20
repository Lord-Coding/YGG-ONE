# TODO --- YGG One

> **Projet :** YGG One / YGG Control Center\
> **Objectif :** construire progressivement la plateforme centrale de
> gestion de l'écosystème YGG.\
> **Approche :** commencer par le frontend web, stabiliser les
> fondations, puis intégrer le backend et les services externes.\
> **Légende :** `[ ]` À faire · `[x]` Terminé · `[~]` En cours · `[!]` À
> vérifier

------------------------------------------------------------------------

## 0. État initial du projet

-   [x] Créer le projet Next.js `ygg-one`.
-   [x] Utiliser le dossier source `src/`.
-   [x] Activer ESLint.
-   [x] Activer React Compiler.
-   [ ] Vérifier la configuration initiale de Next.js et les scripts
    npm.
-   [ ] Vérifier qu'un seul gestionnaire de paquets est utilisé dans le
    projet.
-   [ ] Initialiser shadcn/ui avec **Base UI**.
-   [ ] Choisir le preset **Nova --- Lucide / Geist**.
-   [ ] Vérifier que shadcn utilise bien `src/components/ui`.
-   [ ] Vérifier le fonctionnement de Tailwind CSS et des alias
    TypeScript.

------------------------------------------------------------------------

# PRIORITÉ 0 --- Fondations indispensables

Ces tâches doivent être terminées avant de développer les pages métier.

## 1. Stabiliser l'environnement frontend

-   [ ] Vérifier `package.json` et les versions des dépendances.
-   [ ] Vérifier `next.config.ts`.
-   [ ] Vérifier `tsconfig.json` et l'alias `@/*`.
-   [ ] Vérifier `eslint.config.mjs` et les règles de qualité.
-   [ ] Vérifier `src/app/globals.css`.
-   [ ] Vérifier le fonctionnement du React Compiler.
-   [ ] Définir les conventions de nommage des fichiers, composants,
    hooks et fonctions.
-   [ ] Définir les règles d'importation et les frontières entre
    fonctionnalités.
-   [ ] Configurer les scripts `dev`, `build`, `start`, `lint` et
    `typecheck`.
-   [ ] Vérifier que `npm run build` fonctionne sans erreur.

## 2. Installer et configurer les dépendances frontend de base

-   [ ] Initialiser shadcn/ui.
-   [ ] Installer les composants shadcn nécessaires au socle : Button,
    Card, Input, Label, Badge, Separator, Skeleton et Tooltip.
-   [ ] Installer/configurer Lucide React.
-   [ ] Installer TanStack Query.
-   [ ] Créer le `QueryProvider`.
-   [ ] Définir les options par défaut de TanStack Query.
-   [ ] Installer Zustand.
-   [ ] Définir une convention pour les stores Zustand.
-   [ ] Ne pas dupliquer dans Zustand les données déjà gérées par
    TanStack Query.
-   [ ] Ajouter Sonner lorsque les notifications visuelles seront
    nécessaires.
-   [ ] Ajouter React Hook Form et Zod au moment de développer les
    formulaires complexes.
-   [ ] Ajouter TanStack Table et Recharts au moment de développer les
    tableaux et graphiques.

## 3. Définir le design system YGG

-   [ ] Définir l'identité visuelle de YGG One.
-   [ ] Définir les couleurs principales, secondaires, neutres et
    sémantiques.
-   [ ] Définir les thèmes clair et sombre.
-   [ ] Définir les polices et les échelles typographiques.
-   [ ] Définir les espacements, rayons, bordures et ombres.
-   [ ] Définir les états : hover, focus, active, disabled, loading et
    error.
-   [ ] Définir les règles responsive : desktop, tablette et mobile.
-   [ ] Définir les règles d'accessibilité et de navigation clavier.
-   [ ] Personnaliser les tokens CSS de shadcn dans `globals.css`.
-   [ ] Créer une page interne de démonstration des composants et
    tokens.

## 4. Mettre en place la structure frontend

-   [ ] Créer l'organisation `features/` par domaine fonctionnel.
-   [ ] Créer les dossiers `components/`, `hooks/`, `lib/`,
    `providers/`, `stores/` et `types/`.
-   [ ] Définir ce qui relève de `components/shared` et de chaque
    `features/*`.
-   [ ] Définir les conventions Server Components / Client Components.
-   [ ] Définir une stratégie de gestion des erreurs et des états de
    chargement.
-   [ ] Définir une stratégie de gestion des routes protégées, à
    connecter à l'authentification ultérieurement.

Structure cible indicative :

``` text
src/
├── app/
│   ├── (public)/
│   ├── (auth)/
│   └── (dashboard)/
├── components/
│   ├── ui/
│   ├── layout/
│   └── shared/
├── features/
│   ├── dashboard/
│   ├── workspaces/
│   ├── projects/
│   ├── applications/
│   ├── integrations/
│   ├── deployments/
│   ├── monitoring/
│   ├── logs/
│   ├── resources/
│   ├── notifications/
│   ├── automations/
│   └── settings/
├── hooks/
├── lib/
├── providers/
├── stores/
└── types/
```

------------------------------------------------------------------------

# PRIORITÉ 1 --- Expérience principale et navigation

## 5. Concevoir le layout général de YGG One

-   [ ] Créer le layout principal du dashboard.
-   [ ] Créer la sidebar de navigation.
-   [ ] Créer le header supérieur.
-   [ ] Créer le contenu principal avec une largeur et des espacements
    cohérents.
-   [ ] Créer le sélecteur de workspace.
-   [ ] Créer le sélecteur de projet.
-   [ ] Créer le menu du profil utilisateur.
-   [ ] Ajouter les raccourcis vers les actions principales.
-   [ ] Ajouter le centre de notifications et son compteur.
-   [ ] Ajouter le fil d'Ariane lorsque nécessaire.
-   [ ] Gérer la sidebar réduite/étendue.
-   [ ] Concevoir la navigation mobile/tablette.
-   [ ] Gérer les états actifs et les permissions d'affichage des
    éléments de navigation.
-   [ ] Vérifier la navigation clavier et l'accessibilité.

## 6. Concevoir les pages publiques et d'authentification

-   [ ] Page de connexion.
-   [ ] Page d'inscription, si l'inscription publique est retenue.
-   [ ] Page de récupération/réinitialisation du mot de passe.
-   [ ] Page de vérification d'adresse e-mail, si nécessaire.
-   [ ] Page d'accès refusé.
-   [ ] Page 404.
-   [ ] Page d'erreur générale.
-   [ ] Page de maintenance ou d'indisponibilité.

> L'intégration réelle de Better Auth viendra après un POC validant son
> fonctionnement avec Next.js, NestJS, les cookies et les sessions.

## 7. Concevoir le dashboard global

-   [ ] Créer la page d'accueil du dashboard.
-   [ ] Afficher une vue synthétique des workspaces.
-   [ ] Afficher les projets récents et favoris.
-   [ ] Afficher l'état des applications et services.
-   [ ] Afficher les derniers déploiements.
-   [ ] Afficher les alertes et notifications importantes.
-   [ ] Afficher les dernières activités.
-   [ ] Afficher les indicateurs de ressources et de coûts disponibles.
-   [ ] Ajouter les actions rapides.
-   [ ] Prévoir les états vide, chargement, erreur et données
    indisponibles.
-   [ ] Permettre de filtrer ou changer le périmètre : global,
    workspace, projet.

------------------------------------------------------------------------

# PRIORITÉ 2 --- Domaines fonctionnels principaux

## 8. Workspace Center

### Pages

-   [ ] Liste des workspaces.
-   [ ] Détail d'un workspace.
-   [ ] Création d'un workspace.
-   [ ] Modification des informations d'un workspace.
-   [ ] Paramètres d'un workspace.

### Composants

-   [ ] WorkspaceCard.
-   [ ] WorkspaceSelector.
-   [ ] WorkspaceForm.
-   [ ] WorkspaceOverview.
-   [ ] WorkspaceProjectsList.
-   [ ] WorkspaceStats.

### Règles à respecter

-   [ ] Prévoir un workspace personnel distinct du workspace YGG-Works.
-   [ ] Autoriser un workspace parent à regrouper des workspaces
    enfants.
-   [ ] Agréger les données des enfants sans dupliquer les ressources ou
    les coûts.
-   [ ] Un projet ne doit appartenir qu'à un seul workspace parent à la
    fois.
-   [ ] Prévoir le détachement et le déplacement d'un projet avec
    confirmation.

## 9. Project Center

### Pages

-   [ ] Liste des projets.
-   [ ] Création d'un projet.
-   [ ] Import d'un dépôt GitHub.
-   [ ] Vue d'ensemble d'un projet.
-   [ ] Paramètres et informations du projet.
-   [ ] Historique des activités du projet.

### Composants

-   [ ] ProjectCard.
-   [ ] ProjectTable.
-   [ ] ProjectForm.
-   [ ] ProjectStatusBadge.
-   [ ] ProjectCategoryBadge.
-   [ ] ProjectSelector.
-   [ ] ProjectOverview.
-   [ ] ProjectActivityTimeline.
-   [ ] RepositoryAssociation.

### Règles à respecter

-   [ ] Distinguer projet, application/service et dépôt Git.
-   [ ] Autoriser plusieurs applications dans un projet.
-   [ ] Autoriser un monorepo contenant plusieurs applications.
-   [ ] Ne pas supposer qu'un dépôt correspond à une seule application.
-   [ ] Prévoir les statuts : À planifier, En développement, En test, En
    production, En pause, Archivé.
-   [ ] Prévoir les catégories de projet retenues.
-   [ ] Ne pas inventer automatiquement une configuration de déploiement
    lors d'un import GitHub.

## 10. Application & Service Center

### Pages

-   [ ] Liste des applications/services d'un projet.
-   [ ] Détail d'une application/service.
-   [ ] Création et modification d'une application/service.
-   [ ] Paramètres d'une application/service.

### Composants

-   [ ] ApplicationCard.
-   [ ] ApplicationForm.
-   [ ] ApplicationOverview.
-   [ ] ApplicationStatus.
-   [ ] ApplicationRepositoryList.
-   [ ] ApplicationEnvironmentList.

### Règles à respecter

-   [ ] Une application/service possède ses propres environnements et
    paramètres.
-   [ ] Prévoir les types : web, mobile, backend/API, worker, desktop et
    outil.
-   [ ] Permettre d'associer un ou plusieurs dépôts.
-   [ ] Agréger les données des applications au niveau du projet.

## 11. Integration Center

### Pages

-   [ ] Catalogue des fournisseurs.
-   [ ] Comptes connectés.
-   [ ] Détail d'un compte fournisseur.
-   [ ] Ressources détectées.
-   [ ] Association d'une ressource à un projet ou une application.
-   [ ] Historique des synchronisations.
-   [ ] Gestion des autorisations accordées.

### Composants

-   [ ] ProviderCard.
-   [ ] ProviderStatusBadge.
-   [ ] ConnectedAccountCard.
-   [ ] ConnectionStatus.
-   [ ] ResourceAssociationDialog.
-   [ ] PermissionList.
-   [ ] SyncHistory.
-   [ ] SyncButton.

### Fournisseurs prévus

-   [ ] GitHub.
-   [ ] Vercel.
-   [ ] Railway.
-   [ ] Expo EAS.
-   [ ] Codemagic.
-   [ ] GitLab.
-   [ ] Bitbucket.
-   [ ] LinkedIn.
-   [ ] Instagram.

### Règles à respecter

-   [ ] Autoriser plusieurs comptes pour un même fournisseur.
-   [ ] Distinguer fournisseur, compte, connexion, ressource et
    association.
-   [ ] Prévoir webhooks, polling de secours et synchronisation
    manuelle.
-   [ ] Afficher l'état, les permissions et la dernière synchronisation.
-   [ ] Isoler les erreurs d'un fournisseur des autres intégrations.
-   [ ] Ne jamais exposer les tokens au frontend.

## 12. Environment & Secrets Center

### Pages

-   [ ] Liste des environnements d'une application.
-   [ ] Détail d'un environnement.
-   [ ] Gestion des variables.
-   [ ] Prévisualisation de synchronisation.
-   [ ] Historique des opérations sur les variables.

### Composants

-   [ ] EnvironmentSelector.
-   [ ] EnvironmentCard.
-   [ ] EnvironmentStatus.
-   [ ] SecretVariableTable.
-   [ ] SecretVariableForm.
-   [ ] SecretRevealControl.
-   [ ] SyncDiffPreview.
-   [ ] SecretHistory.

### Règles de sécurité

-   [ ] Environnements logiques : Development, Staging et Production.
-   [ ] Isolation stricte des environnements.
-   [ ] Chiffrement côté serveur.
-   [ ] Affichage masqué par défaut.
-   [ ] Réauthentification avant révélation.
-   [ ] Audit des opérations sensibles.
-   [ ] Historique des métadonnées uniquement, jamais des anciennes
    valeurs.
-   [ ] Prévisualisation des ajouts, modifications et suppressions avant
    synchronisation.
-   [ ] Héritage des variables de projet uniquement de façon explicite.
-   [ ] Ne jamais exposer les valeurs dans les logs, erreurs ou exports.

## 13. Deployment Center

### Pages

-   [ ] Vue des déploiements.
-   [ ] Historique des builds.
-   [ ] Détail d'un build.
-   [ ] Détail d'un déploiement.
-   [ ] Historique des versions.
-   [ ] Configuration des paramètres de déploiement.

### Composants

-   [ ] DeploymentCard.
-   [ ] DeploymentTable.
-   [ ] DeploymentStatusBadge.
-   [ ] BuildStatus.
-   [ ] DeploymentTimeline.
-   [ ] DeploymentDetails.
-   [ ] EnvironmentDeploymentSelector.
-   [ ] RedeployButton.
-   [ ] RollbackConfirmationDialog.

### Règles à respecter

-   [ ] Afficher uniquement les actions réellement supportées par le
    fournisseur.
-   [ ] Confirmer les opérations sensibles.
-   [ ] Conserver l'identité du fournisseur et les références externes.
-   [ ] Ne pas présenter une opération comme réussie avant confirmation
    du fournisseur.

------------------------------------------------------------------------

# PRIORITÉ 3 --- Supervision et exploitation

## 14. Monitoring Center

### Pages

-   [ ] Vue globale de supervision.
-   [ ] Vue de supervision par projet.
-   [ ] Vue de supervision par application/service.
-   [ ] Détail de l'état d'une ressource.

### Composants

-   [ ] HealthStatusCard.
-   [ ] MonitoringOverview.
-   [ ] ProviderMetricCard.
-   [ ] ResourceStatus.
-   [ ] LastSyncIndicator.
-   [ ] MonitoringTimeline.

### Règles à respecter

-   [ ] Utiliser uniquement les données réellement exposées par les
    fournisseurs en V1.
-   [ ] Indiquer clairement les données indisponibles ou anciennes.
-   [ ] Ne pas afficher une donnée obsolète comme actuelle.
-   [ ] Ne pas inventer de disponibilité, de latence ou de métrique.

## 15. Logs Explorer

### Pages

-   [ ] Explorateur global de logs.
-   [ ] Explorateur par projet/application.
-   [ ] Détail d'une entrée de log.

### Composants

-   [ ] LogTable.
-   [ ] LogViewer.
-   [ ] LogFilters.
-   [ ] LogSeverityBadge.
-   [ ] LogSearch.
-   [ ] LogExportMenu.
-   [ ] LogAutoRefreshControl.

### Fonctionnalités

-   [ ] Logs de build, déploiement et runtime.
-   [ ] Actualisation automatique adaptative.
-   [ ] Filtres avancés.
-   [ ] Recherche textuelle.
-   [ ] Export CSV et TXT.
-   [ ] Rétention locale limitée à 30 jours pour les logs sélectionnés.
-   [ ] Masquage des secrets.
-   [ ] Pagination et gestion des limites API fournisseurs.

## 16. Resource & Cost Center

### Pages

-   [ ] Vue globale des ressources et coûts.
-   [ ] Vue par workspace.
-   [ ] Vue par projet.
-   [ ] Détail d'une ressource.
-   [ ] Gestion des budgets.
-   [ ] Historique des coûts.

### Composants

-   [ ] ResourceCard.
-   [ ] ResourceUsageChart.
-   [ ] CostOverview.
-   [ ] BudgetCard.
-   [ ] BudgetProgress.
-   [ ] CostHistoryChart.
-   [ ] UsageLimitIndicator.
-   [ ] CostAlertSettings.

### Règles à respecter

-   [ ] Devise d'affichage : XAF.
-   [ ] Conserver la devise originale du fournisseur.
-   [ ] Conserver la date et les métadonnées des conversions.
-   [ ] Historique de 90 jours.
-   [ ] Budgets globaux et par projet.
-   [ ] Alertes de seuil, augmentation inhabituelle, facturation et
    limites.
-   [ ] Ne pas compter deux fois une ressource partagée.
-   [ ] Afficher « indisponible » si le fournisseur ne fournit pas une
    donnée.

## 17. Notification Center

### Pages

-   [ ] Centre de notifications.
-   [ ] Détail ou redirection vers la ressource concernée.

### Composants

-   [ ] NotificationBell.
-   [ ] NotificationList.
-   [ ] NotificationItem.
-   [ ] NotificationFilters.
-   [ ] UnreadCounter.
-   [ ] MarkAllAsReadButton.

### Fonctionnalités

-   [ ] Notifications info, warning et critical.
-   [ ] Lu/non lu.
-   [ ] Filtres par projet, application et catégorie.
-   [ ] Tri chronologique.
-   [ ] Redirection vers la ressource concernée.
-   [ ] Distinguer les événements techniques des notifications
    utilisateur.
-   [ ] V1 : notifications dans le dashboard uniquement.

## 18. Automation Center

### Pages

-   [ ] Liste des automatisations prédéfinies.
-   [ ] Détail d'une automatisation.
-   [ ] Historique des exécutions.
-   [ ] Détail d'une exécution.
-   [ ] Gestion des demandes d'approbation.

### Composants

-   [ ] AutomationCard.
-   [ ] AutomationStatus.
-   [ ] ExecutionHistory.
-   [ ] ExecutionDetails.
-   [ ] ApprovalDialog.
-   [ ] AutomationLog.

### Règles à respecter

-   [ ] Pas de constructeur visuel de workflows en V1.
-   [ ] Automatisations prédéfinies uniquement.
-   [ ] Actions préautorisées exécutables automatiquement.
-   [ ] Actions sensibles soumises à approbation.
-   [ ] Historiser les exécutions et leurs résultats.

## 19. Command Center

### Pages

-   [ ] Centre d'actions global.
-   [ ] Actions disponibles par projet/application.
-   [ ] Historique des actions.

### Composants

-   [ ] QuickActionCard.
-   [ ] QuickActionMenu.
-   [ ] ActionConfirmationDialog.
-   [ ] ActionExecutionStatus.

### Fonctionnalités

-   [ ] Actions rapides de build et déploiement.
-   [ ] Redéploiement et rollback lorsque supportés.
-   [ ] Accès rapide aux logs et au monitoring.
-   [ ] Accès aux branches et commits lorsque disponibles.
-   [ ] Contrôle des permissions avant exécution.
-   [ ] Confirmation des actions sensibles.

## 20. Audit Center

### Pages

-   [ ] Journal d'audit global.
-   [ ] Journal d'audit par ressource.
-   [ ] Détail d'une opération auditée.

### Composants

-   [ ] AuditTable.
-   [ ] AuditFilters.
-   [ ] AuditEventDetails.
-   [ ] AuditActorBadge.

### Règles à respecter

-   [ ] Auditer les opérations importantes : authentification,
    intégrations, projets, secrets, déploiements, automatisations,
    budgets et synchronisations.
-   [ ] Enregistrer acteur, action, ressource, date UTC et résultat.
-   [ ] Ne jamais enregistrer mots de passe, tokens, secrets ou clés de
    chiffrement.
-   [ ] Distinguer les journaux d'audit des logs techniques.

------------------------------------------------------------------------

# PRIORITÉ 4 --- Sécurité, qualité et mise en production

## 21. Authentification et autorisation

-   [ ] Réaliser un POC Better Auth avec Next.js et NestJS.
-   [ ] Tester les sessions et cookies sécurisés.
-   [ ] Tester CORS et CSRF selon le déploiement retenu.
-   [ ] Tester inscription, connexion, déconnexion et révocation.
-   [ ] Définir la stratégie de renouvellement et d'expiration des
    sessions.
-   [ ] Implémenter les Guards NestJS.
-   [ ] Implémenter les policies d'autorisation.
-   [ ] Vérifier les droits côté backend pour chaque opération sensible.
-   [ ] Prévoir l'architecture multi-utilisateur future sans développer
    les équipes en V1.

## 22. Sécurité applicative

-   [ ] Définir la politique de gestion des secrets applicatifs.
-   [ ] Chiffrer les tokens fournisseurs côté serveur.
-   [ ] Définir la gestion et la rotation des clés de chiffrement.
-   [ ] Sécuriser les webhooks et vérifier leurs signatures.
-   [ ] Ajouter des limites de débit aux endpoints sensibles.
-   [ ] Valider les entrées côté serveur.
-   [ ] Protéger les endpoints contre les accès inter-workspaces non
    autorisés.
-   [ ] Masquer les données sensibles dans les logs.
-   [ ] Prévoir les en-têtes de sécurité et une politique CSP adaptée.
-   [ ] Auditer les dépendances et corriger les vulnérabilités.
-   [ ] Ne jamais committer de fichier `.env` contenant des secrets.

## 23. Tests et qualité

-   [ ] Tests unitaires des services métier.
-   [ ] Tests des contrôleurs et endpoints API.
-   [ ] Tests des permissions et de l'isolation des workspaces.
-   [ ] Tests des opérations sur les secrets.
-   [ ] Tests des adaptateurs fournisseurs.
-   [ ] Tests des composants frontend importants.
-   [ ] Tests de parcours critiques avec Playwright.
-   [ ] Tests des migrations de base de données.
-   [ ] Vérification TypeScript et ESLint en CI.
-   [ ] Vérification du build avant déploiement.

## 24. Déploiement et exploitation

-   [ ] Créer le projet Railway.
-   [ ] Déployer Next.js depuis `apps/web`.
-   [ ] Déployer NestJS depuis `apps/api`.
-   [ ] Provisionner PostgreSQL.
-   [ ] Configurer les domaines personnalisés.
-   [ ] Configurer les variables d'environnement par service.
-   [ ] Configurer les communications privées entre services.
-   [ ] Configurer les migrations Prisma au déploiement.
-   [ ] Configurer les sauvegardes PostgreSQL.
-   [ ] Tester une restauration de sauvegarde.
-   [ ] Configurer les contrôles de santé.
-   [ ] Configurer les logs et alertes d'exploitation.
-   [ ] Prévoir staging et production.
-   [ ] Documenter la procédure de retour à une version précédente.
-   [ ] Vérifier les coûts et limites de ressources Railway.

------------------------------------------------------------------------

# PRIORITÉ 5 --- Évolutions après la V1

## 25. Machine Center et agent local

-   [ ] Concevoir la page des machines connectées.
-   [ ] Concevoir le détail d'une machine.
-   [ ] Concevoir l'état de connexion de l'agent.
-   [ ] Concevoir les permissions par machine et dossier.
-   [ ] Concevoir l'historique des opérations locales.
-   [ ] Développer l'agent Windows.
-   [ ] Sécuriser la connexion sortante de l'agent.
-   [ ] Ajouter une liste blanche des opérations autorisées.
-   [ ] Exiger une approbation pour les opérations sensibles.
-   [ ] Prévoir ultérieurement Linux et plusieurs machines.

## 26. Collaboration et multi-utilisateurs

-   [ ] Ajouter les membres et invitations.
-   [ ] Concevoir les rôles et permissions avancés.
-   [ ] Ajouter les espaces d'organisation/client.
-   [ ] Ajouter la gestion des accès par workspace.
-   [ ] Ajouter les préférences et profils utilisateurs avancés.

## 27. Évolutions fonctionnelles

-   [ ] Ajouter des vérifications HTTP indépendantes.
-   [ ] Ajouter la surveillance de disponibilité et de latence.
-   [ ] Ajouter un constructeur visuel de workflows.
-   [ ] Ajouter les notifications e-mail et push.
-   [ ] Étudier la gestion des bases de données externes.
-   [ ] Ajouter des rapports et exports avancés.
-   [ ] Étudier une interface mobile dédiée si le besoin se confirme.

------------------------------------------------------------------------

# Pages à prévoir --- Inventaire global

  Domaine             Pages principales
  ------------------- ------------------------------------------------------
  Auth                Connexion, inscription, récupération
  Dashboard           Vue globale
  Workspaces          Liste, détail, création, paramètres
  Projects            Liste, création, détail, paramètres
  Applications        Liste, détail, configuration
  Integrations        Catalogue, comptes, ressources, synchronisations
  Environments        Environnements et variables
  Deployments         Liste, détails, builds, historique
  Monitoring          Vue globale et vues par ressource
  Logs                Explorateur et détail
  Resources & Costs   Vue globale, budgets, historique
  Notifications       Centre de notifications
  Automations         Liste, détails, exécutions, approbations
  Command Center      Actions rapides et historique
  Audit               Journal et détails
  Settings            Profil, préférences, sécurité, paramètres plateforme
  Machines            Machines et agent local (évolution)

# Composants transversaux à concevoir

-   [ ] `AppSidebar`
-   [ ] `AppHeader`
-   [ ] `MobileNavigation`
-   [ ] `WorkspaceSwitcher`
-   [ ] `ProjectSwitcher`
-   [ ] `Breadcrumbs`
-   [ ] `UserMenu`
-   [ ] `NotificationBell`
-   [ ] `GlobalSearch`
-   [ ] `PageHeader`
-   [ ] `PageContainer`
-   [ ] `DataTable`
-   [ ] `DataTableToolbar`
-   [ ] `FilterBar`
-   [ ] `SearchInput`
-   [ ] `DateRangePicker`
-   [ ] `StatusBadge`
-   [ ] `EmptyState`
-   [ ] `ErrorState`
-   [ ] `LoadingState`
-   [ ] `ConfirmDialog`
-   [ ] `FormField`
-   [ ] `CopyButton`
-   [ ] `CodeBlock`
-   [ ] `TimeAgo`
-   [ ] `ProviderLogo`
-   [ ] `EnvironmentBadge`
-   [ ] `PermissionGuard` (présentation uniquement ; la sécurité réelle
    reste côté API)

# Documentation à maintenir

-   [ ] `README.md` --- présentation et installation.
-   [ ] `TODO.md` --- suivi des tâches.
-   [ ] `docs/architecture/TECHNICAL_ARCHITECTURE.md` --- architecture
    technique.
-   [ ] `docs/architecture/FUNCTIONAL_ARCHITECTURE.md` --- architecture
    fonctionnelle.
-   [ ] `docs/architecture/DATABASE.md` --- modèle de données.
-   [ ] `docs/architecture/SECURITY.md` --- règles de sécurité.
-   [ ] `docs/api/API_CONVENTIONS.md` --- conventions API.
-   [ ] `docs/decisions/` --- décisions architecturales (ADR).
-   [ ] Documenter les procédures locales et de déploiement.

------------------------------------------------------------------------

## Définition de « terminé »

Une tâche ne doit être cochée que lorsque :

1.  Le comportement attendu fonctionne.
2.  Les états de chargement, d'erreur et de données vides sont traités
    lorsqu'ils s'appliquent.
3.  Le responsive et l'accessibilité ont été vérifiés pour les
    interfaces concernées.
4.  Le typage et ESLint ne signalent pas de problème.
5.  Les tests pertinents passent.
6.  La documentation est mise à jour lorsque la tâche modifie
    l'architecture ou les procédures.

> **Règle de pilotage :** terminer les tâches d'une priorité avant de
> passer à la suivante, sauf dépendance technique justifiant un autre
> ordre. Les éléments des priorités 2 à 5 constituent la feuille de
> route fonctionnelle ; ils ne doivent pas tous être développés avant la
> première version utilisable.
