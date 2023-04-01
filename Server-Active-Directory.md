Pour créer un domaine sur Windows Server 2019, il faut installer et configurer Active Directory Domain Services (AD DS). Voici les étapes :

### Installer le rôle AD DS :
* On ouvre le **`Gestionnaire de serveur`** (Server Manager) en cliquant sur l'icône en bas à gauche de l'écran.
* On clique sur **`Gérer`** dans le coin supérieur droit et on sélectionne **`Ajouter des rôles et fonctionnalités`** (Add Roles and Features).
* On clique sur **`Suivant`** (Next) dans l'Assistant **`Ajout de rôles et fonctionnalités`** jusqu'à ce qu'on atteigne la page **`Sélection du rôle serveur`** (Select server role).
* On coche la case **`Services de domaine Active Directory`** (Active Directory Domain Services). Une fenêtre contextuelle apparaîtra pour nous informer des fonctionnalités supplémentaires qui seront installées. On Clique sur **`Ajouter des fonctionnalités`** (Add Features), puis sur **`Suivant`** (Next).
* On clique sur **`Suivant`** (Next) jusqu'à ce qu'on atteigne la page **`Confirmation`** (Confirmation). On clique sur **`Installer`** (Install) pour commencer l'installation du rôle AD DS. L'installation peut prendre quelques minutes.
* Une fois l'installation terminée, on clique sur **`Fermer`** (Close).

### Promouvoir le serveur en contrôleur de domaine :
* Dans le **`Gestionnaire de serveur`** (Server Manager), un message indiquant que la configuration post-déploiement est requise apparaîtra. On clique sur le lien **`Promouvoir ce serveur en contrôleur de domaine`** (Promote this server to a domain controller).
* Dans l'Assistant **`Configuration du contrôleur de domaine Active Directory`**, on sélectionne **`Ajouter une nouvelle forêt`** (Add a new forest) et on saisis le nom de domaine complet (FQDN) de notre nouveau domaine (par exemple, "example.com").
* On clique sur **`Suivant`** (Next). On est invité à choisir le niveau fonctionnel de la forêt et du domaine. On sélectionne les niveaux fonctionnels appropriés (par exemple, "Windows Server 2019") et on définis un mot de passe pour le mode de restauration des services d'annuaire (DSRM).
* On clique sur **`Suivant`** (Next) jusqu'à ce qu'on atteigne la page **`Options DNS`** (DNS Options). Si des avertissements apparaissent concernant la délégation DNS, on peut les ignorer si vous créez un nouveau domaine dans une nouvelle forêt.

* On clique sur **`Suivant`** (Next). Sur la page **`Chemins AD DS`** (AD DS Paths), on peut laisser les chemins par défaut ou les personnaliser en fonction de nos besoins. On clique ensuite sur **`Suivant`** (Next).
* Sur la page **`Révision des options`** (Review Options), vérifiez vos choix et cliquez sur **`Suivant`** (Next).
* L'assistant vérifiera la configuration du serveur et nous montrera un résumé de l'installation. Si tout est correct, on clique sur **`Installer`** (Install). Le serveur redémarrera automatiquement une fois l'installation terminée.

### On se connecte au serveur après le redémarrage et on vérifie la configuration du contrôleur de domaine :
* On ouvre le **`Gestionnaire de serveur`** (Server Manager) et on s'assure que le rôle **`Services de domaine Active Directory`** (Active Directory Domain Services) est installé et opérationnel.
* Pour gérer les utilisateurs, les ordinateurs, les groupes et autres objets du domaine, on ouvre **`Utilisateurs et ordinateurs Active Directory`** (Active Directory Users and Computers) en appuyant sur les touches Win+R, en tapant **`dsa.msc`** et en appuyant sur **`Entrée`** (Enter). Dans la console **`Utilisateurs et ordinateurs Active Directory`**, on doit voir notre nouveau domaine et les unités d'organisation (OU) par défaut.

## Configurer le serveur DNS :
* Si l'on souhaite utiliser le serveur Windows en tant que serveur DNS pour notre réseau, on doit configurer les paramètres DNS sur les clients et les autres serveurs de notre réseau pour pointer vers l'adresse IP de ce serveur.

### Installer le rôle DNS:

* On ouvre le **`Gestionnaire de serveur`** (Server Manager) en cliquant sur l'icône en bas à gauche de l'écran.
* On clique sur **`Gérer`** dans le coin supérieur droit et sélectionne **`Ajouter des rôles et fonctionnalités`** (Add Roles and Features).
* On clique sur **`Suivant`** (Next) dans l'Assistant **`Ajout de rôles et fonctionnalités`** jusqu'à ce qu'on atteigne la page **`Sélection du rôle serveur" (Select server role).
* On coche la case **`Serveur DNS`** (DNS Server). Une fenêtre contextuelle apparaîtra pour nous informer des fonctionnalités supplémentaires qui seront installées. On clique sur **`Ajouter des fonctionnalités`** (Add Features), puis sur **`Suivant`** (Next).
* On clique sur **`Suivant`** jusqu'à ce qu'on atteigne la page **`Confirmation`** (Confirmation). On clique sur **`Installer`** (Install) pour commencer l'installation du rôle DNS. L'installation peut prendre quelques minutes.
* Une fois l'installation terminée, on clique sur **`Fermer`** (Close).

### Configurer le serveur DNS:

* On ouvre la console **`Gestionnaire DNS`** (DNS Manager) en appuyant sur les touches Win+R, en tapant **`dnsmgmt.msc`** et en appuyant sur **`Entrée`** (Enter).
* Dans la console **`Gestionnaire DNS`** (DNS Manager), on développe le nom de votre serveur dans l'arborescence située à gauche.
* On fait un clic droit sur **`Zones de recherche directe" (Forward Lookup Zones) et on sélectionne **`Nouvelle zone...`** (New Zone...) pour lancer l'Assistant **`Nouvelle zone`** (New Zone Wizard).
* On clique sur **`Suivant`** (Next) et on choisit le type de zone que vous souhaitez créer (par exemple, **`Zone principale`** (Primary Zone)).
* On clique sur **`Suivant`** (Next) et on saisit le nom de domaine complet (FQDN) de notre domaine (par exemple, "example.com").
* On clique sur **`Suivant`** (Next) et on choisit si on souhaite stocker la zone dans Active Directory (si AD DS est installé) ou dans un fichier.
* On clique sur **`Suivant`** (Next) et on choisit le niveau de réplication de la zone (si vous stockez la zone dans Active Directory).
* On clique sur **`Suivant`** (Next) et on choisit si on souhaite autoriser les mises à jour dynamiques sécurisées (recommandé pour les domaines Active Directory) ou non.
* On clique sur **`Suivant`** (Next), on vérifie nos choix, puis on clique sur **`Terminer`** (Finish) pour créer la zone.

### Configurer les enregistrements DNS :

* Dans la console **`Gestionnaire DNS`** (DNS Manager), on développe **`Zones de recherche directe`** (Forward Lookup Zones) et on clique sur le nom de domaine qu'on vient de créer.
* On fait un clic droit dans la zone d'enregistrements et on sélectionne **`Nouvel hôte (A ou AAAA)...`** (New Host (A or AAAA)...) pour ajouter des enregistrements A (IPv4) ou AAAA (IPv6) pour les hôtes de notre réseau.
* On saisis le nom d'hôte (par exemple, **`server1`**) et l'adresse IP correspondante, puis on clique sur **`Ajouter l'hôte`** (Add Host).
* On répète cette étape pour tous les hôtes de notre réseau qu'on souhaite résoudre via DNS.
* Si nécessaire, on ajoute d'autres types d'enregistrements DNS (par exemple, enregistrements MX pour les serveurs de messagerie) en utilisant des options similaires dans le menu contextuel.

###  Configurer les zones de recherche inversée (Reverse Lookup Zones) (facultatif) :

* Dans la console **`Gestionnaire DNS`** (DNS Manager), on fait un clic droit sur **`Zones de recherche inversée`** (Reverse Lookup Zones) et on sélectionne **`Nouvelle zone...`** (New Zone...) pour lancer l'Assistant **`Nouvelle zone`** (New Zone Wizard).
* On suit les étapes de l'assistant pour créer une zone de recherche inversée correspondant à notre plage d'adresses IP (par exemple, **`192.168.x.x`** pour une plage d'adresses IPv4).
* Une fois la zone de recherche inversée créée, on peut ajouter des enregistrements PTR (pointer) pour les hôtes de notre réseau en faisant un clic droit dans la zone d'enregistrements et en sélectionnant **`Nouvel enregistrement PTR...`** (New PTR Record...).

### Configurer les clients pour utiliser le serveur DNS :

* Sur les clients et les autres serveurs de votre réseau, modifiez les paramètres DNS pour pointer vers l'adresse IP de votre serveur Windows Server 2022 configuré en tant que serveur DNS.
Après avoir suivi ces étapes, notre serveur DNS sur Windows Server 2022 devrait être opérationnel et capable de résoudre les noms d'hôte en adresses IP pour les hôtes de notre réseau.