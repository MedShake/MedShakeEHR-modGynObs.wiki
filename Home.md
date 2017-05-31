Bienvenue sur le wiki du module Gynécologie Obstétrique pour MedShakeEHR !

## Qu'est-ce que ce module module Gynécologie Obstétrique pour MedShakeEHR ?

Ce module est une mise en application de [MedShakeEHR](https://github.com/MedShake/MedShakeEHR-base/wiki) et de ses possibilités pour les praticiens libéraux exerçant la gynécologie obstétrique. À ce titre, Gynécologues Obstétriciens et Sages-femmes sont concernés. 
Comme la base sur laquelle il s'appuie, ce module est distribué gratuitement sous licence GPL v3.

## Quel usage fait ce module de MedShakeEHR ? 

Le module de gynécologie obstétrique fait une grande utilisation dedes fonctions de MedShakeEHR (mais pas toutes, en particulier pas celles liées au recueil de la biologie reçue et codée en HPRIM).

## Suivi gynécologique de la femme 

Le dossier patient de base de ce module propose en formulaire latéral centré sur les antécédents de la  patiente.
Ces données sont toujours visibles, quelles que soient les actions entreprises dans le dossier. 

Il utilise également un formulaire toujours affiché qui sert à noter une synthèse sur la situation gynécologique de la patiente. Ce formulaire permet le déclenchement de consultations plus ou moins spécifiques : consultation du jour, colposcopie, échographie gynécologique. 
Ce dernier formulaire propose un canevas assez large pour la rédaction d'un compte rendu de cet examen. Les données chiffrées liées à l'examen peuvent être remontées depuis l'échographe via le protocole DICOM. 
Enfin, il présente un bouton permettant de déclencher un nouveau suivi de grossesse. 

## Suivi de la femme enceinte

Quand un nouveau suivi de grossesse est déclenché, un nouveau formulaire se met en place au-dessus la synthèse gynécologique : il comporte un champ qui permet de garder des notes sur la grossesse en cours. Ce champ s'accompagne de 4 autres : 
- champ Date des dernières règles 
- champ Date de début de grossesse théorique
- champ Date de grossesse retenu 
- champ Terme du jour.

Les calculs entre ces différents champs sont automatisés et changer les dates met à jour instantanément les autres informations. 

De nouveaux boutons accompagnent également ce formulaire : ils déclenchent des questionnaires spécifiques à la saisie d'informations sur les examens successifs de grossesse :
- questionnaire pour une écho avant 11 SA
- questionnaire pour la consultation grossesse du jour
- questionnaires pour les échographies de 12, 22 et 32 SA.
- questionnaire pour entrer les informations de fin de grossesse.

Chaque questionnaire est proposé ici avec des informations par défaut (ceci étant hautement paramétrable dans les pages de configuration), à corriger manuellement ou à choisir dans des menus déroulants. Les informations liées à des calculs spécifiques de terme ou de percentiles sont affichées automatiquement dès que les valeurs nécessaires à leur établissement sont entrées.
Les questionnaires qui attendent des données relevées à l'échographie peuvent être complétés automatiquement par retour d'informations en provenance de l'échographe via le protocole DICOM.  

## Fonctions liées à l'échographe

Le module Gynécologie Obstétrique fait usage de la fonction DICOM Worklist de MedShakeEHR. Ainsi l'ouverture d'un dossier par le praticien provoque l'envoi des informations patientes vers l'échographe. Ceci peut être ajusté par praticien et utilisé uniquement à la demande, après ouverture du dossier. 

Évoqué plus haut, le module permet également via le protocole DICOM SR de récupérer les différentes mesures réalisées dans les examens échographiques et de les intégrer aux comptes rendus. 

Enfin, le module intègre également les fonctions de base de MedShakeEHR qui permettent de créer à partir d'images des documents PDF ou ZIP exportables (impression, mail, support externe ...).   

## Fonctions liées à la signature sur périphérique tactile

Le module Gynécologie Obstétrique utilise cette fonctionnalité de MedShakeEHR pour la signature du consentement à l'échographie foetale. Ainsi, signé sur tablette, le consentement est rangé sous forme de PDF dans le dossier à la date du jour. 

## Autres spécificités 

À noter la présence d'un formulaire d'ordonnance concernant les marqueurs sériques de dépistage. Ce formulaire génère automatiquement une ordonnance comportant les informations légales et en particulièrement le formulaire de consentement. 

Enfin, quelques modèles de certificats, courriers et mails sont fournis, même s'il est fort probable que vous préféreriez configurer tout cela selon vos propres habitudes. 


## En savoir plus et tester

Pour tout renseignement sur MedShakeEHR, consultez son [wiki dédié](https://github.com/MedShake/MedShakeEHR-base/wiki). Vous y trouverez toutes les instructions pour tester une version de MedShakeEHR + module GynObs !

Enfin, consultez la page [Utiliser MedShakeEHR + modGynObs au quotidien](https://github.com/MedShake/MedShakeEHR-modGynObs/wiki/Utiliser-MedShakeEHR---module-GynObs-au-quotidien) pour connaitre tous les trucs et astuces pour débuter correctement et apprécier ce logiciel ! 