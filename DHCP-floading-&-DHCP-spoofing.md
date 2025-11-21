# 🛑 Attaque : DHCP Flooding & DHCP Spoofing

## 🎯 Qu’est-ce que le DHCP ?

Le protocole DHCP (Dynamic Host Configuration Protocol) attribue automatiquement aux clients :
- une adresse IP  
- un masque  
- une passerelle  
- un DNS  
- une durée de bail (lease)

Il fonctionne en **broadcast**, ce qui le rend vulnérable à plusieurs attaques.

---

# 1. DHCP Flooding (ou DHCP Starvation)

## ⚡ Définition

Le **DHCP Flooding** consiste à envoyer massivement de fausses requêtes DHCP (DISCOVER/REQUEST), chacune semblant provenir d'un “nouveau client”.  
Le serveur DHCP :

- réserve une adresse pour chaque “faux client”
- remplit rapidement son pool d’adresses
- finit par ne plus avoir d’IP à distribuer

👉 Résultat :  
**Les vrais clients ne peuvent plus obtenir d’adresse IP.**

---

## ⚠️ Conséquences du DHCP Flooding

- ❌ Épuisement du pool DHCP  
- 🙅 Perte de connectivité réseau pour les clients légitimes  
- 🌐 Incapacité d’accéder au LAN / Internet  
- 📉 Perturbation des services dépendant du DHCP (VoIP, WiFi, PC entreprise)  

Il s’agit d’une attaque **DoS réseau** visant l’infrastructure DHCP.

---

# 2. DHCP Spoofing (Rogue DHCP)

## ⚡ Définition

Le **DHCP Spoofing** consiste à déployer un **faux serveur DHCP** sur le réseau afin de :
- répondre **plus vite** que le serveur légitime
- fournir une **configuration IP malveillante** au client

L’attaquant peut ainsi imposer :
- une **fausse passerelle par défaut**  
- un **DNS contrôlé par l’attaquant**  
- un **serveur TFTP/DHCP option 66/67 falsifié**  
- un **sous-réseau incorrect**  

👉 Objectif final : **redirection du trafic / Man-in-the-Middle (MITM)**.

---

# Combinaison : DHCP Flooding + DHCP Spoofing

C’est le scénario typique :

1. L’attaquant sature le serveur DHCP légitime → pool épuisé  
2. Le serveur ne peut plus répondre  
3. Le faux serveur DHCP prend la relève  
4. Les clients obtiennent une configuration malveillante

➡️ On parle alors de **DHCP Starvation + Rogue DHCP**, très dangereux.

---

# 🔍 réalisation de l'attaque 

```
sudo yersinia -I
```
il faut ensuite se placer sur le mode dhcp, appuyer sur x et selectionner sending DISCOVER packet

sur le routeur (qui fait office de dhcp)

```
show ip dhcp binding
```

et de la vous verrez que le routeur a attribué plein d'ip en dhcp et le pool est vide 

et de la si on actve le routeur dhcp pirate et le pc, le pc recevra l'ip en dhcp sur serveur pirate et ce avec une passerelle qui pointe vers le red-01


## 🛡️ Contre-mesure : DHCP Snooping

La protection la plus efficace contre le DHCP Spoofing est **DHCP Snooping**.

Lorsqu’il est activé :

- Le switch classe les ports en :
  - **trusted** (ports fiables, où se trouve le vrai serveur DHCP)
  - **untrusted** (ports utilisateurs)

- Les **réponses DHCP** ne sont autorisées **qu’en provenance des ports trusted**.

- Toute réponse DHCP provenant d’un port **untrusted** est **automatiquement bloquée**.

- (Optionnel mais courant) : si le nombre de requêtes **DHCP Discover** provenant d’un port untrusted est trop élevé  
  → le *rate limiting DHCP* peut **désactiver le port** pour protéger le réseau.

➡️ Cela empêche totalement un faux serveur DHCP de fonctionner sur un port utilisateur.



