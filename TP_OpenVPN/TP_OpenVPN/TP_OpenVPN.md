![pfSense](images/logo-pfsense.png)

# Mise en place d’OpenVPN

*TP BTS SIO – pfSense*

## Sommaire

1. [Prérequis](#1-prerequis)
2. [Création de l’autorité de certification](#2-creation-de-lautorite-de-certification)
3. [Création du certificat serveur](#3-creation-du-certificat-serveur)
4. [Création de l’utilisateur](#4-creation-de-lutilisateur)
5. [Création du serveur VPN](#5-creation-du-serveur-vpn)
6. [Règles de pare-feu](#6-regles-de-pare-feu)
7. [Export du client VPN](#7-export-du-client-vpn)
8. [Connexion depuis le client](#8-connexion-depuis-le-client)

---

## 1. Prérequis

Dans un premier temps, il vous faudra un pfSense fonctionnel, permettant une administration depuis le LAN, ainsi qu’un lien WAN en état de marche.

---

## 2. Création de l’autorité de certification

Nous allons maintenant pouvoir commencer en ajoutant un certificat permettant l’authentification sur le réseau.

![Capture 1](images/image-01.png)

Il est nécessaire d’indiquer le type de clé que l’on souhaite obtenir.

![Capture 2](images/image-02.png)

Une fois validé, le certificat apparaîtra dans la rubrique prévue à cet effet.

![Capture 3](images/image-03.png)

---

## 3. Création du certificat serveur

Nous allons donc pouvoir en créer un second, mais cette fois dans la rubrique « Certificates », en ciblant celui qui a été précédemment créé pour le certificat interne.

![Capture 4](images/image-04.png)

Il faudra également le nommer sur le réseau grâce au « Common Name ».

![Capture 5](images/image-05.png)

![Capture 6](images/image-06.png)

---

## 4. Création de l’utilisateur

Maintenant, nous pouvons créer notre utilisateur pour la future connexion.

![Capture 7](images/image-07.png)

![Capture 8](images/image-08.png)

![Capture 9](images/image-09.png)

---

## 5. Création du serveur VPN

Nous allons maintenant passer à l’étape de la création du VPN.

![Capture 10](images/image-10.png)

Dans un premier temps, dans la partie « Wizards », il faut indiquer le mode de connexion. Dans notre cas, on veut utiliser le compte que l’on vient de créer, donc en « Local ».

![Capture 11](images/image-11.png)

![Capture 12](images/image-12.png)

On y indique le certificat qui n’a pas encore été utilisé, « CA-VPN ». L’adresse IP du tunnel VPN sert de jonction entre les deux réseaux : il faut donc en indiquer une qui n’existe pas déjà.

![Capture 13](images/image-13.png)

Comme serveur DNS, il faudra indiquer l’adresse du pfSense.

![Capture 14](images/image-14.png)

---

## 6. Règles de pare-feu

À la suite de cela, des règles seront créées automatiquement.

![Capture 15](images/image-15.png)

Dans la zone WAN :

![Capture 16](images/image-16.png)

---

## 7. Export du client VPN

Avant de pouvoir récupérer le lanceur pour le VPN, il faut ajouter son package.

![Capture 17](images/image-17.png)

Maintenant, si l’on retourne dans l’onglet OpenVPN, on peut cliquer sur « Client Export » et choisir le type d’appareil de destination.

![Capture 18](images/image-18.png)

---

## 8. Connexion depuis le client

Désormais, sur le client, nous pouvons lancer l’installeur et nous connecter au VPN avec les identifiants.

![Capture 19](images/image-19.png)

![Capture 20](images/image-20.png)
