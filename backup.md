## Procédure de backup

Afin de conserver des sauvegardes régulières de la base de données et des 
pièces jointes de la gestion électronique des documents, **_coog-admin_** met à 
disposition un outil qui permet de gérer cet aspect en une seule commande.

### Pré-requis

Pour exécuter la commande de *backup*, il faut créer un répertoire de sauvegarde 
(par défaut */mnt/coog_backup*).
Si vous créez un répertoire autre que celui par défaut, il faut éditer la 
variable d’environnement *BACKUP_DIRECTORY* avec le chemin vers ce répertoire 
via la commande **_edit-config_**

### Utilisation

Pour lancer la commande de sauvegarde, il suffit de se placer dans le 
répertoire  **_coog-admin_** et d’exécuter la commande en tant que super 
utilisateur :
```bash
sudo ./backup save
```

Vous trouverez ensuite une archive pour la base de données et une pour les 
pièces jointes dans le répertoire de sauvegarde.

Cette commande effectue également une sauvegarde supplémentaire dans les 
cas suivants :
- 1er jour de l’année
- 1er jour du mois
- 1er jour de la semaine

Il existe également une autre commande :
```bash
./backup clean
```
Cette commande supprime les sauvegardes quotidiennes de plus de 7 jours.

Ces deux commandes peuvent être programmées dans une *crontab* pour s’exécuter 
de manière automatique tous les jours.
Pour cela, il faut éditer la *crontab* de l'utilisateur *root* (*sudo crontab
-e*) et ajouter les lignes suivantes:

```bash
<min> <h> * * * USER=<username> DB_NAME=<db_name> COOG_DATA=<path_to_data> <path/to/coog-admin/>/backup save
<min> <h> * * * USER=<username> DB_NAME=<db_name> COOG_DATA=<path_to_data> <path/to/coog-admin/>/backup clean
```

***
##### English version

## Backup procedure

In order to maintain regular backups of the database and electronic document
management,  **_coog-admin_** provides a tool that allows to manage this aspect 
in a single command.

### Prerequisites

To run the *backup* command, you must create a backup directory (default
*/mnt/coog_backup*).
If you want to backup in an other than the default directory, you must edit the
environment variable *BACKUP_DIRECTORY* with the path to this directory
via the **_edit-config_** command.

### Utilisation

To run the backup command, just go to coog-admin and execute the command as
superuser :
```bash
sudo ./backup save
```

You will then find an archive for the database and one for the attachments in
the backup directory.

In following cases, this command makes one additionnal backup :
- 1st day of the year
- 1st day of the month
- 1st day of the week

There is also another command:
```bash
./backup clean
```
It removes daily backups older than 7 days.

Both of these commands could be planned in a *crontab* to be automatically
executed each days.
To do this, you must edit *root* user's *crontab* (*sudo crontab -e*) and add
following lines :

```bash
<min> <h> * * * USER=<username> DB_NAME=<db_name> COOG_DATA=<path_to_data> <path/to/coog-admin/>/backup save
<min> <h> * * * USER=<username> DB_NAME=<db_name> COOG_DATA=<path_to_data> <path/to/coog-admin/>/backup clean
```
