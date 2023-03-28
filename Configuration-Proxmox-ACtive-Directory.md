Pour intégrer votre serveur Proxmox avec Active Directory (AD) sur un serveur Windows Server 2022, les étapes sont :
* Installer les paquets nécessaires :
Connectez-vous à votre serveur Proxmox via SSH ou la console et exécutez les commandes suivantes pour installer les paquets requis :
```
apt-get update
apt-get install -y realmd sssd sssd-tools adcli krb5-user packagekit
```

* Rejoindre le domaine Active Directory :
Exécutez la commande suivante pour rejoindre le serveur Proxmox au domaine AD. Remplacez **`example.com`** par le nom de votre domaine et **`admin@EXAMPLE.COM`** par un compte administrateur du domaine :
```
realm join --user=admin@EXAMPLE.COM example.com
```
Entrez le mot de passe de l'administrateur du domaine lorsque vous y êtes invité.

* Configurer SSSD :
Ouvrez le fichier de configuration SSSD avec un éditeur de texte, par exemple **`nano`** :
```
nano /etc/sssd/sssd.conf
```
Ajoutez ou modifiez les lignes suivantes pour activer l'authentification par mot de passe et définir les paramètres de recherche :
```
use_fully_qualified_names = False
fallback_homedir = /home/%u
access_provider = simple
simple_allow_groups = groupe_autorise@example.com
```
Assurez-vous de remplacer `**groupe_autorise@example.com**` par le groupe AD que vous souhaitez autoriser à accéder à Proxmox. Enregistrez le fichier et quittez l'éditeur.

* Redémarrer SSSD :
Exécutez la commande suivante pour redémarrer SSSD et appliquer les modifications :
```
systemctl restart sssd
```
1. Configurer PAM :
Pour utiliser l'authentification AD avec Proxmox, il est nécessaire de configurer PAM (Pluggable Authentication Modules). Ouvrez le fichier de configuration PAM de Proxmox avec un éditeur de texte, par exemple **`nano`** :

```
nano /etc/pam.d/proxmox
```

Ajoutez les lignes suivantes en haut du fichier :

```
auth sufficient pam_sss.so
account sufficient pam_sss.so
session sufficient pam_sss.so
```

Enregistrez le fichier et quittez l'éditeur.
