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


# BPDU Guard

**BPDU Guard** est une protection utilisée sur les switches pour empêcher un appareil non autorisé (PC, imprimante, objet connecté, etc.) de participer au **Spanning Tree Protocol (STP)**.

## Pourquoi l’utiliser ?

Un appareil mal configuré ou malveillant pourrait envoyer des **BPDU** et perturber STP, provoquant notamment :

- des boucles réseau,
- un changement de root bridge,
- des coupures ou instabilités réseau,
- un comportement anormal du spanning-tree.

**BPDU Guard bloque ce risque.**

---

## 🧠 Fonctionnement

BPDU Guard est activé sur les **ports “edge”** (ports où se branchent les utilisateurs).

Ensuite :

- 📥 Si un port configuré avec BPDU Guard **reçoit une BPDU**,  
  → le switch considère cela comme *anormal* (un PC ne doit pas envoyer de BPDU).  
- 🔥 Le switch **désactive immédiatement le port** pour protéger le réseau.

Le port passe alors en état **err-disabled** (désactivation volontaire par sécurité).

---

## 🔒 À quoi sert BPDU Guard ?

BPDU Guard empêche :

- 👉 qu’un PC se fasse passer pour un switch,  
- 👉 qu’un appareil tente de devenir *root STP*,  
- 👉 qu’un switch mal câblé provoque une **boucle réseau**,  
- 👉 toute tentative involontaire ou malveillante de manipuler STP.

---

BPDU Guard est donc une protection **essentielle** pour sécuriser les ports utilisateurs et garantir la stabilité du spanning-tree.

