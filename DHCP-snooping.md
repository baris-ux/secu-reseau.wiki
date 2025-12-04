# DHCP Snooping (explication simple)

## Objectif

Le **DHCP Snooping** sert à protéger le réseau contre :

- les attaques de **DHCP Flooding** (trop de requêtes qui saturent le serveur),
- les **faux serveurs DHCP** (rogue DHCP),
- les appareils qui envoient du **trafic DHCP anormal**.

Principe fondamental :

👉 Sur un réseau, **un seul** serveur DHCP doit être autorisé.  
👉 Les clients (PC, téléphones, IoT…) demandent simplement une adresse IP.

---

# Fonctionnement de DHCP Snooping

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

## Réalisation du tp 

### sur ROGUE-01

Configurer le dhcp sur le routeur ROGUE-01

```bash
ROGUE-01(dhcp-config)#ip dhcp pool ROGUE_POOL
ROGUE-01(dhcp-config)#network 10.1.0.0 255.255.255.0
ROGUE-01(dhcp-config)#Default-router 10.1.0.254 
ROGUE-01(dhcp-config)#dns-server 8.8.8.8
```

N'oubliez pas d'exclure les adresse ip que vous ne voulez pas que le serveur dhcp, on veut qu'il attribue les ip dans la plage d'adresse de 101-151

```bash
ROGUE-01(dhcp-config)#ip dhcp excluded-address 10.1.0.1 10.1.0.100
ROGUE-01(dhcp-config)#ip dhcp excluded-address 10.1.0.151 10.1.0.254
```

Vous pouvez taper la commande ```bash bash show run | include dhcp``` pour vérifier que vous avez créer le pool correctement :+1: 

```bash
ROGUE-01#show run | include dhcp
ip dhcp excluded-address 10.1.0.1 10.1.0.100
ip dhcp excluded-address 10.1.0.151 10.1.0.254
ip dhcp pool ROGUE_POOL
```

### Sur le routeur RT-01

pareille sauf qu'on va configurer une avec une plage différent 



```bash
ROGUE-01(dhcp-config)#ip dhcp pool ROGUE_POOL
ROGUE-01(dhcp-config)#network 10.1.0.0 255.255.255.0
ROGUE-01(dhcp-config)#Default-router 10.1.0.254 
ROGUE-01(dhcp-config)#dns-server 8.8.8.8

# on va exclure les adresse suivant
ROGUE-01(dhcp-config)#ip dhcp excluded-address 10.1.0.1 10.1.0.50
ROGUE-01(dhcp-config)#ip dhcp excluded-address 10.1.0.100 10.1.0.254
```
### Sur le RED-01

Rendez vous sur votre console et vérifier si vous avez bien reçu une adresse ip du serveur dhcp (le vrai) pour cela vous pouvez utiliser la commande ```hostname -I``` et normalement vous devrez avoir 

```bash
cisco@red-01:~$ hostname -I
10.1.0.51 
```

Une fois que c'est fait rendez vous sur le VnC et entrez

```bash
yersinia -I
```

une fois arriver sur yersinia 

* rendez vous sur le menu dhcp F2
* appuyer sur x
* et faite dhcp discover

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/e2353027-4f67-4182-ac1a-1f14734f84cc" />

appuyer rapidement sur ```q``` une fois l'attaque lancé sinon ca risque de crash

