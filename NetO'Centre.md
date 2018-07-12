# Introduction
Le projet de Moodle est à destination des établissements du périmètre GIP Récia. Moodle a été modifié afin de pouvoir répondre aux besoins des utilisateurs. La branche actuellement active est MOODLE_35_GIPRECIA_IFSI

# Déploiement
Afin de déployer sur le serveur, il suffit d'executer le script correspondant à l'environnement :
* moodle_deploy.sh
* preprod_moodle_deploy.sh

Ces deux scripts créent le dossier du projet dans le dossier correspondant en clonant la branche moodle définie dans la configuration du script. Les divers plugins personnalisés par le GIP Récia nécessaire dans le cadre de ce projet ont également été inclus dans ce script de déploiement afin qu'ils soient mis à jour en automatique

# Plugins GIP Récia 
* GIP-Recia/moodle_local_myplugin : modifie le contenu du menu de navigation principal
* GIP-Recia/moodle_enrol_simplesco : gestion des inscriptions utilisateurs à un cours sur la base de l'annuaire LDAP
* GIP-Recia/moodle-theme-locaux : theme dynamique en fonction de l'étalblissement
* GIP-Recia/h5p-moodle-plugin : version francisé du plugin officiel

