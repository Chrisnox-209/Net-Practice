*Ce projet a été créé dans le cadre du cursus de l'école 42 par cpietrza.*

## Description
NetPractice est un exercice pratique général conçu pour introduire les bases des réseaux informatiques. Le but du projet est de configurer des réseaux simulés à petite échelle pour les faire fonctionner correctement en résolvant des problèmes de routage et d'adressage. Il sert d'introduction pratique pour comprendre comment les appareils communiquent à travers différents réseaux.

## Instructions
Pour lancer l'interface d'entraînement :
1. Téléchargez le fichier joint à la page du projet et extrayez-le.
2. Exécutez le script shell `run.sh`. Cela lancera un serveur web local.
3. Ouvrez votre navigateur web préféré et accédez à la page dédiée (généralement `http://localhost:49242`, ou exécutez `python3 -m http.server 49242` manuellement si le script échoue).

Exportation des configurations :
- Entrez votre login dans l'interface d'entraînement.
- Une fois que vous avez terminé un niveau avec succès, cliquez sur le bouton **Get my config** pour télécharger votre fichier de configuration.

Détails du rendu :
- Vous devez terminer les 10 niveaux disponibles.
- 10 fichiers de configuration exportés (un par niveau) doivent être placés à la racine de votre dépôt Git.

## Resources
Afin de réaliser ce projet, les concepts réseaux suivants ont été étudiés et compris :
- Adressage TCP/IP
- Masques de sous-réseau (subnet masks)
- Passerelles par défaut (default gateways)
- Routeurs et switchs
- Couches OSI

**Liens et tutoriels utiles :**
- [Comprendre l'adressage IP et le binaire (YouTube)](https://www.youtube.com/watch?v=HQUw0CfQWAM)
- [Le routage et les sous-réseaux expliqués (YouTube)](https://www.youtube.com/watch?v=S_EfcLo2Wv0)
- [Cours complet sur l'adressage IPv4 (IT-Connect)](https://www.it-connect.fr/les-adresses-ip-et-les-sous-reseaux/)

**Utilisation de l'IA :**
L'Intelligence Artificielle a été utilisée comme tuteur durant ce projet pour aider à clarifier des concepts réseaux complexes. Plus précisément, l'IA a fourni des analogies simplifiées pour expliquer comment les masques de sous-réseau divisent les blocs d'IP et comment les tables de routage dirigent le trafic entre différents sous-réseaux. Elle a également été utilisée pour aider à formater ce README selon les directives du projet. Aucune configuration n'a été copiée aveuglément ; toutes les solutions ont été profondément analysées et comprises avant d'être validées.
