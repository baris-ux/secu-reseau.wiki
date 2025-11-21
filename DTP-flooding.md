# DTP (Dynamic Trunking Protocol) et DTP Flooding

## 🎯 1. C’est quoi DTP ?

**DTP (Dynamic Trunking Protocol)** est un protocole Cisco qui sert uniquement à une chose :

👉 **Décider automatiquement si un port doit être en mode _trunk_ ou _access_.**

- **Port access** → un seul VLAN (comportement normal pour un PC)
- **Port trunk** → plusieurs VLAN transitent dessus (entre switches)

➡️ **Les ports utilisateurs (où se branchent les PC) ne doivent JAMAIS devenir trunk.**

---

## 🎯 2. Le problème

Si un port utilisateur est mal configuré (ex : `dynamic auto` ou `dynamic desirable`), alors :

- un appareil peut essayer de convaincre le switch
- de faire passer ce port en **mode trunk**

Un trunk sur un port utilisateur peut donner accès à plusieurs VLAN, ce qui est potentiellement dangereux.

---

## 🚨 3. Le “DTP Flooding”, c’est quoi ?

Ce n’est pas une attaque complexe.  
L’idée est simplement :

👉 envoyer plusieurs messages **DTP** depuis un port utilisateur  
👉 pour faire croire au switch qu’il parle à un vrai switch  
👉 et le pousser à **activer un trunk** sur ce port

Si le switch est mal configuré, il peut :

- activer un trunk sur un port utilisateur,
- laisser passer des VLAN non autorisés.

➡️ C’est avant tout un problème de **mauvaise configuration**, plus qu’une attaque élaborée.

---

# 🔒 Contre-mesure : empêcher totalement le DTP Flooding

### ✔️ **Désactiver DTP sur TOUS les ports utilisateurs**

C’est la protection principale.

- En configurant un port en **`switchport mode access`**, il ne peut **plus jamais** devenir trunk.
- Avec **`switchport nonegotiate`**, il n’envoie ni n’accepte aucun message DTP.

👉 **Avec ces deux configurations, le DTP Flooding devient impossible.**

---

Le bon paramétrage des ports utilisateurs garantit que seuls les liens entre switches peuvent devenir trunk, réduisant ainsi totalement le risque de mauvaise négociation DTP.
