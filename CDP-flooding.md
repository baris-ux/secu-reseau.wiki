# 🛑 Attaque : CDP Flooding

## 🎯 Qu’est-ce que CDP ?

Le **Cisco Discovery Protocol (CDP)** est un protocole propriétaire Cisco utilisé pour :
- découvrir automatiquement les équipements voisins  
- échanger des informations (nom du device, modèle, IP, VLAN, IOS, ports, etc.)
- faciliter le troubleshooting et la topologie réseau

CDP fonctionne en **Layer 2 (Ethernet)** et envoie périodiquement des **CDP packets** vers l’adresse multicast dédiée :  
**01:00:0C:CC:CC:CC**

---

## 🧨 Qu’est-ce que le CDP Flooding ?

Le **CDP Flooding** consiste à envoyer une grande quantité de **faux paquets CDP** vers un switch Cisco afin :

- d’épuiser sa table interne CDP  
- d’augmenter fortement l’utilisation CPU  
- de perturber le système de gestion du voisinage  
- voire provoquer un **freeze**, des **lags**, ou un **redémarrage**

Cette attaque fonctionne car **CDP n’est pas authentifié** et est traité **en priorité élevée** par l’équipement.

---

## ⚠️ Conséquences d’un CDP Flooding

Un attaquant peut provoquer :

- 📉 **Élévation CPU** des switches  
- 🧊 **Ralenti ou freeze** de l’interface CLI  
- ❌ **Indisponibilité CDP** (plus de détection automatique)  
- 🌐 Perturbation du routing dynamique dépendant de voisins (EIGRP, etc.)  
- 🔌 Dans certains cas : **redémarrage** du switch  

Le CDP Flooding ne permet pas un MITM direct, mais **il perturbe et dégrade le réseau**, ce qui peut faciliter d’autres attaques.

---

# 🚀 Principe général de l’attaque

Un attaquant envoie des milliers de faux paquets CDP avec :

- de faux noms d’équipements
- de fausses adresses MAC
- de fausses versions IOS
- de faux ports

# Comment réaliser l'attaque 

```
sudo yersinia -I ==> se place en mode CDP ==> touche x ==> flooding cdp table
```

pour voir si l'attaque à eu lieu : 

```
show cdp neighbors
```

Ces paquets surchargent la mémoire et le CPU du switch Cisco.

---

# 🛡️ Comment s’en protéger ?

## ✅ Désactiver CDP sur les interfaces inutiles

C’est la protection **la plus importante**.

