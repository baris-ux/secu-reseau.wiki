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
