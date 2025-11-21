# MAC Address Flooding

## 🔍 Qu’est-ce que le MAC Address Flooding ?

Un switch fonctionne en maintenant une table appelée **CAM table** (Content Addressable Memory).  
Cette table associe :

- une **adresse MAC**
- à un **port physique** du switch

Le switch utilise cette table pour savoir **sur quel port envoyer les trames**.

---

## 🚨 L’attaque “MAC Address Flooding”

L’objectif d’un attaquant est de **surcharger la CAM table** en envoyant des milliers de **fausses adresses MAC** très rapidement.

Lorsque la table est saturée :

- le switch **ne sait plus** sur quel port se trouvent les machines,
- il passe en mode **hub** (mode dégradé),
- et **diffuse les trames sur tous les ports**.

---

## 🎯 Pourquoi faire ça ?

Une fois que le switch se comporte comme un hub :

- ➡️ L’attaquant peut **intercepter des trames** qui ne lui étaient pas destinées (sniffing)
- ➡️ Il peut voir des informations sensibles :  
  identifiants, sessions non chiffrées, données internes, etc.

C’est une attaque :

- de type **Man-in-the-Middle passif**,  
- visant à provoquer une **perte de confidentialité** dans le réseau local.


le mac address flooding consiste à ce qu'un attaquant envoie pleins de mac addresse sur le switch afin de le sur

# Port Security (Contre-mesure contre le MAC Address Flooding)

**Port Security** est la protection numéro 1 utilisée sur les switches (Cisco, HP, Aruba, etc.) pour empêcher les attaques de type **MAC Address Flooding**.

## 🎯 À quoi sert Port Security ?

Port Security permet de :

- **Limiter le nombre d’adresses MAC apprises par port**  
  (ex : 1 pour un PC, 2 pour un PC + téléphone IP)

- **Autoriser uniquement certaines MAC**  
  (via des MAC statiques ou "sticky MAC")

- **Définir une action si la limite de MAC est dépassée :**
  - **shutdown** → le port est désactivé (err-disabled)  
  - **restrict** → les MAC non autorisées sont bloquées + logs  
  - **protect** → les MAC non autorisées sont ignorées (sans logs)

---

## 🔒 Résultat

Grâce à Port Security :

👉 **Impossible de flooder la table MAC (CAM table)**,  
car le port attaquant **ne peut pas injecter des milliers de MAC**.

Port Security est donc une défense essentielle contre les attaques de saturation de la table MAC et contre tout appareil non autorisé connecté sur un port utilisateur.
