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

Le serveur héberge Active Directory Domain Services et la zone DNS du domaine. Le client Windows 11 est joint au domaine et utilise le contrôleur de domaine comme serveur DNS.

### Organisation Active Directory

Une unité d'organisation `Promotions` regroupe cinq sous-unités :

- `Basilic`
- `Heimdall`
- `Licorne`
- `Volva`
- `Zinc`

Les comptes utilisateurs sont placés dans l'unité correspondant à leur promotion. Des groupes de sécurité globaux sont créés pour organiser les appartenances, notamment `GS_PromoBasilic`, `GS_PromoHeimdall`, `GS_PromoLicorne`, `GS_PromoVolva` et `GS_PromoZinc`.

La capture des groupes montre également le groupe `GS_Promotions`. Les appartenances affichées sont celles de l'environnement au moment de la capture.

---

## 2. DNS et résolution du domaine

La zone de recherche directe `oclock.lan` est présente sur `SRV-DC01`. La capture DNS montre notamment :

- l'enregistrement du contrôleur de domaine `srv-dc01` vers `10.0.0.10` ;
- l'enregistrement du poste `CLI-W11-01` vers `10.0.0.101` ;
- les enregistrements associés aux services Active Directory ;
- une zone de recherche inversée `0.0.10.in-addr.arpa`.

Le DNS du poste client doit pointer vers le DNS du domaine afin de permettre la découverte du contrôleur et les opérations liées à Active Directory.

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

### Permissions NTFS et partage

Les captures de permissions portent notamment sur le dossier `R:\Partages\Commun_PromoVolva`. Elles montrent la présence du groupe `GS_PromoVolva`, du compte administrateur utilisé pendant l'atelier et des groupes système / administrateurs.

Les autorisations NTFS contrôlent les droits sur le dossier et son contenu. Les autorisations de partage constituent un second niveau de contrôle lors d'un accès par le réseau. Les deux couches doivent être cohérentes : les droits effectifs sur un accès SMB résultent de leur combinaison.

**Périmètre de la preuve :** les captures fournies illustrent la configuration de l'espace Volva. Elles ne constituent pas, à elles seules, une preuve détaillée de toutes les ACL de chacun des cinq dossiers.

---

## 4. Stratégies de groupe (GPO)

La console de gestion des stratégies montre notamment :

- `GP_Mappage_Promo`, liée à l'OU `Promotions` ;
- `GP_Socle_Etudiants` ;
- des stratégies de fond d'écran par promotion, dont `GP_FondEcran_Volva`, `GP_FondEcran_Licorne`, `GP_FondEcran_Basilic`, `GP_FondEcran_Heimdall` et `GP_FondEcran_Zinc`.

La stratégie `GP_Mappage_Promo` utilise les préférences utilisateur de mappage de lecteurs. La capture de configuration montre un mappage du partage `\\SRV-DC01\Commun_PromoVolva` vers le lecteur `E:`.

### Vérification côté client

Sur `CLI-W11-01`, la session de Bruce Lee (`b.lee@oclock.lan`) montre :

- le poste joint au domaine `oclock.lan` ;
- le fond d'écran appliqué ;
- le lecteur réseau `Commun_PromoVolva` monté en `E:`.

Le rapport de stratégie de groupe (`gpresult`) confirme que `GP_Mappage_Promo` est appliquée à l'utilisateur `OCLOCK\b.lee`, dont le compte se trouve dans l'OU `Volva`. Cette sortie confirme l'application de cette GPO pour cet utilisateur ; elle ne prouve pas à elle seule le fonctionnement de toutes les autres stratégies listées dans la console.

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

### Filtrage de fichiers

Un filtre actif utilisant le groupe de fichiers `Blocage_DIVX` est appliqué aux cinq dossiers de promotion. Le mode actif est configuré pour bloquer les fichiers correspondant à ce groupe.

La capture prouve la présence et le mode actif des filtres. Elle ne montre pas un essai d'enregistrement d'un fichier interdit depuis un poste client ; aucun résultat de test de blocage n'est donc revendiqué ici.

---

## 6. Vérifications réalisées et éléments de preuve

Les captures disponibles sont organisées autour des étapes suivantes :

| Fichier de capture | Élément documenté |
|---|---|
| `01-configuration-ip-serveur.png` | Configuration réseau de `SRV-DC01` |
| `02et03-renommage-serveur-mmanager.png` | Nom du serveur et appartenance au domaine |
| `04-structure-active-directory.png` | Domaine et OU des promotions |
| `05-utilisateurs-active-directory..png` | Comptes utilisateurs |
| `06-groupes-securite.png` | Groupes globaux et membres |
| `07-console-dns-zones.png` | Zone DNS directe et enregistrements |
| `08-disque-donnees-partagesetdossierpromo.png` | Volume R: et arborescence des dossiers |
| `09-permissions-ntfs.png` | Permissions NTFS du dossier Volva |
| `10-partages-reseau.png` | Autorisations du partage Volva |
| `11-console-gestion-gpo.png` | GPO et liens aux unités d'organisation |
| `12-gpo-mappage-lecteurs.png` | Préférence de mappage de lecteur |
| `13-configmappage.png` | Paramètres du lecteur réseau |
| `14-configuration-quotaetrolefsrmetappli.png` | Cinq quotas FSRM de 30 Go |
| `15-filtrage-fichiers-fsrmetappli.png` | Filtres actifs `Blocage_DIVX` |
| `16-resultat-gpo-client.png` | Résultat côté Windows 11 : session, fond d'écran et lecteur E: |
| `17-verification-identite-domaine.png` | Identité complète de l'utilisateur dans le domaine |
| `18-validation-acces-utilisateursmoi.png` | Vérification d'identité de la session utilisée |
| `19-resultatGPresult.png` | Rapport RSoP : `GP_Mappage_Promo` appliquée à `OCLOCK\b.lee` |

Les captures sont des éléments de preuve de configuration et de vérification. Lorsqu'une capture ne montre pas un test fonctionnel complet, le README le précise au lieu de présenter le résultat comme acquis.

---

## 7. Pistes d'amélioration

Pour aller plus loin dans un environnement réel, plusieurs points mériteraient d'être approfondis :

- tester explicitement les accès autorisés et refusés avec plusieurs comptes de promotions ;
- vérifier le blocage effectif d'un fichier correspondant au filtre FSRM depuis un poste client ;
- documenter les seuils et notifications de quota s'ils sont configurés ;
- compléter les vérifications des GPO de fond d'écran et de socle utilisateur avec des rapports `gpresult` dédiés ;
- formaliser une stratégie de sauvegarde et de restauration des données partagées et de l'annuaire.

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


## Galerie des captures

Les captures originales sont conservées dans le dossier [`screenshots/`](screenshots/). Elles sont affichées ci-dessous pour permettre une consultation directe depuis le dépôt.

### 01 — 01-configuration-ip-serveur.png

![01-configuration-ip-serveur.png](screenshots/01-configuration-ip-serveur.png)

### 02 — 02et03-renommage-serveur-mmanager.png

![02et03-renommage-serveur-mmanager.png](screenshots/02et03-renommage-serveur-mmanager.png)

### 03 — 04-structure-active-directory.png

![04-structure-active-directory.png](screenshots/04-structure-active-directory.png)

### 04 — 05-utilisateurs-active-directory..png

![05-utilisateurs-active-directory..png](screenshots/05-utilisateurs-active-directory..png)

### 05 — 06-groupes-securite.png

![06-groupes-securite.png](screenshots/06-groupes-securite.png)

### 06 — 07-console-dns-zones.png

![07-console-dns-zones.png](screenshots/07-console-dns-zones.png)

### 07 — 08-disque-donnees-partagesetdossierpromo.png

![08-disque-donnees-partagesetdossierpromo.png](screenshots/08-disque-donnees-partagesetdossierpromo.png)

### 08 — 09-permissions-ntfs.png

![09-permissions-ntfs.png](screenshots/09-permissions-ntfs.png)

### 09 — 10-partages-reseau.png

![10-partages-reseau.png](screenshots/10-partages-reseau.png)

### 10 — 11-console-gestion-gpo.png

![11-console-gestion-gpo.png](screenshots/11-console-gestion-gpo.png)

### 11 — 12-gpo-mappage-lecteurs.png

![12-gpo-mappage-lecteurs.png](screenshots/12-gpo-mappage-lecteurs.png)

### 12 — 13-configmappage.png

![13-configmappage.png](screenshots/13-configmappage.png)

### 13 — 14-configuration-quotaetrolefsrmetappli.png

![14-configuration-quotaetrolefsrmetappli.png](screenshots/14-configuration-quotaetrolefsrmetappli.png)

### 14 — 15-filtrage-fichiers-fsrmetappli.png

![15-filtrage-fichiers-fsrmetappli.png](screenshots/15-filtrage-fichiers-fsrmetappli.png)

### 15 — 16-resultat-gpo-client.png

![16-resultat-gpo-client.png](screenshots/16-resultat-gpo-client.png)

### 16 — 17-verification-identite-domaine.png

![17-verification-identite-domaine.png](screenshots/17-verification-identite-domaine.png)

### 17 — 18-validation-acces-utilisateursmoi.png

![18-validation-acces-utilisateursmoi.png](screenshots/18-validation-acces-utilisateursmoi.png)

### 18 — 19-resultatGPresult.png

![19-resultatGPresult.png](screenshots/19-resultatGPresult.png)
