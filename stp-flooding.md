# 🛑 Attaque : STP Root Takeover (STP Flooding)

## 🎯 Objectif

L’objectif de cette attaque est de faire croire aux switches du réseau que la machine de l’attaquant (ex : RED-01) est le nouveau Root Bridge du protocole STP.

Dans STP, le Root Bridge est déterminé par le Bridge ID le plus faible :

**Bridge ID = Priority + MAC Address**

Le Root Bridge contrôle la topologie et permet d’éviter les boucles via :
- l’élection d’un Root Port
- la mise en Blocking de certains liens

En envoyant de fausses BPDU STP avec une priorité très faible, l’attaquant peut se faire élire Root Bridge et provoquer un recalcul complet de la topologie.

---

## ⚠️ Conséquences

Quand l’attaquant devient Root Bridge, une partie du trafic transite par sa machine. Cela permet :
- 🔎 Sniffing réseau
- 📡 Interception de flux
- 👤 Attaque Man-in-the-Middle
- 💥 Perturbation ou instabilité réseau

---

# 🚀 Étapes de l’attaque : STP Root Takeover

## 1️⃣ Vérifier l’état initial du spanning-tree

Commande à exécuter sur SW-01 et SW-02 :
    show spanning-tree

---

## 2️⃣ Connecter RED-01 au switch

Dans Cisco Modeling Labs (CML) :
- connecter ens3 et ens4 à des ports du switch
- exemple : ens3 → G0/2 sur SW-02

Cela permet à RED-01 d’envoyer des BPDU falsifiées.

---

## 3️⃣ Créer un bridge logiciel sur RED-01

### Création du bridge

    sudo brctl addbr br0
    sudo brctl addif br0 ens3
    sudo brctl addif br0 ens4

### Activer les interfaces

    sudo ip link set dev ens3 up
    sudo ip link set dev ens4 up
    sudo ip link set dev br0 up

### (Optionnel) Ajouter une IP

    sudo ip addr add 10.10.1.11/24 dev br0

---

## 4️⃣ Lancer l’attaque avec Yersinia

    sudo yersinia -G

Yersinia permet de générer des BPDU falsifiées.

---

## 5️⃣ Vérifier l’effet de l’attaque

Sur SW-01 et SW-02 :
    show spanning-tree

Les switches devraient maintenant indiquer que RED-01 est devenu Root Bridge.

---

## 6️⃣ Sniffer les BPDU pour confirmer

Sur RED-01 :
    sudo tcpdump
