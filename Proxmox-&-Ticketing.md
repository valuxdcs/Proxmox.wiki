# Installation de Proxmox VE sur un serveur HP ProLiant DL360 G6

## Table des matières

- [Prérequis](#prérequis)
- [Téléchargement de l'ISO de Proxmox VE](#téléchargement-de-liso-de-proxmox-ve)
- [Création d'une clé USB amorçable](#création-dune-clé-usb-amorçable)
- [Configuration du BIOS du serveur](#configuration-du-bios-du-serveur)
- [Installation de Proxmox VE](#installation-de-proxmox-ve)
- [Configuration initiale de Proxmox VE](#configuration-initiale-de-proxmox-ve)

## Prérequis

- Un serveur HP ProLiant DL360 G6 avec au moins 8 Go de RAM et un processeur compatible avec la virtualisation
- Une clé USB d'au moins 8 Go
- Un ordinateur avec un accès Internet pour télécharger l'ISO de Proxmox VE et créer la clé USB bootable

## Téléchargement de l'ISO de Proxmox VE

1. Accédez au site officiel de Proxmox : https://www.proxmox.com/en/downloads
2. Téléchargez la dernière version de l'ISO de Proxmox VE.

## Création d'une clé USB amorçable

1. Insérez la clé USB dans l'ordinateur.
2. Utilisez un logiciel tel que [Rufus](https://rufus.ie/) ou [Etcher](https://www.balena.io/etcher/) pour créer une clé USB bootable à partir de l'ISO de Proxmox VE que vous avez téléchargée.

## Configuration du BIOS du serveur

1. Allumez le serveur HP ProLiant DL360 G6 et appuyez sur la touche `F9` pendant le démarrage pour accéder au BIOS.
2. Allez dans "System Options" > "Processor Options" > "Intel(R) Virtualization Technology" et assurez-vous que cette option est activée.
3. Revenez au menu principal du BIOS et accédez à "Boot Options" > "Boot Order" > "USB Boot" pour définir la clé USB comme périphérique de démarrage principal.
4. Sauvegardez les modifications et quittez le BIOS.

## Installation de Proxmox VE

1. Insérez la clé USB bootable dans le serveur HP ProLiant DL360 G6.
2. Redémarrez le serveur et démarrez à partir de la clé USB.
3. Suivez les instructions à l'écran pour installer Proxmox VE sur le disque dur du serveur.

## Configuration initiale de Proxmox VE

1. Une fois l'installation terminée, retirez la clé USB et redémarrez le serveur.
2. Notez l'adresse IP indiquée à l'écran après le démarrage de Proxmox VE.
3. À partir d'un autre ordinateur, ouvrez un navigateur Web et accédez à l'adresse IP de Proxmox.
4. Connectez-vous à l'interface Web de Proxmox VE en utilisant les identifiants par défaut (utilisateur : `root`, mot de passe : le mot de passe que vous avez défini pendant l'installation).
5. Configurez votre réseau selon vos besoins, par exemple en créant des ponts réseau ou en modifiant les paramètres IP.
6. Mettez à jour Proxmox VE en exécutant les commandes suivantes dans la console Web ou via SSH :
`apt-get update` & `apt-get upgrade`
7. Redémarrez le serveur si nécessaire pour appliquer les mises à jour.
8. Configurez les certificats SSL pour sécuriser l'accès Web. Vous pouvez utiliser des certificats auto-signés ou en obtenir gratuitement via Let's Encrypt.
9. Vous pouvez maintenant commencer à utiliser Proxmox VE pour créer et gérer des machines virtuelles et des conteneurs.



# Installation plateforme de Ticketing Zammad
## Prérequis
1. Un serveur Ubuntu 20.04 LTS.
2. Un nom de domaine pointant vers l'adresse IP de votre serveur.

## Étapes d'installation
1. Mise à jour du système
Mettez à jour votre système avec les derniers paquets et correctifs de sécurité en exécutant les commandes suivantes :<br>
`sudo apt update`
`sudo apt upgrade`

2. Installation des dépendances
Zammad nécessite certains paquets pour fonctionner correctement. Installez les dépendances requises en exécutant la commande suivante :<br>
`sudo apt install wget apt-transport-https`

3. Importation de la clé GPG et ajout du dépôt Zammad
Pour installer Zammad, vous devez d'abord importer la clé GPG du dépôt Zammad et ajouter le dépôt Zammad à votre système. Exécutez les commandes suivantes pour effectuer ces opérations :<br>
`wget -qO- https://dl.packager.io/srv/zammad/zammad/key | sudo apt-key add -`
`sudo wget -O /etc/apt/sources.list.d/zammad.list https://dl.packager.io/srv/zammad/zammad/stable/installer/ubuntu/20.04.repo`

4. Installation de Zammad
Mettez à jour la liste des paquets et installez Zammad en exécutant les commandes suivantes :<br>
`sudo apt update`
`sudo apt install zammad`

5. Configuration de Nginx
Zammad utilise Nginx comme serveur Web. Vous devez configurer Nginx pour utiliser votre nom de domaine. Éditez le fichier de configuration Nginx pour Zammad :<br>
`sudo nano /etc/nginx/sites-enabled/zammad.conf`

Remplacez server_name _; par server_name your-domain.com;, où your-domain.com est le nom de domaine que vous avez configuré pour pointer vers votre serveur.

Redémarrez Nginx pour appliquer les modifications :<br>
`sudo systemctl restart nginx`

6. Configuration initiale de Zammad
Ouvrez votre navigateur et accédez à l'URL de votre serveur Zammad (par exemple, https://your-domain.com). Suivez les instructions de configuration initiale pour configurer Zammad selon vos besoins.

# Configuration Ticketing


