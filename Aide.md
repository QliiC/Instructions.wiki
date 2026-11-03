# **Manuel de référence MicroBlocks - Contrôle (Control)**

## **quand démarré (when started)**

### **Description**

Les blocs Chapeau (*Hat blocks*) appartiennent à un groupe de blocs de contrôle qui s'exécutent dès que l'icône **START** est cliquée. Ces blocs surveillent diverses conditions spécifiées dans leur libellé. Ce bloc particulier s'active lorsque la condition de démarrage du programme est réalisée. D'autres blocs vérifient l'état d'un bouton ou une condition booléenne avant d'exécuter les blocs placés au-dessous d'eux.

### **Exemple**

Exemple simple pour détecter la condition de démarrage d'un programme.

## **quand le bouton est pressé (when button pressed)**

### **Description**

Ce bloc chapeau surveille l'état des boutons du micro-appareil et exécute le code placé sous lui lorsqu'un des boutons de l'appareil est pressé.

Il se déclenche une fois par pression. Si vous maintenez le bouton enfoncé, il ne se réenclenche pas avant que vous ne l'ayez relâché puis pressé à nouveau.

*Note : Tous les micro-appareils ne possèdent pas de boutons. Votre code pourrait ne pas s'exécuter correctement selon le matériel cible.*

### **Exemple**

L'état du bouton B est surveillé. Lorsqu'il est pressé, la lettre B s'affiche sur le panneau LED.

## **répéter indéfiniment (forever)**

### **Description**

Les blocs C (*C-blocks*) font partie d'un groupe de blocs de contrôle qui exécutent le code placé à l'intérieur tant que les conditions indiquées dans leur libellé sont vraies. On les appelle aussi blocs de BOUCLE (*LOOP blocks*). Ce bloc particulier exécute les blocs internes indéfiniment. Il est couramment utilisé pour tracer des graphiques de valeurs ou surveiller en continu l'état des ports.

### **Exemple**

Le programme affiche et fait défiler la température mesurée par le micro-appareil.

## **répéter (repeat)**

### **Description**

Ce bloc C exécute le code placé à l'intérieur un nombre spécifié de fois.

### **Exemple**

Le programme calcule le total des 5 premiers nombres en effectuant 5 boucles. À chaque répétition, la variable `num` est incrémentée de 1 et ajoutée à la variable `total`. À la fin, `total` contient le résultat de 1+2+3+4+5 = 15. Le total est ensuite briefé à l'écran avec les blocs **SAY** et **SCROLL**.

## **attendre millisecs (wait millisecs)**

### **Description**

Ce bloc interrompt le flux d'exécution pendant un nombre spécifié de millisecondes. Il est utilisé pour mettre en pause et reprendre l'exécution du code de manière contrôlée.

### **Exemple**

Une pause de 1000 millisecondes (1 seconde) est utilisée pour faire clignoter la LED du micro-appareil à intervalles d'une seconde. Le même programme peut être modifié pour fonctionner à une résolution plus fine avec le bloc `attendre microsecs`.

## **si (if)**

### **Description**

Le bloc **SI** vérifie une condition booléenne et exécute les blocs internes une fois si la condition s'évalue comme vraie (*true*). Le triangle noir permet d'étendre le bloc **SI** en y ajoutant plusieurs conditions **SINON SI** (*ELSE IF*). Dans le cas où les branches précédentes **SI** ou **SINON SI** ne sont pas vraies, chacune des branches **SINON SI** suivantes est évaluée et exécutée successivement.

### **Exemple**

La variable `num` reçoit un nombre aléatoire entre 1 et 10. L'opération **MOD** est utilisée pour déterminer si le nombre est pair ou impair. Si le reste de la division de `num` par 2 est égal à 0, le nombre est pair, sinon il est impair.

## **quand (when)**

### **Description**

Lorsque le bloc chapeau **QUAND** s'exécute, il vérifie de manière répétée une condition booléenne. Dès que la condition devient vraie, les blocs sous le chapeau sont exécutés. Si la condition est toujours vraie à la fin de l'exécution, les blocs sont exécutés à nouveau, et ce processus se répète jusqu'à ce que la condition devienne fausse.

*Note : Le bloc chapeau QUAND inclut une attente de 10 millisecondes entre chaque cycle. Cela permet d'éviter les rebonds sur des signaux de boutons bruités, mais limite les performances à un maximum de 100 itérations par seconde. Pour gérer des événements à plus haute vitesse, utilisez une instruction SI à l'intérieur d'une boucle RÉPÉTER INDÉFINIMENT.*

### **Exemple**

Le même exemple que dans le bloc **SI** est programmé ici en utilisant le bloc **QUAND**. Les conditions booléennes sont définies sur les résultats de l'opération **MOD**. Tous les blocs chapeaux s'exécutent simultanément lorsque l'icône **START** est cliquée.

## **attendre jusqu'à (wait until)**

### **Description**

Ce bloc de contrôle met l'exécution du programme en pause et attend que la condition booléenne spécifiée devienne vraie. Il peut être utilisé pour synchroniser des blocs de code s'exécutant en parallèle en fonction d'événements surveillés.

### **Exemple**

Dans cet exemple, le niveau de lumière ambiante est surveillé à l'aide du capteur de lumière intégré. Le capteur a une plage de 0 à 255 (0 désignant l'obscurité et 255 la lumière).

Lors de l'appui sur le bouton A, la surveillance de la lumière démarre et le programme attend que le capteur indique un niveau < 75. Lorsque cette condition devient vraie, une alerte invite à allumer les lumières. Le bouton B est programmé pour stopper ce processus de surveillance.

## **retourner (return)**

### **Description**

Le bloc **RETOURNER** est utilisé pour renvoyer une valeur spécifiée dans sa zone d'entrée (tout type de donnée). Bien qu'il soit possible de l'utiliser n'importe où dans un programme pour afficher une valeur, son utilisation appropriée se fait dans une fonction (ou un bloc personnalisé de type rapporteur) pour retourner le résultat d'un traitement.

*Note : Les blocs placés après le bloc RETOURNER ne seront pas exécutés.*

### **Exemple**

Une fonction personnalisée appelée `est CHAUD` est programmée. La valeur du capteur de température sert d'entrée. Si la température dépasse 27 °C, la fonction retourne *true*. Toute autre valeur retourne simplement la température.

## **quand reçu (when received)**

### **Description**

Ce bloc et son pendant **ENVOYER À TOUS** (*BROADCAST*) sont généralement utilisés ensemble pour établir une communication au sein du programme. Tout message envoyé par la commande **ENVOYER À TOUS** est détecté et reçu via le bloc **QUAND REÇU**. Ainsi, les blocs sous ce bloc s'exécutent à la réception du message correspondant. Les messages peuvent être des chaînes de caractères ou des nombres.

#### **Différences entre appel de fonction et message diffusé (*Broadcast*) :**

* **Appels de fonctions :**

  * Peuvent passer des paramètres et retourner un résultat (pour les rapporteurs).

  * Sont de type un-à-un (il doit y avoir exactement une fonction définie pour ce nom).

  * Sont synchrones (le script appelant attend la fin de l'exécution de la fonction).

* **Diffusions (*Broadcasts*) :**

  * Ne peuvent pas passer de paramètres ni retourner de résultats.

  * Sont de type un-à-plusieurs (il peut y avoir zéro, un ou plusieurs scripts écoutant le même message).

  * Sont asymptotiques/asynchrones (le script appelant continue immédiatement son exécution).

  * Lancent des tâches concurrentes.

### **Exemple**

Au clic sur **START**, le programme attend 2 secondes puis envoie le message "test". Le bloc **QUAND REÇU** intercepte ce message spécifique et fait défiler le texte sur le panneau LED.

## **envoyer à tous (broadcast)**

### **Description**

Ce bloc diffuse le contenu du message spécifié à l'ensemble du programme. Tous les blocs **QUAND REÇU** configurés avec le même message recevront l'information et s'exécuteront.

## **commentaire (comment)**

### **Description**

Il s'agit d'un bloc simple qui n'exécute aucune action. Il est uniquement utilisé pour ajouter des notes explicatives ou des commentaires dans les séquences de blocs du programme.

## **plage (range)**

### **Description**

Ce bloc est utilisé pour définir un paramètre d'intervalle pour la boucle **POUR** (*FOR*).
Le paramètre masqué `by` (par) permet de régler la valeur d'incrémentation (+ ou -).

*Note : Le résultat du bloc plage est une liste de nombres allouée au moment de l'exécution. Si ce bloc est utilisé avec de très grandes plages de nombres, cette pré-allocation peut poser des problèmes de mémoire disponible.*

## **pour (for)**

### **Description**

Ce bloc C de boucle fonctionne de deux manières différentes selon le type d'entrée fourni :

1. **Si l'entrée est un NOMBRE :** Les blocs internes seront exécutés autant de fois que ce nombre. À chaque itération, le paramètre de contrôle `i` est incrémenté de 1.

2. **Si l'entrée est une LISTE :** Les blocs internes s'exécuteront autant de fois qu'il y a d'éléments dans la liste. À chaque itération, le paramètre `i` prend successivement la valeur de chaque élément de la liste.

### **Exemple**

Le premier groupe de blocs utilise un NOMBRE (la variable `i` prend les valeurs 1, 2, 3). Le deuxième groupe utilise une LISTE d'éléments (animal = chat, chien, oiseau).

## **répéter jusqu'à (repeat until)**

### **Description**

Ce bloc C de boucle est utilisé pour exécuter les blocs qu'il contient jusqu'à ce que la condition booléenne spécifiée devienne vraie. À ce moment-là, le programme passe au bloc suivant situé sous la boucle.

### **Exemple**

L'état du bouton A est vérifié dans le bloc **RÉPÉTER JUSQU'À**. Tant que le bouton n'est pas pressé, le message continue de s'afficher.

## **stopper cette tâche (stop this task)**

### **Description**

Ce bloc et son pendant **STOPPER LES AUTRES TÂCHES** servent à contrôler l'exécution du programme. Ce bloc arrête l'exécution de l'ensemble de la séquence de blocs dont il fait partie (sous le même bloc chapeau). Toutes les autres parties du programme continueront de s me s'exécuter normalement.

## **stopper les autres tâches (stop other tasks)**

### **Description**

Ce bloc arrête l'exécution de toutes les autres tâches/séquences de blocs en cours dans le programme. Le groupe de blocs dans lequel ce bloc est situé continuera, quant à lui, de s'exécuter.

## **Avancé (Advanced)**

### **attendre microsecs (wait microsecs)**

#### **Description**

Interrompt le flux d'exécution pendant un nombre spécifié de microsecondes.

### **dernier message (last message)**

#### **Description**

Renvoie le dernier message envoyé dans l'ensemble du programme, de manière chronologique. Il n'y a pas de file d'attente pour les messages dans le système : si aucun bloc n'attend le message au moment où il est envoyé, il sera manqué et écrasé par le message suivant.

### **appeler la commande personnalisée (call custom command)**

#### **Description**

Appelle un bloc personnalisé (fonction) défini dans la catégorie *Mes Blocs*, en lui passant éventuellement une liste de paramètres.

### **appeler le rapporteur personnalisé (call custom reporter)**

#### **Description**

Appelle un bloc rapporteur personnalisé et renvoie le résultat de cet appel (généralement assigné à une variable pour un traitement ultérieur).

### **arg (arg)**

#### **Description**

Utile pour travailler avec des arguments optionnels. Renvoie l'argument fourni ou une valeur par défaut (`defaultValue`) si l'argument n'a pas été transmis par l'appelant.