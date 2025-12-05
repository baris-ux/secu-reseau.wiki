# DHCP Snooping 
## Objectif

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/ade4b192-b4f4-4bf9-9c15-428c019ade8b" />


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

### Sur RT-01

revenez sur votre routeur/dhcp pour vérifier si l'attaque a bien eu lieu en faisant ```ip dhcp binding```
et vous aurez quelque chose comme ceci

```bash
RT-01#show ip dhcp binding
Bindings from all pools not associated with VRF:
IP address      Client-ID/              Lease expiration        Type       State      Interface
                Hardware address/
                User name
10.1.0.51       ffb5.5e67.ff00.0200.    Dec 05 2025 10:06 PM    Automatic  Active     Ethernet0/0
                00ab.11bb.d6fd.d8d9.
                82a5.e8
10.1.0.52       ffe8.9744.211a          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.53       36a2.a007.f995          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.54       d7ba.bb1f.7bcc          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.55       76fe.5210.b3c5          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.56       5f14.2872.bb3a          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.57       744f.b056.3e62          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.58       07f4.ff1d.6752          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.59       3f22.751d.c434          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.60       01f1.2c0e.94dc          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.61       ba9f.3034.2785          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.62       1160.4632.49c0          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.63       b7fc.e23c.e83c          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.64       ff9f.9e3c.cbbb          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.65       982a.ef73.be71          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.66       dacd.e73c.96b9          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.67       3a09.1d57.58b8          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.68       3954.7e7f.2f0a          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.69       c51d.8e30.4a2e          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.70       6451.4605.1c5d          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.71       41c4.bc2f.31dd          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.72       dd4b.fa4b.221a          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.73       a170.ce4e.dea9          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.74       431e.474e.23ff          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.75       affa.f363.b86b          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.76       0d17.ab44.8db2          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.77       d249.0d27.10ee          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.78       ae26.2a4c.7aaa          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.79       0060.f84a.75cf          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.80       42df.0307.7fc9          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.81       69f1.ca4f.08f1          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.82       deed.3715.8c21          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.83       f663.6b45.cd56          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.84       15a6.a505.b4f7          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.85       2851.f033.6502          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.86       f69d.da36.1679          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.87       3c5d.5a02.a7ec          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.88       1f29.1a6a.071f          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.89       b829.cf6c.c37f          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.90       be60.6c3d.2a75          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.91       a656.d514.e379          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.92       d0be.e768.5bdc          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.93       ebee.0879.901a          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.94       03e7.d21f.ec92          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.95       2cac.da3d.1bed          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.96       84d9.e802.3aab          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.97       6273.c26a.82df          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.98       3998.8d34.8707          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
10.1.0.99       7a09.d72c.8178          Dec 04 2025 10:20 PM    Automatic  Selecting  Ethernet0/0
```

Comme vous pouvez les constastez toutes les adresses ip du pool de mon dhcp sont déja attribué 

Maintenant allumez votre desktop et votre routeur 
votre pc est censé recevoir l'ip du dhcp rogue maintenant que le pool de rt-01 est plein
pour en être sûr, entrez la commande ```ip a```

```bash
inserthostname-here:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 52:54:00:d3:29:d8 brd ff:ff:ff:ff:ff:ff
    inet 10.1.0.101/24 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::5054:ff:fed3:29d8/64 scope link 
       valid_lft forever preferred_lft forever
```

## Partie 2, protection

maintenant que l'attaque a réussi, rendez vous sur votre switch sw-01

```bash 
sw-0(config)#ip dhcp snooping 
sw-0(config)#no ip dhcp snooping information option 
sw-0(config)#ip dhcp snooping vlan 1
sw-0(config)#interface gigabitEthernet 3/3
sw-0(config-if)#ip dhcp snooping trust 
sw-0(config-if)#exit
sw-0(config)#interface range gigabitEthernet 0/0-2
sw-0(config-if-range)#ip dhcp snooping limit rate 10
```
