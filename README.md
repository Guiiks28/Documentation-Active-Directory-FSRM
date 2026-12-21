# Active Directory, DNS, GPO et gestion des fichiers avec FSRM

Mise en place d'un environnement Windows Server / Windows 11 pour centraliser l'authentification, organiser les comptes par promotion, contrôler l'accès aux espaces de fichiers et appliquer des stratégies de groupe.

> **Contexte :** atelier pratique réalisé dans un environnement de laboratoire VMware. Le domaine et les noms d'organisations utilisés sont fictifs. Ce dépôt documente les configurations et vérifications visibles dans les captures de l'atelier.

---

## 1. Architecture du laboratoire

| Élément | Configuration observée |
|---|---|
| Contrôleur de domaine | `SRV-DC01` |
| Domaine Active Directory | `oclock.lan` |
| Adresse IPv4 du serveur | `10.0.0.10/16` |
| Passerelle du serveur | `10.0.0.1` |
| DNS configuré sur le serveur | `127.0.0.1` |
| Poste client | `CLI-W11-01` |
| Adresse IPv4 du client | `10.0.0.101` |
| Volume de données | `R:\` — Promotions Entreprise |
| Répertoire des partages | `R:\Partages` |

![Configuration IPv4 du contrôleur de domaine](screenshots/01-configuration-ip-serveur.png)


Le serveur héberge Active Directory Domain Services et la zone DNS du domaine. Le client Windows 11 est joint au domaine et utilise le contrôleur de domaine comme serveur DNS.

![Nom et configuration du serveur](screenshots/02et03-renommage-serveur-mmanager.png)


### Organisation Active Directory

Une unité d'organisation `Promotions` regroupe cinq sous-unités :

- `Basilic`
- `Heimdall`
- `Licorne`
- `Volva`
- `Zinc`


![Structure des unités d'organisation Active Directory](screenshots/04-structure-active-directory.png)

Les comptes utilisateurs sont placés dans l'unité correspondant à leur promotion. Des groupes de sécurité globaux sont créés pour organiser les appartenances, notamment `GS_PromoBasilic`, `GS_PromoHeimdall`, `GS_PromoLicorne`, `GS_PromoVolva` et `GS_PromoZinc`.

La capture des groupes montre également le groupe `GS_Promotions`. Les appartenances affichées sont celles de l'environnement au moment de la capture.

### Organisation des groupes selon le modèle AGDLP

L'organisation des droits s'appuie sur le principe **AGDLP** (*Accounts → Global groups → Domain Local groups → Permissions*) :

1. **Accounts :** les comptes utilisateurs sont créés dans Active Directory et placés dans leur OU de promotion.
2. **Global groups :** les utilisateurs sont regroupés selon leur appartenance, par exemple dans `GS_PromoVolva`.
3. **Domain Local groups :** les groupes globaux sont destinés à être imbriqués dans des groupes locaux de domaine représentant les droits à accorder, par exemple `GL_etudiant_volva_RW` ou `GL_formateur_promo_RW`.
4. **Permissions :** les groupes locaux de domaine sont utilisés dans les autorisations NTFS et SMB des dossiers partagés.

Cette séparation distingue l'appartenance des utilisateurs (groupes globaux) de l'attribution des droits sur les ressources (groupes locaux de domaine). Elle facilite l'évolution des accès sans devoir modifier directement les ACL pour chaque utilisateur.

La capture suivante montre l'imbrication du groupe global `GS_Promotions` dans le groupe local de domaine `GL_formateur_promo_RW`, depuis l'onglet **Membres** des propriétés du groupe local de domaine. Elle apporte la preuve de cette étape d'imbrication dans le modèle AGDLP.

![Imbrication du groupe global GS_Promotions dans le groupe local de domaine GL_formateur_promo_RW](screenshots/23-imbrication-groupes-agdlp.png)

Les captures des groupes, de cette imbrication et des autorisations NTFS/SMB illustrent les différentes étapes de la gestion des accès : comptes, groupes globaux, groupes locaux de domaine, puis attribution des permissions sur les ressources.

![Comptes utilisateurs Active Directory](screenshots/05-utilisateurs-active-directory..png)


![Groupes de sécurité et appartenances](screenshots/06-groupes-securite.png)


---

## 2. DNS et résolution du domaine

La zone de recherche directe `oclock.lan` est présente sur `SRV-DC01`. La capture DNS montre notamment :

- l'enregistrement du contrôleur de domaine `srv-dc01` vers `10.0.0.10` ;
- l'enregistrement du poste `CLI-W11-01` vers `10.0.0.101` ;
- les enregistrements associés aux services Active Directory ;
- une zone de recherche inversée `0.0.10.in-addr.arpa`.

Le DNS du poste client doit pointer vers le DNS du domaine afin de permettre la découverte du contrôleur et les opérations liées à Active Directory.

![Zone DNS et enregistrements du domaine](screenshots/07-console-dns-zones.png)


---

## 3. Espaces de stockage et droits d'accès

Un volume de données `R:\` est utilisé pour séparer les données partagées du système. Le répertoire `R:\Partages` contient un dossier par promotion :

| Dossier | Usage |
|---|---|
| `Commun_PromoBasilic` | Espace commun de la promotion Basilic |
| `Commun_PromoHeimdall` | Espace commun de la promotion Heimdall |
| `Commun_PromoLicorne` | Espace commun de la promotion Licorne |
| `Commun_PromoVolva` | Espace commun de la promotion Volva |
| `Commun_PromoZinc` | Espace commun de la promotion Zinc |

![Volume R et arborescence des dossiers partagés](screenshots/08-disque-donnees-partagesetdossierpromo.png)


### Permissions NTFS et partage

Les captures de permissions portent notamment sur le dossier `R:\Partages\Commun_PromoVolva`. Elles montrent la présence du groupe `GS_PromoVolva`, du compte administrateur utilisé pendant l'atelier et des groupes système / administrateurs.

Les autorisations NTFS contrôlent les droits sur le dossier et son contenu. Les autorisations de partage constituent un second niveau de contrôle lors d'un accès par le réseau. Les deux couches doivent être cohérentes : les droits effectifs sur un accès SMB résultent de leur combinaison.

**Périmètre de la preuve :** les captures fournies illustrent la configuration de l'espace Volva. Elles ne constituent pas, à elles seules, une preuve détaillée de toutes les ACL de chacun des cinq dossiers.

![Permissions NTFS du dossier Volva](screenshots/09-permissions-ntfs.png)


![Autorisations du partage réseau Volva](screenshots/10-partages-reseau.png)


---

## 4. Stratégies de groupe (GPO)

La console de gestion des stratégies montre notamment :

- `GP_Mappage_Promo`, liée à l'OU `Promotions` ;
- `GP_Socle_Etudiants` ;
- des stratégies de fond d'écran par promotion, dont `GP_FondEcran_Volva`, `GP_FondEcran_Licorne`, `GP_FondEcran_Basilic`, `GP_FondEcran_Heimdall` et `GP_FondEcran_Zinc`.

![Console de gestion des stratégies de groupe](screenshots/11-console-gestion-gpo.png)


La stratégie `GP_Mappage_Promo` utilise les préférences utilisateur de mappage de lecteurs. La capture de configuration montre un mappage du partage `\\SRV-DC01\Commun_PromoVolva` vers le lecteur `E:`.

![Paramétrage de la préférence de mappage de lecteurs](screenshots/12-gpo-mappage-lecteurs.png)


![Configuration du lecteur réseau E](screenshots/13-configmappage.png)


### Vérification côté client

Sur `CLI-W11-01`, la session de Bruce Lee (`b.lee@oclock.lan`) montre :

- le poste joint au domaine `oclock.lan` ;
- le fond d'écran appliqué ;
- le lecteur réseau `Commun_PromoVolva` monté en `E:`.

Le rapport de stratégie de groupe (`gpresult`) confirme que `GP_Mappage_Promo` est appliquée à l'utilisateur `OCLOCK\b.lee`, dont le compte se trouve dans l'OU `Volva`. Cette sortie confirme l'application de cette GPO pour cet utilisateur ; elle ne prouve pas à elle seule le fonctionnement de toutes les autres stratégies listées dans la console.

![Résultat des stratégies sur le poste Windows 11](screenshots/16-resultat-gpo-client.png)


![Vérification de l'identité de domaine](screenshots/17-verification-identite-domaine.png)


![Validation de la session utilisateur](screenshots/18-validation-acces-utilisateursmoi.png)


![Rapport gpresult de l'utilisateur b.lee](screenshots/19-resultat-gpresult.png)



### Stratégies de mot de passe et verrouillage des comptes

La stratégie **Default Domain Policy**, liée à la racine du domaine, définit les paramètres de mot de passe applicables aux comptes du domaine. Ce réglage est placé au niveau du domaine : une GPO liée uniquement à une OU ne définit pas la stratégie de mot de passe du domaine pour les comptes AD classiques.

Les paramètres visibles dans la stratégie sont les suivants :

| Paramètre | Valeur configurée |
|---|---:|
| Longueur minimale | 9 caractères |
| Exigences de complexité | Activées |
| Historique des mots de passe | 5 mots de passe mémorisés |
| Durée de vie maximale | 90 jours |
| Durée de vie minimale | 1 jour |

![Paramètres de stratégie de mot de passe dans Default Domain Policy](screenshots/20-gpo-mdp.png)

La vérification a été réalisée lors de la création d'un compte utilisateur : une tentative de définition d'un mot de passe ne respectant pas les exigences a été refusée par Active Directory. Cette capture confirme le contrôle des critères de mot de passe au moment de la création du compte.

![Refus d'un mot de passe ne respectant pas la stratégie](screenshots/21-creationutilisateur.png)

La stratégie de verrouillage de compte est également définie dans **Default Domain Policy**. La configuration visible prévoit un verrouillage après **10 tentatives d'ouverture de session infructueuses**, pour une durée de **10 minutes**, avec une réinitialisation du compteur après 10 minutes.

![Paramètres de verrouillage des comptes](screenshots/22-stratverouillagecompte.png)

Ces paramètres visent à ralentir les tentatives répétées d'authentification. La capture documente la configuration ; aucun test de déclenchement effectif du verrouillage n'est revendiqué dans cet atelier.

---

## 5. Gestion des quotas et filtrage avec FSRM

Le rôle **File Server Resource Manager (FSRM)** est utilisé pour encadrer l'utilisation des espaces de stockage.

### Quotas

La console FSRM montre cinq quotas **non conditionnels** de 30 Go, un sur chacun des dossiers de promotion :

- `R:\Partages\Commun_PromoBasilic`
- `R:\Partages\Commun_PromoHeimdall`
- `R:\Partages\Commun_PromoLicorne`
- `R:\Partages\Commun_PromoVolva`
- `R:\Partages\Commun_PromoZinc`

Chaque quota est donc défini individuellement sur le dossier correspondant. La capture montre leur limite de 30 Go et leur taux d'utilisation au moment de la prise de vue.

![Quotas FSRM appliqués aux dossiers de promotion](screenshots/14-configuration-quotaetrolefsrmetappli.png)


### Filtrage de fichiers

Un filtre actif utilisant le groupe de fichiers `Blocage_DIVX` est appliqué aux cinq dossiers de promotion. Le mode actif est configuré pour bloquer les fichiers correspondant à ce groupe.

La capture prouve la présence et le mode actif des filtres. Elle ne montre pas un essai d'enregistrement d'un fichier interdit depuis un poste client ; aucun résultat de test de blocage n'est donc revendiqué ici.

![Filtres de fichiers FSRM actifs](screenshots/15-filtrage-fichiers-fsrmetappli.png)

---

## Environnement

- VMware Workstation
- Windows Server
- Windows 11
- Active Directory Domain Services
- DNS
- Group Policy Management
- NTFS / partages SMB
- File Server Resource Manager (FSRM)

