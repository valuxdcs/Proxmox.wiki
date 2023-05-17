# Guide d'utilisation de Proxmox VE pour les utilisateurs

Ce guide est destiné aux utilisateurs de Proxmox VE qui ont **uniquement** les droits d'utiliser des VMs qui leur sont attribuées.

## Table des matières

- [Se connecter à Proxmox VE](#se-connecter-à-proxmox-ve)
- [Navigation dans l'interface utilisateur](#navigation-dans-linterface-utilisateur)
- [Gestion des VMs attribuées](#gestion-des-vms-attribuées)

## Se connecter à Proxmox VE

1. Ouvrez un navigateur Web et accédez à l'adresse IP de votre serveur Proxmox VE.
2. Connectez-vous avec vos identifiants.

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

## Gestion des utilisateurs

En tant qu'administrateur, vous pouvez gérer les utilisateurs de Proxmox VE. Cela comprend l'ajout de nouveaux utilisateurs, la modification des utilisateurs existants, la définition des droits d'accès des utilisateurs, et la suppression des utilisateurs.

Pour gérer les utilisateurs, cliquez sur "Datacenter" dans l'arborescence de gauche, puis sélectionnez l'onglet "Users". Vous pouvez ajouter un nouvel utilisateur en cliquant sur le bouton "Add", modifier un utilisateur existant en le sélectionnant et en cliquant sur le bouton "Edit", ou supprimer un utilisateur en le sélectionnant et en cliquant sur le bouton "Remove".


# Guide utilisateur **Zammad**

Ce guide est destiné aux clients utilisant Zammad pour demander la création de VMs.

## Table des matières

- [Se connecter à Zammad](#se-connecter-à-zammad)
- [Navigation dans l'interface utilisateur](#navigation-dans-linterface-utilisateur)
- [Création d'un ticket de création de VM](#création-dun-ticket-de-création-de-vm)

## Se connecter à Zammad

1. Ouvrez un navigateur Web et accédez à l'URL de votre instance Zammad.
2. Connectez-vous avec vos identifiants.

## Navigation dans l'interface utilisateur

L'interface utilisateur de Zammad est simple et intuitive. Elle est divisée en plusieurs sections :

- **Tableau de bord** : Donne un aperçu rapide de vos tickets.
- **Tickets** : Vous permet de voir la liste de vos tickets et d'en créer de nouveaux.
- **Calendrier** : Affiche un calendrier des événements liés aux tickets.
- **Rapports** : Vous permet de voir des statistiques sur les tickets.

## Création d'un ticket de création de VM

Pour créer un ticket de création de VM, suivez ces étapes :

1. Cliquez sur "Tickets" dans le menu supérieur, puis sur "Créer un nouveau ticket".
2. Remplissez les champs nécessaires, y compris l'objet et la description du ticket.
3. Dans la description du ticket, spécifiez la configuration souhaitée pour votre VM, comme dans l'exemple ci-dessous :

`Bonjour,`

`Je souhaiterais la configuration suivante pour ma VM :`
`**Système d'exploitation souhaité :** Windows Server 2019`
`**Nombre de CPU :** 2 CPU`
`**Nombre de Go de RAM :** 8Go`

`Je vous remercie.`


4. Cliquez sur "Soumettre" pour créer le ticket. Un administrateur examinera votre demande et vous contactera avec plus d'informations.



