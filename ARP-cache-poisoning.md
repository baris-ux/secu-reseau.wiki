# ARP et ARP Cache Poisoning

## 🧠 1. ARP, c’est quoi ?

Dans un réseau local (LAN), un PC communique en utilisant :

- une **adresse IP** (ex : 192.168.1.10)
- une **adresse MAC** (ex : AA:BB:CC:DD:EE:FF)

Pour envoyer un paquet à une IP dans le LAN, le PC doit connaître la **MAC associée** à cette IP.

Si cette information n’est pas encore connue, le PC envoie une requête ARP :

🖥️ **« Qui a l’IP 192.168.X.X ? Donne-moi ta MAC ! »**

L’appareil qui possède cette IP répond :

📡 **« C’est moi ! Ma MAC est XX:XX:XX:XX:XX:XX. »**

Le PC enregistre alors cette correspondance IP ↔ MAC dans son **cache ARP**.

➡️ ARP sert pour *toute IP du même réseau*, pas seulement pour la passerelle.

---

## 🔥 2. ARP Cache Poisoning : explication simple

Le **ARP cache poisoning** (ou ARP spoofing) consiste à envoyer de **fausses réponses ARP** pour tromper un appareil du réseau.

👉 **L’attaquant fait croire que sa MAC correspond à l’IP d’un autre appareil**  
(souvent la passerelle par défaut ou une machine à cibler).

Conséquence :

- la victime met une **fausse information** dans son cache ARP,
- elle envoie son trafic à la **MAC de l’attaquant** au lieu de la bonne machine,
- l’attaquant peut **intercepter le trafic** (Man-in-the-Middle),
- puis le **relayer** vers la vraie destination pour rester discret.

C’est une attaque locale (LAN) qui vise à **rediriger le trafic** via l’attaquant.

---

Ce mécanisme est possible car ARP ne vérifie *pas* l’authenticité des réponses, ce qui en fait un protocole vulnérable sans protections supplémentaires.
