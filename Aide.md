# Manuel de référence MicroBlocks - Contrôle (Control)

---

## quand démarré (when started)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Les blocs Chapeau (Hat blocks) font partie d'un groupe de blocs de contrôle qui s'exécutent au clic sur l'icône **START**. Ces blocs surveillent diverses conditions énoncées dans leur libellé. Ce bloc particulier s'active lorsque la condition de démarrage du programme est vérifiée. D'autres blocs vérifient l'état d'un bouton ou une condition booléenne avant d'exécuter les blocs placés sous eux. |
| **Exemple** | Exemple simple permettant de détecter la condition de démarrage du programme. |

---

## quand le bouton est pressé (when button pressed)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Ce bloc chapeau surveille l'état des boutons de la carte micro-contrôleur et exécute le code sous lui lorsqu'un bouton est pressé.<br><br>Il se déclenche une fois par pression. Si vous maintenez le bouton enfoncé, il ne se déclenchera pas à nouveau tant que vous ne l'aurez pas relâché puis réappuyé.<br><br>*Note : toutes les cartes ne disposent pas de boutons. Votre code peut ne pas s'exécuter correctement selon l'appareil cible.* |
| **Exemple** | L'état du bouton B est surveillé. Lorsqu'il est pressé, la lettre B s'affiche sur le panneau de LED. |

---

## répéter indéfiniment (forever)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Les blocs en C (C-blocks) font partie d'un groupe de blocs de contrôle qui exécutent le code placé à l'intérieur tant que les conditions de leur libellé sont vraies. On les appelle aussi blocs de **BOUCLE**. Celui-ci exécutera indéfiniment les blocs à l'intérieur. Il est couramment utilisé pour tracer des valeurs sur un graphique ou surveiller en continu l'état d'un port. |
| **Exemple** | Le programme affiche et fait défiler la température mesurée par la carte. |

---

## répéter (repeat)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Ce bloc en C exécute le code placé à l'intérieur un nombre de fois spécifié. |
| **Exemple** | Le programme calcule le total des 5 premiers nombres en effectuant 5 itérations. À chaque répétition, la variable `num` est incrémentée de 1 et ajoutée à la variable `total`. À la fin, `total` contient le résultat $1+2+3+4+5 = 15$, affiché à l'aide des blocs `dire` et `défiler`. |

---

## attendre millisecs (wait millisecs)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Ce bloc met en pause le flux d'exécution pendant le nombre spécifié de millisecondes. Il permet de suspendre puis reprendre l'exécution du code de manière contrôlée. |
| **Exemple** | Une pause de 1000 millisecondes (1 seconde) sert à faire clignoter la LED du micro-appareil à intervalle de 1 seconde. Le même programme peut être modifié pour fonctionner à plus haute résolution avec le bloc `attendre microsecs`. |

---

## si (if)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Le bloc `SI` vérifie la condition booléenne et exécute les blocs internes une fois si la condition est vraie (`true`). Le triangle noir permet d'étendre le bloc `SI` en ajoutant plusieurs conditions `SINON SI`. Dans le cas où le premier `SI` ou les branches `SINON SI` précédentes ne sont pas vraies, chaque `SINON SI` suivant est évalué et exécuté successivement. |
| **Exemple** | La variable `num` reçoit un nombre aléatoire de 1 à 10. L'opération `MOD` (modulo) permet de vérifier la parité du nombre. Si le reste de la division de `num` par 2 est égal à 0, le nombre est pair, sinon il est impair. |

---

## quand (when)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Lorsque le bloc chapeau `QUAND` est en cours d'exécution, il vérifie de manière répétée une condition booléenne. Dès que la condition devient vraie, les blocs situés en dessous sont exécutés. Si la condition est toujours vraie à la fin de l'exécution, les blocs sont réexécutés, et ce processus se répète jusqu'à ce que la condition devienne fausse.<br><br>*Note : Le bloc QUAND inclut un délai de 10 millisecondes entre les cycles. Cela permet de traiter les rebonds des entrées bruyantes (ex. boutons), mais limite la performance à un maximum de 100 itérations par seconde. Pour gérer des événements plus rapides, utilisez une instruction SI à l'intérieur d'une boucle RÉPÉTER INDÉFINIMENT.* |
| **Exemple** | Le même exemple que le bloc `SI` est ici programmé avec le bloc `QUAND`. Les conditions booléennes sont réglées sur les résultats de l'opération `MOD`. Les trois blocs chapeaux (`quand démarré`, 1er et 2e `quand`) commencent à s'exécuter simultanément lors du clic sur l'icône START. |

---

## attendre jusqu'à (wait until)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Ce bloc de contrôle suspend l'exécution du programme et attend que la condition booléenne spécifiée devienne vraie. Il s'utilise pour synchroniser des blocs de code s'exécutant en parallèle, sur la base d'événements surveillés. |
| **Exemple** | Le niveau de lumière ambiante est surveillé par le capteur de lumière intégré de la carte (plage de 0 à 255, 0 étant sombre et 255 lumineux). Lors du clic sur **RUN**, les deux blocs `quand le bouton est pressé` commencent à vérifier l'état des boutons. Appuyer sur le bouton A lance la surveillance et le programme attend que le capteur indique un niveau de lumière $< 75$ pour afficher un message d'alerte. Le bouton B arrête l'exécution de cette branche du programme. |

---

## renvoyer (return)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Le bloc `RENVOYER` est utilisé pour retourner une valeur spécifiée dans son champ d'entrée (tous types de données). Bien qu'il soit possible d'utiliser ce bloc n'importe où dans un programme pour afficher une valeur (comme le bloc `dire`), son usage correct se fait au sein d'une fonction (ou bloc personnalisé de type rapporteur). Les blocs placés après un bloc `RENVOYER` ne seront pas exécutés. |
| **Exemple** | Une fonction personnalisée appelée « il fait CHAUD » est programmée. La valeur du capteur de température sert d'entrée : si la température dépasse 27 °C, la fonction renvoie `true` (vrai). Pour tout autre valeur, la fonction renvoie simplement la température. Deux blocs `QUAND` surveillent ce résultat et réagissent en conséquence. |

---

## quand reçu (when received)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Ce bloc et son pendant `DIFFUSER` sont généralement utilisés ensemble pour la communication interne au programme. Tout message envoyé avec `DIFFUSER` est capté par le bloc `QUAND REÇU`. Les messages peuvent être des chaînes de texte ou des nombres. Le bloc `DERNIER MESSAGE` contient le dernier message diffusé et reçu.<br><br>**Différences entre Appels de fonctions et Diffusions (Broadcasts) :**<br>- **Appels de fonction :** peuvent passer des paramètres et retourner un résultat ; relation un-à-un ; synchrone (le script appelant attend la fin de la fonction).<br>- **Diffusions :** ne peuvent pas passer de paramètres ni retourner de résultat ; relation un-à-plusieurs ; asynchrone (le script appelant continue sans attendre). |
| **Exemple** | Au clic sur **START**, le programme attend 2 secondes puis envoie le message « test ». Le bloc `QUAND REÇU` qui filtre ce message spécifique intercepte la diffusion et exécute les blocs sous lui pour afficher le texte sur le panneau LED et dans l'IDE. |

---

## diffuser (broadcast)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Voir le bloc `QUAND REÇU` ci-dessus. Ce bloc envoie le contenu du message spécifié dans l'environnement du programme. Tous les blocs `QUAND REÇU` paramétrés avec le même message réagiront simultanément. |
| **Exemple** | Ce bloc s'utilise conjointement avec `QUAND REÇU` pour déclencher des actions ou tâches concourantes dans le programme ou communiquer avec d'autres systèmes externes (Snap!, TeachableMachine, MIT App Inventor via Bluetooth BLE). |

---

## commentaire (comment)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Il s'agit d'un bloc simple qui n'exécute aucune action. Il sert uniquement à insérer des commentaires explicatifs au milieu des séquences de blocs de votre programme. |

---

## plage (range)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Ce bloc s'utilise pour définir le paramètre de plage d'une boucle `POUR`. Le paramètre caché `par` (by) permet de régler la valeur d'incrémentation (+ ou -). Une fois configuré, placez-le dans le deuxième paramètre d'un bloc `POUR`.<br><br>*NOTE : Le résultat du bloc plage est une liste de nombres allouée au moment de l'exécution. Si cette fonctionnalité est utilisée avec de très grandes plages, l'allocation préalable peut poser des problèmes de mémoire disponible.* |

---

## pour (for)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Ce bloc de boucle en C fonctionne de deux manières selon le type d'entrée fourni :<br>1. **Si l'entrée est un NOMBRE :** les blocs internes s'exécutent autant de fois que la valeur du nombre. À chaque itération, le paramètre de contrôle `i` s'incrémente de 1.<br>2. **Si l'entrée est une LISTE :** les blocs s'exécutent autant de fois qu'il y a d'éléments dans la liste. À chaque itération, `i` prend successivement la valeur de chaque élément. |
| **Exemple** | Le premier groupe montre `i` prenant les valeurs 1, 2, 3. Le second groupe montre `item` prenant successivement les valeurs textuelles d'une liste (`chat`, `chien`, `oiseau`). |

---

## répéter jusqu'à (repeat until)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Ce bloc de boucle en C exécute les blocs placés à l'intérieur jusqu'à ce que la condition booléenne spécifiée devienne vraie (`true`). À ce moment-là, la boucle s'arrête et le bloc situé immédiatement après est exécuté. |
| **Exemple** | L'état du bouton A est vérifié dans la boucle `RÉPÉTER JUSQU'À`. Tant qu'il n'est pas pressé, la boucle tourne ; dès que le bouton A est pressé, le message « Bouton A détecté » s'affiche. |

---

## arrêter cette tâche (stop this task)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Ce bloc et son pendant `ARRÊTER LES AUTRES TÂCHES` servent à contrôler l'exécution du programme. Ce bloc stoppe l'exécution de la pile de blocs dont il fait partie (sous le même bloc chapeau). Rien d'autre ne s'exécutera dans cette pile, mais les autres piles du programme continueront de fonctionner. |
| **Exemple** | Lorsqu'un compteur atteint 0, la pile exécute `ARRÊTER CETTE TÂCHE`. Les blocs situés juste après ce bloc d'arrêt ne seront **jamais** exécutés. |

---

## arrêter les autres tâches (stop other tasks)

| Champ | Contenu |
| :--- | :--- |
| **Description** | Ce bloc stoppe l'exécution de toutes les **autres** piles de blocs du programme. La pile dans laquelle ce bloc est situé (sous le même bloc chapeau) continue de fonctionner normalement. |
| **Exemple** | Deux boucles s'exécutent en parallèle. Lorsque la première atteint la condition `num = 10`, elle exécute `ARRÊTER LES AUTRES TÂCHES`, ce qui stoppe immédiatement la seconde boucle, tandis que la première poursuit sa séquence. |

---

## Avancé (Advanced)

### attendre microsecs (wait microsecs)
- **Description :** Met en pause le flux d'exécution pendant le nombre spécifié de microsecondes ($1 \text{ ms} = 1000 \ \mu\text{s}$). Utile pour un contrôle temporel de haute précision.

### dernier message (last message)
- **Description :** Renvoie le tout dernier message envoyé dans l'ensemble du programme, de manière chronologique. Il n'y a pas de file d'attente pour les messages dans le système : si aucun bloc `QUAND REÇU` n'attend au moment de l'envoi, le message est manqué et écrasé par le suivant.

### appeler la commande personnalisée (call custom command)
- **Description :** Appelle le bloc personnalisé (nom de fonction) spécifié, avec une liste de paramètres optionnels. Définie dans la catégorie *Mes Blocs*.

### appeler le rapporteur personnalisé (call custom reporter)
- **Description :** Appelle le bloc personnalisé (nom de fonction) spécifié avec des paramètres optionnels et **renvoie le résultat** de l'appel (généralement assigné à une variable).

### arg
- **Description :** Utile pour travailler avec des arguments optionnels. Renvoie l'argument fourni ou une valeur par défaut (`defaultValue`) si l'argument n'a pas été transmis par l'appelant.

---
*Contenu disponible sous licence Creative Commons Attribution-ShareAlike par MicroBlocks.*