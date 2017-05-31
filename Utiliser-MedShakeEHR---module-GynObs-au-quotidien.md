Pas question ici de faire un tour exhaustif complet de l'utilisation de MedShakeEHR, cela n'aurait pas grand sens. En effet, à partir de quel niveau utilisateur faudrait-il commencer ? À celui de la découverte d'un navigateur internet ? 
Nous préjugerons donc ici du fait que cela est déjà bien acquis, tout comme d'ailleurs que les spécificités de l'exercice de la gynécologie obstétrique libérale n'ont pas de secret pour vous ! 

## Quelques mots sur les grands principes d'utilisation

### 2 grands types de formulaires

Dans MedShakeEHR + modGynObs, vous trouverez 2 grands types de formulaires que vous utiliserez pluriquotidiennement : les formulaires avec et les formulaires sans bouton de validation. Si le premier ne vous pose surement pas question, un formulaire se valide et à partir de ce moment seulement ses données sont considérées comme enregistrées, le second mérite peut être quelques mots.  

Face à ce type de formulaire sans bouton de validation, comme celui de la colonne latérale des antécédents dans le dossier patient, vous comprendrez très vite comment il agit : à la fin de la frappe, après quelques millisecondes, vous verrez la case modifiée flasher en vert. Cela signifie que votre modification est bien enregistrée. 
Peu importe que vous la fassiez flasher 1, 5 ou 10 fois, à chaque flash, la donnée concernée est écrite (pour plus d'information à ce sujet, consultez l'article [Philosophie-de-conception-de-MedShakeEHR](https://github.com/MedShake/MedShakeEHR-base/wiki/Philosophie-de-conception-de-MedShakeEHR#un-stockage-sans-limites-gr%C3%A2ce-%C3%A0-un-mod%C3%A8le-de-donn%C3%A9es)).  
Si un problème devait survenir, alors un popup surgirait pour vous demander de recharger la page. On ne voit pas pourquoi cela se présenterait, mais voilà comment la chose est prévue. Enfin, si vous ne deviez constater ni flash ni popup, c'est que vraiment votre installation aurait été sérieusement bidouillée.  

### Le formulaire à valider : base des actions dans le dossier patient  

Le formulaire est à la base de tout dans MedShakeEHR. Retenez le grand principe suivant : 
- je remplis un formulaire (consultation, ordonnance, courrier ...) et je le valide
- j'obtiens une ligne supplémentaire dans mon historique concernant la patiente
- cette ligne me donne accès : 
    - à une réédition possible du formulaire (s'il date de plusieurs jours, alors il n'est pas éditable, mais il est repris comme modèle)
    - à une version imprimable présentée sous forme de PDF dans un nouvel onglet du navigateur
    - à la possibilité d'envoyer par mail (apicrypt ou non) le PDF de la version imprimable
    - à d'autres options en bout de ligne 

Quand il s'agit de documents qui justifient une impression immédiate (ordonnance, certificat ...), la validation du questionnaire vous emmène directement sur un nouvel onglet vous présentant le PDF. Votre onglet initial se rafraichit pendant ce temps là ce qui permet, quand vous en aurez terminé avec l'impression du PDF, de retrouver un dossier patient à jour.  

### HistoriqueS 

Oui HistoriqueS ! Dans votre dossier patient vous constaterez 2 historiques : 
- Le premier, en tête de colonne de droite concerne tout ce qui a été fait le jour même. 
- Le second, en bas de colonne de droite, est un historique chronologique intégral concernant la patiente. 

Le fonctionnement des historiques est similaire : 
- clique simple sur le titre : un aperçu du contenu se déplie
- clique double : apparition d'une fenêtre pour modifier le titre
- notez aussi qu'en bout de ligne, sous la clef à molette, vous trouverez également de quoi pointer la ligne comme "importante". 

### Saisie des dates 

Certains champs dans le dossier ou les formulaires de consultation attendent des dates. Il sont facilement repérables par une petite icône de calendrier à droite de la zone de saisie.   
Vous vous en apercevrez, ce petit calendrier n'est pas là uniquement pour faire joli. Si on clique dessus apparait un vrai calendrier aux fonctions très avancées (on vous laisse essayer de cliquer dessus un peu partout, en particulier sur sa zone de titre). Ce calendrier peut être utile, il n'en reste pas moins que pour ceux qui maitrisent bien le clavier, la saisie manuelle d'une date est plus rapide ! Pas de problème dans ce cas. Et ne vous embarrassez pas de slashes : tapez à la suite le jour, le mois et l'année, la mise en forme se fera toute seule.   


À SUIVRE ! 
  