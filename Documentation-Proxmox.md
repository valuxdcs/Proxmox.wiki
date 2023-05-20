# Guide d'utilisation de Proxmox VE pour les utilisateurs

Ce guide est destiné aux utilisateurs de Proxmox VE qui ont **uniquement** les droits d'utiliser des VMs qui leur sont attribuées.

## Table des matières

- [Se connecter à Proxmox VE](#se-connecter-à-proxmox-ve)
- [Navigation dans l'interface utilisateur](#navigation-dans-linterface-utilisateur)
- [Gestion des VMs attribuées](#gestion-des-vms-attribuées)

## Se connecter à Proxmox VE

1. Ouvrez un navigateur Web et accédez à l'adresse IP de votre serveur Proxmox VE.
2. Connectez-vous avec vos identifiants.

# Activation de l'authentification à deux facteurs (2FA) sur Proxmox

L'authentification à deux facteurs (2FA) ajoute une couche supplémentaire de sécurité à votre compte Proxmox en nécessitant non seulement un mot de passe, mais aussi un code de vérification unique à chaque connexion. Ce guide vous montrera comment activer l'authentification 2FA via TOTP (Time-Based One-Time Password) sur Proxmox.

## Étapes pour activer l'authentification à deux facteurs (2FA) sur Proxmox

1. **Connexion à l'interface Proxmox** : Connectez-vous à l'interface de Proxmox en utilisant vos identifiants actuels.

2. **Accédez à la gestion des utilisateurs** : Dans le menu de gauche, naviguez jusqu'à `Datacenter > Two Factor`. 

3. **Ajout du 2FA** : Cliquez sur `Add`, dans le menu déroulant cliquez sur TOTP.

4. **Configuration de TOTP** : Un code QR et une clé secrète seront générés. Utilisez une application d'authentification TOTP (comme Google Authenticator ou Authy) sur votre smartphone pour scanner le code QR ou entrez la clé secrète manuellement.

5. **Validation de l'authentification à deux facteurs** : Entrez le code de vérification affiché sur votre application d'authentification dans le champ `TOTP Code` et cliquez sur `OK` pour activer l'authentification à deux facteurs.

A partir de maintenant, chaque fois que vous vous connecterez à Proxmox, en plus de votre mot de passe, vous devrez également entrer le code de vérification généré par votre application d'authentification TOTP.

**Note** : Gardez votre clé secrète en lieu sûr. Si vous perdez l'accès à votre application d'authentification, vous aurez besoin de cette clé pour restaurer l'accès à votre compte.


## Navigation dans l'interface utilisateur

L'interface utilisateur de Proxmox VE est divisée en plusieurs sections :

- **Arborescence de gauche** : Affiche une hiérarchie de votre environnement Proxmox VE, y compris le datacenter, les clusters, les nœuds, les pools de stockage, et les VMs.
- **Volet central** : Affiche des détails sur l'élément sélectionné dans l'arborescence de gauche.
- **Volet de droite** : Affiche des informations supplémentaires, comme les graphiques de performance, en fonction de l'élément sélectionné dans l'arborescence de gauche.

## Gestion des VMs attribuées

En tant qu'utilisateur de VM, vous pouvez exécuter les actions suivantes sur vos VMs attribuées :

1. **Démarrer une VM** : Sélectionnez la VM dans l'arborescence de gauche, puis cliquez sur le bouton "Start" dans le volet central.
2. **Arrêter une VM** : Sélectionnez la VM, puis cliquez sur le bouton "Shutdown". Si la VM ne s'arrête pas correctement, vous pouvez forcer l'arrêt en cliquant sur le bouton "Stop".
3. **Consulter l'état d'une VM** : Sélectionnez la VM pour voir son état dans le volet central. Vous pouvez également consulter les graphiques de performance dans le volet de droite.
4. **Accéder à la console d'une VM** : Sélectionnez la VM, puis cliquez sur le bouton "Console" pour accéder à l'interface de la VM.


# Guide administrateur Proxmox VE

Ce guide est destiné aux administrateurs de Proxmox VE. Il explique comment naviguer dans l'interface et utiliser les privilèges d'administration.

## Table des matières

- [Se connecter à Proxmox VE](#se-connecter-à-proxmox-ve)
- [Navigation dans l'interface utilisateur](#navigation-dans-linterface-utilisateur)
- [Administration des VMs](#administration-des-vms)
- [Gestion des utilisateurs](#gestion-des-utilisateurs)

## Se connecter à Proxmox VE

1. Ouvrez un navigateur Web et accédez à l'adresse IP de votre serveur Proxmox VE.
2. Connectez-vous avec vos identifiants d'administrateur.

## Navigation dans l'interface utilisateur

L'interface utilisateur de Proxmox VE est divisée en plusieurs sections :

- **Arborescence de gauche** : Affiche une hiérarchie de votre environnement Proxmox VE, y compris le datacenter, les clusters, les nœuds, les pools de stockage, et les VMs.
- **Volet central** : Affiche des détails sur l'élément sélectionné dans l'arborescence de gauche.
- **Volet de droite** : Affiche des informations supplémentaires, comme les graphiques de performance, en fonction de l'élément sélectionné dans l'arborescence de gauche.

## Administration des VMs

En tant qu'administrateur, vous pouvez effectuer toutes les opérations liées aux VMs, y compris leur création, modification, suppression, démarrage, arrêt, et accès à la console.

Pour créer une nouvelle VM, cliquez sur le bouton "Create VM" et suivez les étapes de l'assistant de création de VM.

# Création manuelle d'une sauvegarde et restauration d'une VM dans Proxmox

## Création d'une sauvegarde manuelle

Bien qu'une sauvegarde hebdomadaire soit programmée, vous pouvez créer une sauvegarde manuelle à tout moment. Suivez les étapes ci-dessous :

1. **Accéder à l'interface Proxmox** : Connectez-vous à l'interface Proxmox à l'aide de vos identifiants.

2. **Sélectionner la VM** : Dans le volet de gauche, sélectionnez le nœud du serveur, puis cliquez sur la VM que vous souhaitez sauvegarder.

3. **Démarrer la sauvegarde** : Cliquez sur l'onglet `Backup` dans le volet de droite, puis cliquez sur `Backup Now`. 

4. **Configurer la sauvegarde** : Dans la fenêtre qui s'ouvre, sélectionnez le mode de sauvegarde, le stockage de sauvegarde, la compression et si vous souhaitez arrêter la VM pendant la sauvegarde. Cliquez ensuite sur `Backup`.

La sauvegarde commencera et vous pourrez voir le statut de la sauvegarde dans le journal des tâches en bas de l'écran.

## Restauration d'une VM à partir d'une sauvegarde

Pour restaurer une VM à partir d'une sauvegarde, suivez les étapes ci-dessous :

1. **Accéder à l'interface Proxmox** : Connectez-vous à l'interface Proxmox à l'aide de vos identifiants.

2. **Sélectionner le stockage de sauvegarde** : Dans le volet de gauche, sélectionnez le nœud du serveur, puis cliquez sur la VM que vous souhaitez restaurer.

3. **Restauration de la sauvegarde** : Cliquez sur l'onglet `Backup` dans le volet de droite, puis sélectionnez la sauvegarde que vous souhaitez restaurer et cliquez sur `Restore` dans le volet de droite.

4. **Configurer la restauration** : Dans la fenêtre qui s'ouvre, sélectionnez si vous voulez démarrer la VM après la restauration. Cliquez ensuite sur `Restore`.

La restauration commencera et vous pourrez voir le statut de la restauration dans le journal des tâches en bas de l'écran.

## Gestion des utilisateurs

En tant qu'administrateur, vous pouvez gérer les utilisateurs de Proxmox VE. Cela comprend l'ajout de nouveaux utilisateurs, la modification des utilisateurs existants, la définition des droits d'accès des utilisateurs, et la suppression des utilisateurs.

Pour gérer les utilisateurs, cliquez sur "Datacenter" dans l'arborescence de gauche, puis sélectionnez l'onglet "Users". Vous pouvez ajouter un nouvel utilisateur en cliquant sur le bouton "Add", modifier un utilisateur existant en le sélectionnant et en cliquant sur le bouton "Edit", ou supprimer un utilisateur en le sélectionnant et en cliquant sur le bouton "Remove".


