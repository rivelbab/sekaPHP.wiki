======= Bienvenue dans le wiki SekaPHP ========

SekaPHP est très facile à comprendre.

Tout d'abord, activez, si ce n'est pas encore fais, le module "rewrite" de votre server APACHE. Sous linux, tapez 

>_ a2enmode rewrite

Une fois activer, jetez un coup d'oeil dans le fichier <.htacces> pour comprendre le formatage des url

- Le controller frontal <index.php> est exécuté, charge l'autoloader, récupère la route (url) puis lance le routage.

- Le routeur analyse l'url puis détermine la bonne action, appel le bon controller et ce dernier fait ce qu'il a à fair :+1: :) 

- Le dossier CONFIG contient les fichiers de config de l'app
- Le dossier APPLICATION contient l'app, donc les controllers, models et vues de l'applications
- Le dossier LIBRARY contient le core du projet, soit le noyeau du projet, les classes de bases, la lib de minification et les hespers
- Le dossier PUBLIC contient tout ce qui est css, javascript, images ...
- Un dossier TEMP peut ensuite crée pour stocker les fichiers temporaires, cookie, session, logs, ...

-------------------------------
Si vous avez des questions, n'hesitez pas à me contacter, je me ferais un plaisir de vous répondre.

@rivelbab Paris 2018