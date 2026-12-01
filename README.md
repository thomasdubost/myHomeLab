# Homelab — services auto-hébergés

Je fais tourner plusieurs services personnels sur un serveur équipé de **ZimaOS**. Ce homelab me permet de découvrir l’hébergement de services, leur configuration et leur maintenance.

## Services hébergés

- **Serveur Minecraft** — hébergement d’un serveur de jeu.
- **Cloudflare Tunnel** — accès distant à certains services sans exposer directement le serveur.
- **Immich** — gestion et consultation de ma photothèque personnelle.
- **Pi-hole** — filtrage DNS et blocage de domaines indésirables sur le réseau.

## Compétences explorées

- Installation et gestion de services auto-hébergés
- Administration d’un serveur avec ZimaOS
- Accès distant via un tunnel Cloudflare
- Gestion de services réseau et DNS
- Maintenance d’un environnement personnel

## Schéma simplifié

```text
Internet
   │
   └── Cloudflare Tunnel
          │
          └── Serveur ZimaOS
                 ├── Minecraft
                 ├── Immich
                 └── Pi-hole
Ce schéma est indicatif : il ne détaille pas les règles réseau ni la configuration interne du serveur.
Sécurité et confidentialité
Ce dépôt ne contient pas de fichiers de configuration réels, d’identifiants ou de données personnelles. Les noms de domaine, adresses IP, clés et jetons sont volontairement omis.
À propos
Ce projet évolue au fil de mes expérimentations. Je pourrai y ajouter des informations non sensibles sur les choix techniques, la maintenance et les améliorations apportées au homelab.
