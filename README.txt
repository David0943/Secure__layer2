Projet : Securite de niveau 2 - attaque puis defense (lab CML-Free)
====================================================================

Contenu de ce dossier
----------------------
- R1.txt   : routeur - routage inter-VLAN, DHCP, NAT, SSH
- SW1.txt  : switch de distribution - racine STP
- SW2.txt  : switch d'acces - PC2, VICTIME (VLAN 10)
- SW3.txt  : switch d'acces - KALI (VLAN 10), SRV-WEB (VLAN 20)

Chaque fichier contient deux parties :
  1) la configuration de base (vulnerable, point de depart)
  2) la configuration securisee (a appliquer apres les attaques
     de demonstration)

Ordre d'application de la configuration securisee
----------------------------------------------------
  1. SW1
  2. SW2 et SW3
  3. Renouveler les baux DHCP de PC2 et VICTIME
     (sudo udhcpc -i eth0) pour remplir la table de bindings
     DHCP Snooping, necessaire a DAI et IP Source Guard
  4. R1 (SSH a la place de Telnet)

Identifiants apres securisation
----------------------------------
  utilisateur : admin
  mot de passe : Cisco123!
  acces : SSH (ip ssh version 2)

Correspondance protections / failles corrigees
---------------------------------------------------
  Mode access, nonegotiate, VLAN natif 999      -> VLAN hopping (DTP)
  Port-security                                  -> MAC flooding
  DHCP Snooping                                  -> DHCP starvation / rogue DHCP
  Dynamic ARP Inspection (DAI)                   -> ARP spoofing
  IP Source Guard                                -> IP spoofing
  BPDU Guard, Root Guard                         -> Prise de racine STP
  Storm Control                                  -> Tempete de broadcast
  SSH a la place de Telnet                       -> Vol de mot de passe en clair
  VLAN 666 sur ports inutilises, eteints         -> Ports non utilises
  Journalisation horodatee                       -> Tracabilite

Voir le rapport PDF complet (Rapport_securite_niveau2_CML.pdf)
pour le detail des attaques de demonstration, les captures et
l'analyse.
