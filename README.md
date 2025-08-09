# Xiaomi-Vaccum-X20-max-home-Assistant
Comment faire du nettoyage par zone sur le robot aspirateur xiaomi x20 max

# Utilisation de Xiaomi Miot Auto avec Home Assistant

## Prérequis
- **Xiaomi Miot Auto**
- **Commandes disponibles** : [https://home.miot-spec.com/spec/xiaomi.vacuum.d109gl](https://home.miot-spec.com/spec/xiaomi.vacuum.d109gl)
- **Xiaomi Home**

---

## Connexion de l'intégration Miot

Tout d'abord, il faut connecter l'intégration **Miot** à votre compte **Xiaomi Home** avec votre identifiant (visible dans l'application Xiaomi Home) et votre mot de passe.

Ensuite, il vous faudra le **token** de l'objet :  
➡️ [https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor)

Ajoutez ensuite ceci dans `configuration.yaml` :

xiaomi_miot: \
..username: \
..password: \
..server_country: de # Location of xiaomi cloud: cn(default), de, i2, ru, sg, tw, us \
..http_timeout: 30   # Timeout (seconds) for requesting the xiaomi apis \



Une fois connecté nous pouvons allons sur l'application xiaomi home, ici vous allez créer des raccourcis de nettoyage personnalisé (5 maximums je n'ai pas trouvé pour avoir plus même en envoyant un User Define Sweep Id)

Pour tester dans Home Assistant :

Allez dans Outils de développement → État

Recherchez l'objet vacuum.xiaomi_d109gl_13d9_robot_cleaner (dans mon cas)

Dans ses attributs, vous aurez :

vacuum.user_define_sweep_cfg: >-
  {"user_labels":[{"id":1416304751,"name":"Aspi.salon","v":1,"mop":[1],"room_ids":[5],"user_cfg":[]},{"id":928694852,"name":"Aspi+serp.salon","v":1,"mop":[3],"room_ids":[5],"user_cfg":[]},{"id":247744704,"name":"Aspi.cuisini","v":1,"mop":[1],"room_ids":[3],"user_cfg":[]},{"id":1912304754,"name":"Aspi.maison.complete","v":1,"mop":[1],"room_ids":[],"user_cfg":[]},{"id":1064250370,"name":"Aspi.serp.complet","v":1,"mop":[3],"room_ids":[],"user_cfg":[]}]}

Ce qui nous intéresse ici, c’est l’ID 1416304751 (et les autres), généré par le raccourci dans Xiaomi Home.

Ensuite avec les commandes du site [[https://home.miot-spec.com/spec/xiaomi.vacuum.d109gl]] pour notre robot on peut faire un test dans action :

service: xiaomi_miot.call_action
data:
  entity_id: vacuum.xiaomi_d109gl_13d9_robot_cleaner
  siid: 2 # pour appeller des actions
  aiid: 42 # l'action voulu
  params:
    - 1416304751

Dans cet exemple, l’aspirateur ira nettoyer le salon uniquement en mode aspiration.

Il ne reste plus qu'à ajouter un bouton qui appelle cette commande ou d'autres.
Je voulais aussi le faire par pièce (aspiration, serpillière, ou les deux), mais la limitation semble être de 5 maximum.
J'ai donc mis l'essentiel, et si j'ai besoin de plus, je passerai directement par l'application.



---

## **📌 English version **

# Using Xiaomi Miot Auto with Home Assistant

## Prerequisites
- **Xiaomi Miot Auto**
- **Available commands**: [https://home.miot-spec.com/spec/xiaomi.vacuum.d109gl](https://home.miot-spec.com/spec/xiaomi.vacuum.d109gl)
- **Xiaomi Home**

---

## Connecting the Miot integration

First, connect the **Miot** integration to your **Xiaomi Home** account with your ID (visible in the Xiaomi Home app) and your password.

Then, you will need the device **token**:  
➡️ [https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor](https://github.com/PiotrMachowski/Xiaomi-cloud-tokens-extractor)

Then, add this to `configuration.yaml`:

xiaomi_miot:
  username: 
  password: 
  server_country: de # Location of xiaomi cloud: cn(default), de, i2, ru, sg, tw, us
  http_timeout: 30   # Timeout (seconds) for requesting the xiaomi apis

Creating custom cleaning shortcuts
Once connected, go to the Xiaomi Home app.
Here, you will create custom cleaning shortcuts (maximum of 5).

I have not found a way to have more, even by sending a User Define Sweep Id.

To test in Home Assistant:

Go to Developer Tools → States

Search for the object vacuum.xiaomi_d109gl_13d9_robot_cleaner (in my case)

In its attributes, you will have:
vacuum.user_define_sweep_cfg: >-
  {"user_labels":[{"id":1416304751,"name":"Aspi.salon","v":1,"mop":[1],"room_ids":[5],"user_cfg":[]},{"id":928694852,"name":"Aspi+serp.salon","v":1,"mop":[3],"room_ids":[5],"user_cfg":[]},{"id":247744704,"name":"Aspi.cuisini","v":1,"mop":[1],"room_ids":[3],"user_cfg":[]},{"id":1912304754,"name":"Aspi.maison.complete","v":1,"mop":[1],"room_ids":[],"user_cfg":[]},{"id":1064250370,"name":"Aspi.serp.complet","v":1,"mop":[3],"room_ids":[],"user_cfg":[]}]}

Using the commands from [https://home.miot-spec.com/spec/xiaomi.vacuum.d109gl](https://home.miot-spec.com/spec/xiaomi.vacuum.d109gl) for our robot, we can test with:

service: xiaomi_miot.call_action
data:
  entity_id: vacuum.xiaomi_d109gl_13d9_robot_cleaner
  siid: 2 # to call actions
  aiid: 42 # desired action
  params:
    - 1416304751

In this example, the vacuum will clean only the living room in vacuum mode.

You just need to add a button that calls this command or others.
I also wanted to do it by room (vacuum, mop, or both), but the limitation seems to be 5 maximum.
So I set the essentials, and if I need more, I will use the application directly.
