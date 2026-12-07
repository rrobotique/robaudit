# RobAudit

Audit de backups de robots ABB (IRC5 / OmniCore), écrit en Free Pascal avec Lazarus.

RobAudit lit un backup (dossier, .zip ou .rar) et en tire un bilan complet, sans jamais
écrire sur le contrôleur : l'outil est strictement en lecture seule.

## Fonctions principales

- **Audit** : constats classés par gravité, score sur 100, rapport HTML et export CSV.
- **RAPID** : organigramme des cycles, recherche, points, trajectoires, zones et vitesses.
- **Configuration** : paramètres système, E/S, SafeMove / EPS, comparaison avant / après
  et entre plusieurs contrôleurs.
- **Vue 3D** : robot, repères, outils, trajectoires, portée, CAO (STL), plan au sol (DXF),
  accrochage et création de repères ou de points à copier dans le programme.
- **Charges** : cas de charge outil + pièce préparés pour ABB RobotLoad, avec graphe de charge.
- **Automate** : table d'échange automate comparée bit à bit aux signaux du robot.
- **En ligne** : lecture d'un contrôleur par Robot Web Services ou FTP, comparaison
  backup / robot, signaux en direct.
- **Migration** : bilan de passage RobotWare 5 vers 6.

## Compilation

Ouvrir `RobAudit.lpi` dans Lazarus et compiler (Windows ou Linux).
Version ligne de commande : `RobAuditCli.lpi`.

## Limites

- Aucune écriture sur le robot : le code RAPID généré est du texte à copier.
- Les modules chiffrés par ABB ne sont pas déchiffrés.
- Les mots de passe ne sont pas enregistrés.

Contact : rrobotique@proton.me
# robaudit
Audit en lecture seule de backups de robots ABB IRC5 / OmniCore (Free Pascal / Lazarus) : constats, rapport HTML, vue 3D, charges, échanges automate.
