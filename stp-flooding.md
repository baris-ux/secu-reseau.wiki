# STP Flooding

## STP Root Takeover (ou STP Flooding)

L’objectif de cette attaque est de faire croire aux switches du réseau que la machine de l’attaquant (ex : RED‑01) est le nouveau **Root Bridge**.

Dans le protocole STP, le Root Bridge est le switch qui possède l’identifiant STP le plus faible (**Bridge ID = Priority + MAC**).  
STP utilise ce Root Bridge pour construire une **topologie sans boucle** :

- Chaque switch choisit un **Root Port** pour rejoindre le Root.
- Certains liens deviennent **bloqués** pour éviter les boucles.

Lorsqu’un attaquant envoie de fausses **BPDU STP** avec une priorité très faible, les switches considèrent l’attaquant comme le nouveau Root Bridge.  
Ils recalculent alors leur topologie STP autour de lui.

### Conséquences

Une partie du trafic réseau transite maintenant par la machine de l’attaquant, puisqu’elle est devenue “le point central” du spanning tree.  
L’attaquant peut alors :

- Intercepter certains flux
- Sniffer du trafic
- Réaliser une attaque **Man‑in‑the‑Middle**
- Perturber le réseau



Étapes pour réaliser l’attaque STP Root Takeover (Root Claiming)
1. Vérifier l’état initial du spanning-tree

Sur SW-01 et SW-02, afficher la topologie STP :


2. Connecter le conteneur RED-01 au switch

Dans Cisco Modeling Labs (CML) :

connecter ens3 et ens4 du conteneur RED-01 aux ports du switch

exemple : ens3 → G0/2 sur SW-02

RED-01 pourra alors envoyer des BPDUs falsifiés.



3. Créer un bridge logiciel sur RED-01

Créer le switch logiciel :

sudo brctl addbr br0
sudo brctl addif br0 ens3
sudo brctl addif br0 ens4


Activer les interfaces :
sudo ip link set dev ens3 up
sudo ip link set dev ens4 up
sudo ip link set dev br0 up

(Optionnel) Ajouter une IP au bridge :
sudo ip addr add 10.10.1.11/24 dev br0


4. Lancer l’attaque STP avec Yersinia

sudo yersinia -G


5. Vérifier l’effet de l’attaque

Sur SW-01 et SW-02 :

show spanning-tree


