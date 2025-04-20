# Listes des problèmes rencontrés

***

## Tailwindcss
Contexte : Lors de l'installation de Tailwindcss, plusieurs fichiers et dépendances étaient manquantes ou incompatibles. Le Metro bundler (pour transformer, regrouper et servir votre code JavaScript au serveur de développement ou le conditionner pour la production) n'arrivait pas à transformer et reconnaitre les modules nécessaires à Tailwindcss.

Importance : Tailwindcss est une librairie qui facilite la mise en style des éléments d'une application, il permet notamment de réduire le code nécessaire à la mise en place d'un Stylsheet (pour utiliser CSS directement dans la page) ainsi qu'éviter la création et configuration de plusieurs fichiers CSS évitant donc des conflits et hiérarchie complex.

Difficulté rencontré : Le premier problème était que Tailwind est **incompatible** avec le native en général, donc nous avons du utilisé sa version adapté Nativewind. Nativewind peut fonctionner sur le WEB et les appareils mobiles, néanmoins ce dernier manque de documentation à jour, de plus que Nativewind a eût une grosse mise à jour durant cette période, plusieurs documentation mise en avant mais obsolète, je suis resté pas mal de temps à juste cherché une documentation à jour fonctionnelle. 

Solution : Je suis rester une semaine entière à régler les problèmes de dépendances et conflits sans pour le moins affecter le projet, plusieurs modules on dû être installé ou déclassé pour pouvoir fonctionné avec le reste des modules. Dans la liste des modules, j'ai notamment du réinstaller : 
* Metro bundler
* Tailwindcss
* babel (le plus important car c'est lui qui s'occupe de de transformer le code JS moderne en un JS adapté au native)

En dernier, j'ai dû rajouter dans le fichier de configuration Tailwind les dossiers dans lequel le module devrait être utilisé.

## Fetching (Front)
Contexte : L'application à trois infrastructure principale : le front (react native expo), le back (Nestjs) et la database connecté au back (Postgres). Une différence contrairement à un projet web est que ce sont des appels API depuis un mobile qui devait être faites, le frontend étant une application téléchargé sur mobile contrairement à un frontend classique sur web.

Cela veut aussi dire que le **localhost** n'est pas reconnu pas l'appareil, pire, cette dernière ainsi que le serveur n'autorisait pas le type de requête qui étaient reçu.

Importance : Les appels API sont nécessaires à l'implémentation de toutes la logique de donnée avec l'utilisateur. La database n'étant accessible qu'à partir du backend, cela rendait leur utilisations **primordials**.

Difficulté : Une manque de documentation sur le sujet a été un problème majeur, l'on ne parle pas d'un module ou dépendance mais d'une erreur... et une majorité de cas similaire datait de plusieurs années (obsolète).

Solution : Un Appel API classique fonctionne simplement par une demande et un retour, dans le cadre de mon problème, je devais régler la demande (l'appel API du front depuis le mobile) et le retour (les données ou la confirmation du serveur).

En premier, j'ai dû donc mettre en place le CORS pour le serveur (Cross-origin ressources sharing). Une simple ligne `app.enableCors()` pour accepter les demandes de plusieurs origines dont les appels API depuis un appareil mobile. Cela permet aussi de renvoyé des résultats acceptable par d'autres appareils et origines.

En deuxième, j'ai dû changer le header des envoies pour tout les appels API, cela se passe sur le front dans les hooks s'occupant des fetchs.

## Requête POST
contexte : Lors d'un appel API pour rajouter un congé, tous un système doit être mis en place pour pouvoir rentrer les données dans la database. Néanmoins, avec les relations de tables à tables, et une certaines complexité d'utilisation pour Prisma, cela a prit plus de temps que prévue à mettre en place

Importance : C'est par ce système que l'application peut récupérer les demandes de congé demander, un point principale de l'application. Sans sa mise en place, l'application pert son utilité principale.

Difficulté : Prisma est un outil qui laisse énormément d'option lorsqu'il s'agit de créer une nouvelle entité dans une table, de plus en plus il y a de liens vers cette table (clé étrangère, relations uniques, etc), le plus complex la création de cette entité deviendra.

Solution : Il n'y a pas de résolution miracle, il faut adapté la création d'une ligne en fonction des données requise, dans le cadre des tests, il n'y a pas besoin d'utilisateur ce qui rend le congé visible pour tous. Pour l'initialisation d'une ligne, j'ai dû donc rentrer les relations avec les utilisateurs comme 'non obligatoire', ceci changera dans le futur (un congé lié a personne est un congé qui ne sert à rien).

Evolution : 
- Un nouvelle attribut `isGlobal` sera ajouté dans le futur pour savoir si le congé devrait être visible pour tous le monde ou pas.
- Un congé sera automatiquement lié à la personne qui la crée (on ne peut pas créer un congé pour quelqu'un d'autre et on n'en rajoute un uniquement si il nous concerne)

## Calendrier
Contexte : Un outil assez secondaire mais néanmoins important pour une localisation des dates recherché. Le calendrier est censé permettre de visuelles avoir une idée de l'horaire actuel d'une personne et des jours d'absences.

Importance : Cette outil permet de rapidement se repérer sur les dates importants sans avoir à passer par le page des absences.

Difficulté : De l'avis de plusieurs développeurs full stack et mobile, les calendriers mobile sont l'un des outils les plus compliqué à mettre en place à cause du manque de documentation, qui est nécessaire pour comprendre le grand nombre d'options disponible pour promouvoir le meilleur travail possible.

Solution : Après plusieurs recherche, l'un des seul moyen de mettre en place certaines fonctionnalités sont via à des vidéos mais principalement à une recherche direct dans les modules et 'props' utilisé dans l'outil. Pour l'instant, le minimum à été d'afficher les absences encodés, plus tard, il faudra pouvoir les différencier grâce à des couleurs.

Evolution : 
- Après avoir demander un peu partout (surtout à mes collègues de stage), j'ai trouver une librairie différent qui pourrait être plus abordable pour établir un calendrier plus facilement. [Flash Calendar](https://expo.dev/blog/build-fast-flexible-calendars-in-react-native-with-flash-calendar)

## Authentification