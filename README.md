# Tutoriel complet pour l'Installation de Nextcloud AIO sur Ubuntu Server avec Docker

Si vous ne l'avez pas déjà fait, suivez ce guide pour paramétrer votre box internet : **[Tutoriel : Configurer votre Box pour Rendre Nextcloud Accessible de l'Extérieur](https://github.com/Cardiacman13/setup-box)**

Bienvenue dans ce tutoriel détaillé qui vous guidera pas à pas pour installer Nextcloud All-in-One (AIO) sur un serveur Ubuntu. Ce guide est conçu pour les débutants et couvre toutes les étapes nécessaires, y compris :

- La configuration du pare-feu UFW.
- L'activation des mises à jour de sécurité automatiques avec **unattended-upgrades**.
- L'utilisation de **Ubuntu Pro Livepatch** pour appliquer des correctifs de sécurité au noyau sans redémarrage.
- La modification du port SSH par défaut et la configuration de l'authentification par clé publique pour renforcer la sécurité.
- L'activation de diverses sécurités dans le conteneur Nextcloud AIO telles que le chiffrement ou l'authentification à deux facteurs (2FA).
- La configuration d'un second disque pour les sauvegardes avec BorgBackup.
- Une section dédiée à la maintenance du serveur.
- Comment effectuer une mise à niveau majeure de votre serveur Ubuntu.

## Pourquoi Installer Votre Propre Serveur Nextcloud ?
Avant de plonger dans les détails techniques, il est important de comprendre les avantages d'installer votre propre serveur Nextcloud :

**1. Vie Privée**
En hébergeant votre propre serveur, vous gardez le contrôle total sur vos données. Contrairement aux services proposés par les géants du web (Google, Apple, Facebook, Amazon, Microsoft), vos informations ne sont pas stockées sur des serveurs tiers. Cela protège votre vie privée en évitant le profilage, la publicité ciblée et l'utilisation commerciale de vos données personnelles sans votre consentement.

**2. Sécurité Renforcée**
Ce tutoriel met l'accent sur la sécurité à chaque étape. En tant qu'utilisateur individuel, vous êtes moins susceptible d'être la cible d'attaques sophistiquées menées par des États ou des groupes de hackers professionnels. En contrôlant vous-même les mesures de sécurité (pare-feu, mises à jour automatiques, authentification sécurisée), vous pouvez adapter votre défense pour qu'elle soit supérieure aux menaces potentielles.

**3. Personnalisation**
Nextcloud offre une flexibilité inégalée par rapport aux services comme Google Drive ou Office 365. Vous avez accès à une vaste gamme de modules et d'applications supplémentaires. Vous pouvez choisir d'activer ou non ces fonctionnalités pour simplifier votre interface selon vos besoins. De plus, vous contrôlez le nombre d'utilisateurs, les limites d'upload, et d'autres paramètres pour adapter le service exactement à vos exigences.

**4. Coût Avantageux**
Gérer votre propre serveur est très rentable, surtout si vous avez des besoins importants en stockage cloud (2 To ou plus). Les coûts se limitent essentiellement à l'électricité et au nom de domaine. Parfois, vous n'avez même pas besoin de payer pour un nom de domaine si votre fournisseur d'accès internet en propose un gratuitement, comme c'est le cas avec Free.

**5. Performance Optimale**
En hébergeant le serveur chez vous, vous bénéficiez de performances supérieures grâce à la proximité physique. Si vous utilisez un matériel performant comme un Intel NUC, vous surpasserez les performances des services en ligne qui utilisent souvent des ressources partagées et limitées (par exemple, deux cœurs d'un vieux processeur Xeon mutualisé entre plusieurs utilisateurs). Vous évitez ainsi les problèmes de latence et profitez d'une expérience utilisateur fluide et réactive.

## Table des Matières

1. [Prérequis](#prérequis)
2. [Étape 1 : Installation d'Ubuntu Server](#étape-1-installation-d-ubuntu-server)
   - [1.1 Télécharger Ubuntu Server](#1-1-télécharger-ubuntu-server)
   - [1.2 Créer un support d'installation](#1-2-créer-un-support-d-installation)
   - [1.3 Installer Ubuntu Server sur le NUC](#1-3-installer-ubuntu-server-sur-le-nuc)
3. [Étape 2 : Mettre à jour le système](#étape-2-mettre-à-jour-le-système)
4. [Étape 3 : Configurer le pare-feu UFW](#étape-3-configurer-le-pare-feu-ufw)
   - [3.1 Installer UFW](#3-1-installer-ufw)
   - [3.2 Configurer les règles du pare-feu](#3-2-configurer-les-règles-du-pare-feu)
   - [3.3 Activer le pare-feu](#3-3-activer-le-pare-feu)
5. [Étape 4 : Sécuriser SSH](#étape-4-sécuriser-ssh)
   - [4.1 Générer une paire de clés SSH](#4-1-générer-une-paire-de-clés-ssh)
   - [4.2 Copier la clé publique sur le serveur](#4-2-copier-la-clé-publique-sur-le-serveur)
   - [4.3 Tester la connexion SSH avec la clé](#4-3-tester-la-connexion-ssh-avec-la-clé)
   - [4.4 Modifier le port SSH et désactiver l'authentification par mot de passe](#4-4-modifier-le-port-ssh-et-désactiver-l-authentification-par-mot-de-passe)
   - [4.5 Vérifier la connexion SSH sur le nouveau port](#4-5-vérifier-la-connexion-ssh-sur-le-nouveau-port)
   - [4.6 Installer et configurer Fail2ban pour sécuriser SSH](#4-6-installer-et-configurer-fail2ban-pour-sécuriser-ssh)
6. [Étape 5 : Configurer les mises à jour automatiques de sécurité](#étape-5-configurer-les-mises-à-jour-automatiques-de-sécurité)
   - [5.1 Installer unattended-upgrades](#5-1-installer-unattended-upgrades)
   - [5.2 Configurer unattended-upgrades](#5-2-configurer-unattended-upgrades)
   - [5.3 Activer les mises à jour automatiques](#5-3-activer-les-mises-à-jour-automatiques)
   - [5.4 Tester la configuration](#5-4-tester-la-configuration)
   - [5.5 Consulter les journaux](#5-5-consulter-les-journaux)
   - [5.6 Planifier les mises à jour à une heure spécifique](#5-6-planifier-les-mises-à-jour-à-une-heure-spécifique)
7. [Étape 6 : Activer Ubuntu Pro Livepatch](#étape-6-activer-ubuntu-pro-livepatch)
8. [Étape 7 : Installer Docker](#étape-7-installer-docker)
9. [Étape 8 : Installer Nextcloud AIO](#étape-8-installer-nextcloud-aio)
   - [8.1 Lancer le conteneur maître AIO](#8-1-lancer-le-conteneur-maître-aio)
   - [8.2 Configurer Nextcloud AIO](#8-2-configurer-nextcloud-aio)
10. [Étape 9 : Configurer un Second Disque pour les Sauvegardes](#étape-9-configurer-un-second-disque-pour-les-sauvegardes)
    - [9.1 Importance d'un Second Disque pour les Sauvegardes](#9-1-importance-d-un-second-disque-pour-les-sauvegardes)
    - [9.2 Formater le Disque en ext4](#9-2-formater-le-disque-en-ext4)
    - [9.3 Monter le Disque via fstab](#9-3-monter-le-disque-via-fstab)
    - [9.4 Intégration avec BorgBackup](#9-4-intégration-avec-borgbackup)
11. [Étape 10 : Configuration finale de Nextcloud](#étape-10-configuration-finale-de-nextcloud)
    - [10.1 Sécuriser l'accès à Nextcloud](#10-1-sécuriser-laccès-à-nextcloud)
    - [10.2 Vérifier le statut des conteneurs](#10-2-vérifier-le-statut-des-conteneurs)
    - [10.3 Configurer les sauvegardes](#10-3-configurer-les-sauvegardes)
12. [Étape 11 : Maintenance et mises à jour](#étape-11-maintenance-et-mises-à-jour)
    - [11.1 Mettre à jour le système](#11-1-mettre-à-jour-le-système)
    - [11.2 Mettre à jour Docker et les conteneurs](#11-2-mettre-à-jour-docker-et-les-conteneurs)
    - [11.3 Surveiller les logs](#11-3-surveiller-les-logs)
    - [11.4 Gérer les mises à jour de sécurité](#11-4-gérer-les-mises-à-jour-de-sécurité)
    - [11.5 Effectuer une mise à niveau majeure d'Ubuntu Server](#11-5-effectuer-une-mise-à-niveau-majeure-d-ubuntu-server)
13. [Conclusion](#conclusion)
14. [Ressources supplémentaires](#ressources-supplémentaires)

---

## Prérequis

- **Matériel** : Un mini PC type Intel NUC ou équivalent avec au moins **4 Go de RAM** et **50 Go d'espace disque**.
- **Connexion Internet** : Stable et fiable.
- **Nom de domaine** : Pointant vers l'adresse IP publique de votre serveur (optionnel si vous comptez n'utiliser votre Nextcloud qu'en local).
- **Client SSH** : Installé sur votre ordinateur local.
- **Second stockage** : Pour les sauvegardes avec BorgBackup.
- **Connaissances de base** : En maintenance Debian/Ubuntu (mise à jour du système, gestion des fichiers système, etc.).
- **Un nom de domaine** : Pour accéder à votre instance Nextcloud via Internet, vous aurez besoin d'un nom de domaine.


---

## Étape 1 : Installation d'Ubuntu Server

Regardez [ce tutoriel](https://youtu.be/XBpkx_qJZVA?si=C6VECG5Je3KksRwM) d'Adrien Linuxtricks !

### 1.1 Télécharger Ubuntu Server

Téléchargez la dernière version LTS (Long Term Support) d'Ubuntu Server depuis le site officiel :

- [Ubuntu Server LTS](https://ubuntu.com/download/server)

### 1.2 Créer un support d'installation

Utilisez un outil comme **Etcher** ou **Rufus** pour créer une clé USB bootable avec l'image ISO d'Ubuntu Server.

### 1.3 Installer Ubuntu Server sur le NUC

1. **Démarrage depuis la clé USB** :
   - Insérez la clé USB dans le NUC.
   - Démarrez le NUC et accédez au BIOS pour sélectionner la clé USB comme périphérique de démarrage.

2. **Installation d'Ubuntu Server** :
   - Sélectionnez la **langue** et le **clavier**.
   - Configurez le **réseau** :
     - Utilisez une **adresse IP statique** si possible pour faciliter l'accès futur.
   - **Créez un utilisateur** administrateur avec un mot de passe sécurisé.
   - **Ne pas installer** de services additionnels pour garder le système minimaliste.

---

## Étape 2 : Mettre à jour le système

Une fois l'installation terminée, il est important de mettre à jour le système pour s'assurer que vous disposez des derniers correctifs de sécurité.

Connectez-vous à votre serveur via SSH ou directement et exécutez :

```bash
sudo apt update && sudo apt upgrade -y
```

Ensuite, redémarrez le serveur pour appliquer les mises à jour :

```bash
sudo reboot
```

---

## Étape 3 : Configurer le pare-feu UFW

Un pare-feu protège votre serveur des accès non autorisés. UFW (Uncomplicated Firewall) est un outil simple pour gérer les règles du pare-feu.

### 3.1 Installer UFW

UFW est généralement préinstallé sur Ubuntu Server. Sinon, installez-le avec :

```bash
sudo apt install ufw
```

### 3.2 Configurer les règles du pare-feu

Nous allons autoriser uniquement les ports nécessaires :

- **SSH** : Port 22 (que nous changerons plus tard).
- **HTTP** : Port 80 (pour Let's Encrypt pour le renouvellement du certificat ssl).
- **HTTPS** : Port 443 (pour Nextcloud).
- **Interface AIO** : Port 8443.
- **Nextcloud Talk (serveur TURN)** : Ports 3478 en TCP et UDP.

Exécutez les commandes suivantes :

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow 22/tcp    # SSH (sera modifié ultérieurement)
sudo ufw allow 80/tcp    # Let's Encrypt
sudo ufw allow 443/tcp   # HTTPS
sudo ufw allow 8443/tcp  # Interface AIO
sudo ufw allow 3478/tcp  # Nextcloud Talk
sudo ufw allow 3478/udp  # Nextcloud Talk
```

### 3.3 Activer le pare-feu

Activez UFW avec :

```bash
sudo ufw enable
```

Vérifiez le statut du pare-feu :

```bash
sudo ufw status verbose
```

---

## Étape 4 : Sécuriser SSH

Changer le port SSH par défaut et utiliser l'authentification par clé publique renforce considérablement la sécurité de votre serveur.

### 4.1 Générer une paire de clés SSH

Sur votre **ordinateur local** (client), ouvrez un terminal et exécutez :

```bash
ssh-keygen -t rsa -b 4096 -C "votre_email@example.com"
```

- **`-t rsa`** : Type de clé (RSA).
- **`-b 4096`** : Taille de la clé pour une meilleure sécurité.
- **`-C "votre_email@example.com"`** : Commentaire pour identifier la clé.

Appuyez sur **Entrée** pour accepter l'emplacement par défaut (`~/.ssh/id_rsa`). Vous pouvez définir une **passphrase** pour ajouter une couche de sécurité supplémentaire.

### 4.2 Copier la clé publique sur le serveur

Utilisez `ssh-copy-id` pour copier votre clé publique sur le serveur :

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub votre_utilisateur@adresse_ip_du_serveur
```

Si `ssh-copy-id` n'est pas disponible, copiez manuellement la clé publique :

1. **Afficher le contenu de la clé publique** :

   ```bash
   cat ~/.ssh/id_rsa.pub
   ```
2. **Définissez les permissions appropriées** :

   ```bash
   chmod 600 ~/.ssh/id_rsa
   ```

3. **Connectez-vous au serveur** :

   ```bash
   ssh votre_utilisateur@adresse_ip_du_serveur
   ```

4. **Sur le serveur, créez le répertoire `.ssh`** :

   ```bash
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   ```

5. **Éditez le fichier `authorized_keys`** :

   ```bash
   nano ~/.ssh/authorized_keys
   ```

   Collez le contenu de votre clé publique.

6. **Définissez les permissions appropriées** :

   ```bash
   chmod 600 ~/.ssh/authorized_keys
   ```

### 4.3 Tester la connexion SSH avec la clé

Depuis votre **ordinateur local**, essayez de vous connecter :

```bash
ssh votre_utilisateur@adresse_ip_du_serveur
```

Vous devriez être connecté sans entrer le mot de passe du serveur.

### 4.4 Modifier le port SSH et désactiver l'authentification par mot de passe

#### Choisir un nouveau port SSH

Sélectionnez un numéro de port supérieur à 1024. Par exemple, le port **2222**.

#### Configurer SSH pour utiliser le nouveau port

Éditez le fichier de configuration SSH :

```bash
systemctl edit ssh.socket
```

Ajoutez les lignes suivantes avant la ligne ### Edits below this comment will be discarded, sinon la moddification ne sera pas prise en compte :

```plaintext
[Socket]
ListenStream=2222
```

- **`Port 2222`** : Définit le nouveau port SSH.

**Important** : Assurez-vous que l'authentification par clé fonctionne avant de désactiver le mot de passe.

Éditez le fichier de configuration SSH : 

```bash
sudo nano /etc/ssh/sshd_config
```

Modifiez ou ajoutez la ligne suivante :

```plaintext
PasswordAuthentication no
```

#### Mettre à jour les règles du pare-feu UFW

Avant de redémarrer SSH, mettez à jour UFW :

```bash
sudo ufw allow 2222/tcp      # Autoriser le nouveau port SSH
sudo ufw delete allow 22/tcp # Supprimer l'ancien port SSH
```

#### Redémarrer le service SSH

```bash
sudo systemctl restart sshd
```

### 4.5 Vérifier la connexion SSH sur le nouveau port

Depuis votre **ordinateur local**, connectez-vous avec le nouveau port :

```bash
ssh votre_utilisateur@adresse_ip_du_serveur -p 2222
```
### 4.6 Installer et configurer Fail2ban pour sécuriser SSH

Fail2ban est un outil de sécurité qui surveille les journaux et bloque les adresses IP après un nombre défini de tentatives échouées de connexion, ce qui est particulièrement utile pour prévenir les attaques par force brute.

#### Installer Fail2ban

Sur votre **serveur**, installez Fail2ban avec la commande suivante :

```bash
sudo apt install fail2ban
```

#### Configurer Fail2ban pour SSH

Après l'installation, il est nécessaire de configurer Fail2ban pour protéger le service SSH.

1. **Créer une copie du fichier de configuration par défaut** (afin de préserver l'original) :

   ```bash
   sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
   ```

2. **Éditer le fichier `jail.local`** pour configurer les règles de sécurité SSH :

   ```bash
   sudo nano /etc/fail2ban/jail.local
   ```

   Trouvez la section `[sshd]` et assurez-vous qu'elle est activée et correctement configurée. Voici un exemple de configuration de base pour protéger SSH :

   ```plaintext
   [sshd]
   enabled = true
   port = 2222  # Assurez-vous que le port est le même que celui défini précédemment
   logpath = %(sshd_log)s
   maxretry = 3
   bantime = 3600
   ```

   - **`enabled = true`** : Active la surveillance pour SSH.
   - **`port = 2222`** : Définit le port que Fail2ban doit surveiller (mettez ici votre nouveau port SSH).
   - **`maxretry = 3`** : Nombre de tentatives de connexion échouées avant que Fail2ban ne bloque l'IP.
   - **`bantime = 3600`** : Durée du bannissement en secondes (ici 1 heure).

3. **Redémarrer Fail2ban pour appliquer les modifications** :

   ```bash
   sudo systemctl restart fail2ban
   ```

4. **Vérifier que Fail2ban protège bien SSH** :

   Vous pouvez vérifier l'état des jails avec la commande suivante :

   ```bash
   sudo fail2ban-client status
   ```

   Pour vérifier spécifiquement la jail SSH :

   ```bash
   sudo fail2ban-client status sshd
   ```

#### Optionnel : Ajuster la durée et le nombre de tentatives

Vous pouvez personnaliser davantage les règles de bannissement en ajustant les paramètres `findtime`, `bantime`, et `maxretry` :

- **`findtime`** : Durée pendant laquelle les tentatives échouées sont comptées (en secondes).
- **`bantime`** : Durée du bannissement (en secondes).
- **`maxretry`** : Nombre de tentatives échouées avant le bannissement.

Par exemple, pour un bannissement plus long après 5 tentatives échouées dans un délai de 10 minutes :

```plaintext
findtime = 600
bantime = 86400  # Bannissement pendant 24 heures
maxretry = 5
```

Cela renforce la sécurité en rendant les attaques par force brute plus difficiles à exécuter.

---

## Étape 5 : Configurer les mises à jour automatiques de sécurité

Les mises à jour automatiques assurent que votre système est toujours protégé contre les vulnérabilités connues.

### 5.1 Installer unattended-upgrades

```bash
sudo apt install unattended-upgrades
```

### 5.2 Configurer unattended-upgrades

#### 5.2.1 Modifier les sources de mise à jour

Éditez le fichier :

```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

Assurez-vous que les mises à jour de sécurité sont activées.

#### 5.2.2 Configurer les notifications par e-mail (optionnel)

Décommentez et modifiez :

```plaintext
Unattended-Upgrade::Mail "votre_email@example.com";
Unattended-Upgrade::MailOnlyOnError "true";
```

#### 5.2.3 Gérer les redémarrages automatiques (optionnel)

```plaintext
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "03:30";
```

#### 5.2.4 Nettoyer les paquets inutilisés (optionnel)

```plaintext
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
```

#### 5.2.5 Activer la journalisation

```plaintext
Unattended-Upgrade::SyslogEnable "true";
```

### 5.3 Activer les mises à jour automatiques

Créez ou éditez le fichier :

```bash
sudo nano /etc/apt/apt.conf.d/20auto-upgrades
```

Ajoutez :

```plaintext
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Download-Upgradeable-Packages "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
```

### 5.4 Tester la configuration

```bash
sudo unattended-upgrades --dry-run --debug
```

### 5.5 Consulter les journaux

Les journaux se trouvent dans `/var/log/unattended-upgrades/`.

### 5.6 Planifier les mises à jour à une heure spécifique

#### Modifier le timer des mises à jour

```bash
sudo systemctl edit apt-daily-upgrade.timer
```

Ajoutez :

```plaintext
[Timer]
OnCalendar=
OnCalendar=03:30
RandomizedDelaySec=0
```

Redémarrez le timer :

```bash
sudo systemctl restart apt-daily-upgrade.timer
```

---

## Étape 6 : Activer Ubuntu Pro Livepatch

Ubuntu Pro Livepatch applique des correctifs de sécurité au noyau sans nécessiter de redémarrage.

### 6.1 Obtenir un jeton Livepatch

- Rendez-vous sur [Ubuntu Pro](https://ubuntu.com/pro) et connectez-vous.
- Obtenez votre **jeton**.

### 6.2 Activer Ubuntu Pro

```bash
sudo pro attach votre-jeton
```

Vérifiez le statut :

```bash
pro status
```

---

## Étape 7 : Installer Docker

Docker est nécessaire pour exécuter Nextcloud AIO.

```bash
curl -fsSL https://get.docker.com | sudo sh
```

---

## Étape 8 : Installer Nextcloud AIO

### 8.1 Lancer le conteneur maître AIO

```bash
sudo docker run \
  --init \
  --sig-proxy=false \
  --name nextcloud-aio-mastercontainer \
  --restart always \
  --publish 80:80 \
  --publish 8080:8080 \
  --publish 8443:8443 \
  --volume nextcloud_aio_mastercontainer:/mnt/docker-aio-config \
  --volume /var/run/docker.sock:/var/run/docker.sock:ro \
  nextcloud/all-in-one:latest
```

### 8.2 Configurer Nextcloud AIO

1. **Accédez à l'interface AIO** :

   ```
   https://[ADRESSE_IP_DU_SERVEUR]:8080
   ```

   **Note** : Acceptez le certificat auto-signé.

2. **Suivez les instructions** :

   - Entrez le **nom de domaine**.
   - Créez un **mot de passe administrateur** pour Nextcloud.

3. **Configuration automatique** :

   - Nextcloud AIO téléchargera et configurera les conteneurs nécessaires.

---

## Étape 9 : Configurer un Second Disque pour les Sauvegardes

### 9.1 Importance d'un Second Disque pour les Sauvegardes

Utiliser un second disque dédié aux sauvegardes est essentiel pour garantir la sécurité de vos données. En cas de défaillance du disque principal, vos sauvegardes restent intactes sur le second disque, vous permettant de restaurer votre système ou vos fichiers critiques.

**Avantages d'un second disque pour les sauvegardes :**

- **Isolation des données** : Les sauvegardes sont stockées séparément du système principal.
- **Protection contre les pannes matérielles** : Si le disque principal tombe en panne, les données de sauvegarde ne sont pas affectées.
- **Performance** : Les opérations de sauvegarde n'affectent pas les performances du disque principal.

### 9.2 Formater le Disque en ext4

Avant d'utiliser le nouveau disque pour les sauvegardes, vous devez le formater avec le système de fichiers **ext4**.

#### Étapes pour formater le disque :

1. **Identifier le disque**

   Tout d'abord, identifiez le nom du périphérique du nouveau disque. Vous pouvez utiliser la commande `lsblk` ou `fdisk -l` :

   ```bash
   sudo lsblk
   ```

   Cela affichera une liste des périphériques de stockage. Recherchez le disque qui correspond à la taille de votre nouveau disque. Par exemple, supposons qu'il soit identifié comme `/dev/sdb`.

2. **Créer une partition (si nécessaire)**

   Si le disque n'a pas de partition, créez-en une à l'aide de `fdisk` :

   ```bash
   sudo fdisk /dev/sdb
   ```

   - Tapez **`n`** pour créer une nouvelle partition.
   - Acceptez les valeurs par défaut en appuyant sur **Entrée**.
   - Tapez **`w`** pour écrire les modifications.

3. **Formater la partition en ext4**

   Formatez la partition (par exemple, `/dev/sdb1`) en ext4 :

   ```bash
   sudo mkfs.ext4 /dev/sdb1
   ```

4. **Vérifier l'UUID du disque**

   L'UUID (Universally Unique Identifier) du disque est utilisé pour le montage. Obtenez-le avec :

   ```bash
   sudo blkid /dev/sdb1
   ```

   Vous obtiendrez une sortie similaire à mais biensur avec un identifiant différent :

   ```plaintext
   /dev/sdb1: UUID="354d2af0-504b-4d92-b40c-7107c4a43c4d" TYPE="ext4"
   ```

   Notez l'UUID, il sera utilisé dans le fichier `fstab`.

### 9.3 Monter le Disque via fstab

Pour que le disque soit monté automatiquement au démarrage du système, vous devez ajouter une entrée dans le fichier `fstab`.

#### Étapes pour monter le disque :

1. **Créer le point de montage**

   Créez le répertoire où le disque sera monté :

   ```bash
   sudo mkdir -p /mnt/backup/borg
   ```

2. **Sauvegarder le fichier fstab actuel**

   Avant de modifier le fichier `fstab`, il est prudent de le sauvegarder :

   ```bash
   sudo cp /etc/fstab /etc/fstab.backup
   ```

3. **Éditer le fichier fstab**

   Ouvrez le fichier `fstab` avec un éditeur de texte :

   ```bash
   sudo nano /etc/fstab
   ```

   Ajoutez la ligne suivante à la fin du fichier (en remplaçant l'UUID par celui de votre disque) :

   ```plaintext
   # Disque de sauvegarde BorgBackup
   UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx /mnt/backup/borg ext4 defaults,nofail 0 0
   ```

   **Explication des options :**

   - **`UUID=...`** : Identifie le disque à monter.
   - **`/mnt/backup/borg`** : Point de montage.
   - **`ext4`** : Type de système de fichiers.
   - **`defaults`** : Options de montage par défaut.
   - **`nofail`** : Empêche le système de ne pas démarrer si le disque n'est pas présent.
   - **`0 0`** : Indique de ne pas faire de dump ni de vérification automatique avec fsck.

4. **Tester le montage**

   Après avoir enregistré les modifications, testez le montage sans redémarrer :

   ```bash
   sudo mount -a
   ```

   Vérifiez que le disque est correctement monté :

   ```bash
   df -h | grep /mnt/backup/borg
   ```

   Vous devriez voir une ligne indiquant que le disque est monté sur `/mnt/backup/borg`.

5. **Définir les permissions (optionnel)**

   Assurez-vous que l'utilisateur qui exécutera les sauvegardes a les permissions nécessaires sur le point de montage :

   ```bash
   sudo chown -R votre_utilisateur:votre_utilisateur /mnt/backup/borg
   ```

   Remplacez `votre_utilisateur` par le nom d'utilisateur approprié.

#### Vérification au Redémarrage

Pour s'assurer que tout fonctionne correctement, redémarrez le serveur :

```bash
sudo reboot
```

Après le redémarrage, vérifiez que le disque est monté :

```bash
df -h | grep /mnt/backup/borg
```

### 9.4 Intégration avec BorgBackup

Maintenant que le second disque est monté, vous pouvez configurer Nextcloud AIO pour utiliser ce répertoire pour les sauvegardes avec BorgBackup.

- **Accédez à l'interface AIO**.
- Allez dans la section **Sauvegardes**.
- Indiquez le chemin du répertoire de sauvegarde :

  ```plaintext
  /mnt/backup/borg
  ```

- **Activez les sauvegardes automatiques**.

**Remarque :** Assurez-vous que le conteneur Nextcloud AIO a les permissions nécessaires pour accéder au répertoire de sauvegarde.

---

## Étape 10 : Configuration finale de Nextcloud

### 10.1 Sécuriser l'accès à Nextcloud

Pour renforcer la sécurité :

- **Vérifiez** que le module **Brute-force settings** est activé.
- **Activez l'antivirus** intégré.
- **Activez l'authentification à deux facteurs (2FA)** :

  - Allez dans **Paramètres > Sécurité**.
  - Configurez la 2FA avec une application d'authentification.

- **Chiffrez les données** :

  - Allez dans **Paramètres > Sécurité**.
  - Activez le chiffrement côté serveur.

- **Utilisez des mots de passe sécurisés** :

  - Au moins **8 caractères**, avec **minuscules**, **majuscules**, **chiffres** et **caractères spéciaux**.

### 10.2 Vérifier le statut des conteneurs

```bash
sudo docker ps
```

Vous devriez voir plusieurs conteneurs liés à Nextcloud en cours d'exécution.

### 10.3 Configurer les sauvegardes

Nextcloud AIO inclut une solution de sauvegarde avec **BorgBackup**.

- **Accédez à l'interface AIO**.
- **Configurez le répertoire de sauvegarde** :

  - Utilisez le chemin configuré précédemment : `/mnt/backup/borg`.

- **Activez les sauvegardes automatiques**.

---

## Étape 11 : Maintenance et mises à jour

La maintenance régulière assure le bon fonctionnement et la sécurité de votre serveur.

### 11.1 Mettre à jour le système

Maintenir votre système à jour est crucial pour garantir la sécurité, la stabilité et les performances optimales de votre serveur Ubuntu. Voici les étapes à suivre pour effectuer une mise à jour complète du système.

#### 1. Mettre à jour la liste des paquets et installer les mises à jour disponibles

Exécutez régulièrement la commande suivante pour mettre à jour la liste des paquets et installer les mises à jour disponibles :

```bash
sudo apt update && sudo apt upgrade
```

- **`sudo apt update`** : Met à jour la liste des paquets disponibles à partir des dépôts configurés.
- **`sudo apt upgrade`** : Installe les versions les plus récentes de tous les paquets actuellement installés.

#### 2. Mettre à jour les paquets Snap (le cas échéant)

Si vous utilisez des paquets installés via **Snap**, assurez-vous de les mettre à jour avec la commande suivante :

```bash
sudo snap refresh
```

- **`sudo snap refresh`** : Met à jour tous les paquets installés via Snap à leur dernière version disponible.

#### 3. Nettoyer les paquets inutilisés (si recommandé par APT)

Après une mise à jour, il se peut que certains paquets ne soient plus nécessaires. Si `apt` vous le suggère, vous pouvez les supprimer pour libérer de l'espace disque et garder votre système propre :

```bash
sudo apt autoremove
```

- **`sudo apt autoremove`** : Supprime les paquets qui ne sont plus nécessaires.

#### 4. Résoudre les problèmes de configuration de paquets (si nécessaire)

Si vous rencontrez des erreurs lors de l'installation ou de la mise à jour des paquets, il peut être utile de reconfigurer les paquets mal configurés :

```bash
sudo dpkg --configure -a
```

- **`sudo dpkg --configure -a`** : Configure tous les paquets qui ont été décompressés mais pas encore configurés.

#### 5. Réparer les dépendances cassées (si nécessaire)

En cas de dépendances cassées ou de paquets défectueux, utilisez la commande suivante pour tenter de résoudre les problèmes :

```bash
sudo apt --fix-broken install
```

- **`sudo apt --fix-broken install`** : Corrige les dépendances cassées en installant les paquets manquants.

#### Conseils supplémentaires

- **Vérifiez les messages du système** : Après chaque commande, lisez attentivement les messages affichés.
- **Redémarrage du système** : Certaines mises à jour, notamment celles du noyau, peuvent nécessiter un redémarrage.
- **Planifiez des mises à jour régulières** : Il est recommandé de planifier des mises à jour régulières.
- **Sauvegardes avant mise à jour** : Avant d'effectuer des mises à jour majeures, assurez-vous que vos données critiques sont sauvegardées.

#### Résumé des commandes utilisées

- **`sudo apt update`** : Met à jour la liste des paquets disponibles.
- **`sudo apt upgrade`** : Installe les mises à jour disponibles.
- **`sudo apt autoremove`** : Supprime les paquets inutilisés.
- **`sudo dpkg --configure -a`** : Configure les paquets non configurés.
- **`sudo apt --fix-broken install`** : Répare les dépendances cassées.
- **`sudo snap refresh`** : Met à jour les paquets Snap.

### 11.2 Mettre à jour Docker et les conteneurs

Pour mettre à jour les conteneurs Nextcloud :

- **Accédez à l'interface AIO**.
- Cliquez sur **"Stop containers"** puis **"Start and update containers"**.

### 11.3 Surveiller les logs

Pour vérifier les logs du conteneur maître :

```bash
sudo docker logs nextcloud-aio-mastercontainer
```

### 11.4 Gérer les mises à jour de sécurité

Grâce à **unattended-upgrades** et **Ubuntu Pro Livepatch**, les mises à jour de sécurité sont automatisées.

### 11.5 Effectuer une mise à niveau majeure d'Ubuntu Server

#### 11.5.1 Préparer la mise à niveau

- **Sauvegardez** toutes vos données importantes.
- **Mettez à jour** le système actuel :

  ```bash
  sudo apt update && sudo apt upgrade -y
  sudo apt dist-upgrade -y
  ```

#### 11.5.2 Installer l'outil de mise à niveau

```bash
sudo apt install update-manager-core
```

#### 11.5.3 Modifier les paramètres de mise à niveau

Éditez le fichier :

```bash
sudo nano /etc/update-manager/release-upgrades
```

Assurez-vous que la ligne suivante est définie sur `lts` :

```plaintext
Prompt=lts
```

#### 11.5.4 Lancer la mise à niveau

```bash
sudo do-release-upgrade
```

- **Suivez les instructions** à l'écran.
- Le serveur **redémarrera** si nécessaire.

**Note** : Pendant la mise à niveau, les services peuvent être interrompus.

#### 11.5.5 Après la mise à niveau

- **Vérifiez** que tous les services fonctionnent correctement.
- **Mettez à jour** les paquets restants :

  ```bash
  sudo apt update && sudo apt upgrade -y
  ```

---

## Conclusion

Félicitations ! Vous avez installé et configuré avec succès un serveur Nextcloud AIO sécurisé sur Ubuntu Server avec Docker. Vous disposez désormais d'une solution de cloud personnel robuste pour stocker, partager et synchroniser vos fichiers.

N'oubliez pas de :

- **Surveiller régulièrement** votre serveur.
- **Effectuer des sauvegardes** fréquentes.
- **Tenir votre système à jour** pour bénéficier des dernières fonctionnalités et correctifs de sécurité.

---

## Ressources supplémentaires

- **Documentation officielle de Nextcloud AIO** : [GitHub Nextcloud AIO](https://github.com/nextcloud/all-in-one)
- **Guide de sécurité pour Nextcloud** : [Nextcloud Documentation](https://docs.nextcloud.com/server/latest/admin_manual/security/)
- **Ubuntu Server Guide** : [Ubuntu Documentation](https://ubuntu.com/server/docs)
- **Sécuriser SSH sur Ubuntu** : [Ubuntu Community Help Wiki](https://help.ubuntu.com/community/SSH/OpenSSH/Configuring)
- **Guide complet sur unattended-upgrades** : [Ubuntu Community Help Wiki](https://help.ubuntu.com/community/AutomaticSecurityUpdates)
- **Authentification SSH par clé publique** : [Ubuntu Community Help Wiki](https://help.ubuntu.com/community/SSH/OpenSSH/Keys)
