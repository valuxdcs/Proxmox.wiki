# Installation d'oVirt sur un serveur avec Proxmox

Pour installer oVirt sur un serveur qui dispose déjà de Proxmox, nous allons créer et installer oVirt dans une machine virtuelle (VM) au sein de Proxmox.

## 1. Créer une nouvelle VM dans Proxmox

Créez une nouvelle VM dans Proxmox pour installer oVirt.

## 2. Télécharger CentOS ou RHEL

Téléchargez l'image ISO de CentOS ou RHEL sur laquelle oVirt sera installé. oVirt est compatible avec CentOS 7 et 8, ainsi qu'avec RHEL 7 et 8. Vous pouvez télécharger CentOS depuis le site officiel : https://www.centos.org/download/

## 3. Monter l'image ISO et installer CentOS ou RHEL

Montez l'image ISO dans la VM créée précédemment et démarrez la VM. Installez CentOS ou RHEL en suivant les instructions de l'installateur.

## 4. Installer le dépôt oVirt

Une fois le système d'exploitation installé, connectez-vous à la VM et installez le dépôt oVirt à l'aide des commandes suivantes :

# Pour CentOS/RHEL 8 :

`dnf install -y https://resources.ovirt.org/pub/yum-repo/ovirt-release44.rpm`


## 5. Installer l'outil de gestion oVirt (ovirt-engine)

Installez l'outil de gestion oVirt (ovirt-engine) en exécutant la commande suivante :

`dnf install -y ovirt-engine`


## 6. Configurer oVirt

Configurez oVirt en exécutant la commande suivante et en suivant les instructions à l'écran :

`engine-setup`

Pendant la configuration, vous serez invité à fournir des informations sur l'utilisateur administrateur, le mot de passe, la base de données et d'autres paramètres. Notez les informations de connexion pour accéder à l'interface utilisateur Web oVirt.

## 7. Accéder à l'interface utilisateur Web oVirt

Une fois la configuration terminée, ouvrez un navigateur Web et accédez à l'interface utilisateur Web oVirt en utilisant l'adresse IP de la VM et le port configuré (par défaut, le port est 443) :

`https://<IP_VM>:<port>`

Connectez-vous en utilisant les informations d'identification administrateur que vous avez définies pendant la configuration.

## 8. Ajouter des hôtes, des réseaux et des domaines de stockage

Ajoutez des hôtes, des réseaux et des domaines de stockage pour commencer à créer et gérer des machines virtuelles à l'aide d'oVirt.

**Note :** Cette installation d'oVirt fonctionnera à l'intérieur d'une machine virtuelle dans Proxmox et peut ne pas offrir les meilleures performances. Pour un déploiement en production, il est préférable de choisir un serveur dédié pour oVirt.