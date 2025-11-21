# 🛑 DNS Cache Poisoning (Empoisonnement du cache DNS)

## 🎯 Qu’est-ce que le DNS ?

Le **Domain Name System (DNS)** est le service qui traduit les noms de domaine (ex : *google.com*) en adresses IP.  
Pour gagner du temps, les serveurs DNS **mémorisent temporairement** les réponses dans un *cache*.

Exemple :  
Si un utilisateur interroge `example.com`, le serveur DNS stocke la réponse pour la réutiliser rapidement.

---

# Qu’est-ce que le DNS Cache Poisoning ?

Le **DNS Cache Poisoning** (ou empoisonnement du cache DNS) consiste à faire enregistrer dans le cache d’un serveur DNS **une fausse correspondance nom de domaine → adresse IP**.

Conséquence :
- les utilisateurs légitimes demandant le domaine recevront **la fausse IP**, sans jamais interroger le vrai serveur DNS.

Ce type d’attaque vise à **rediriger le trafic** vers :
- un site malveillant  
- un serveur pirate  
- une page de phishing  
- un serveur contrôlé par l’attaquant  

---

# ⚠️ Effets d’un DNS Cache Poisoning

Une fois le cache modifié, un client peut être dirigé vers :

- une fausse page web (phishing)  
- un faux service (HTTPS, mail, VoIP, API…)  
- un serveur de mise à jour compromis  
- une machine contrôlée par un attaquant (MITM)  

L’attaque devient alors **invisible** pour l’utilisateur.

---

# 🧠 Comment un cache DNS peut être empoisonné ? (Vue pédagogique)

Un serveur DNS met en cache :
- le nom de domaine  
- l’adresse IP associée  
- un champ TTL (durée en secondes)

Si une réponse DNS **fausse** est enregistrée dans le cache, elle restera active jusqu’à expiration du TTL.  
Ce principe explique pourquoi la sécurité DNS est cruciale.

---

# 🔍 Symptômes d’un DNS Cache Poisoning

Voici les signes révélateurs :

## 1️⃣ Résolution incohérente
Ping d’un domaine connu renvoie une IP inhabituelle :



<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/6f3f8d31-378c-4a36-ac58-9ac6cb73e47f" />

