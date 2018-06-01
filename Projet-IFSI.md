# Introduction
Le projet de Moodle IFSI est à destination d'une liste d'établissements d'enseignement du domaine de la santé.
Moodle a été modifié afin de pouvoir gérer et cloisoner une multitude d'établissements au sein d'un même environement.
La branche actuellement active est MOODLE_35_GIPRECIA_IFSI

# Déploiement
Afin de déployer sur le serveur, il suffit d'executer le script correspondant à l'environnement : 
- deploy_preprod.sh
- deploy_production.sh

Ces deux scripts créent le dossier du projet dans le dossier correspondant en clonant la branche moodle définie dans la configuration du script.
Les divers plugins personnalisés par le GIP Récia nécessaire dans le cadre de ce projet ont également été inclus dans ce script de déploiement afin qu'ils soient mis à jour en automatique

# Plugins GIP Récia intégrés
* moodle_local_myplugin : modifie le contenu du menu de navigation principal
* moodle_local_theme_esco : permet aux utilisateurs disposant du droit de gérer les paramètres du thème associé à leur établissement
* h5p-moodle-plugin : version francisé du plugin officiel