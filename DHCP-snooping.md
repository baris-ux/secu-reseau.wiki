# DHCP Snooping (explication simple)

## 🎯 Objectif

Le **DHCP Snooping** sert à protéger le réseau contre :

- les attaques de **DHCP Flooding** (trop de requêtes qui saturent le serveur),
- les **faux serveurs DHCP** (rogue DHCP),
- les appareils qui envoient du **trafic DHCP anormal**.

Principe fondamental :

👉 Sur un réseau, **un seul** serveur DHCP doit être autorisé.  
👉 Les clients (PC, téléphones, IoT…) demandent simplement une adresse IP.

---

# 🎯 Fonctionnement de DHCP Snooping

Le switch classe les ports en deux catégories :

---

## 🔹 1. Ports non fiables (“untrusted”)

Ce sont les ports où l’on branche :

- PC  
- imprimantes  
- bornes Wi-Fi  
- prises murales  
- objets connectés, etc.

Ces ports **ne doivent jamais agir comme des serveurs DHCP**.

Le switch applique alors :

### ✔️ Limitation du nombre de requêtes DHCP  
Si un appareil envoie trop de requêtes (flood), **le port est bloqué**.

### ✔️ Blocage des réponses DHCP provenant de ces ports  
Empêche un utilisateur malveillant ou mal configuré de jouer le rôle de **faux serveur DHCP**.

---

## 🔹 2. Ports fiables (“trusted”)

Ces ports sont ceux où se trouve le **vrai serveur DHCP**, tels que :

- un serveur physique,
- un routeur,
- un firewall,
- un switch L3.

Le switch **laisse passer librement** les réponses DHCP provenant de ces ports.

---

DHCP Snooping garantit ainsi que seule l’infrastructure autorisée peut fournir des adresses IP, tout en bloquant les comportements suspects sur les ports utilisateurs.
