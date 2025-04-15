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

