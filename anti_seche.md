# 🆘 Anti-Sèche NetPractice (Aucun calcul requis !)

Pas de panique avec les maths ! Pour NetPractice, on joue presque toujours sur le dernier chiffre du masque (le 4ème octet). Voici l'anti-sèche absolue à garder sous les yeux. Vous n'avez plus besoin de calculer, tout est listé ici !

Dans NetPractice, le jeu accepte aussi bien le masque "long" (ex: 255.255.255.128) que le masque "court" (ex: /25).

## 🟢 Masque /24 ou 255.255.255.0
- **Taille d'un bloc** : 256 (C'est tout le réseau)
- **IPs pour les machines** : 254 machines possibles.
- **Les blocs commencent par** :
  - Bloc unique : 0 (va de 0 à 255)
- *Note : Les 3 premiers nombres de l'IP doivent être identiques partout.*

## 🟡 Masque /25 ou 255.255.255.128
- **Taille d'un bloc** : 128 IPs
- **IPs pour les machines** : 126
- **Les 2 blocs commencent par** :
  - 0 (va de 0 à 127)
  - 128 (va de 128 à 255)

## 🟠 Masque /26 ou 255.255.255.192
- **Taille d'un bloc** : 64 IPs
- **IPs pour les machines** : 62
- **Les 4 blocs commencent par** :
  - 0 (va de 0 à 63)
  - 64 (va de 64 à 127)
  - 128 (va de 128 à 191)
  - 192 (va de 192 à 255)

## 🔴 Masque /27 ou 255.255.255.224
- **Taille d'un bloc** : 32 IPs
- **IPs pour les machines** : 30
- **Les 8 blocs commencent par** :
  - 0, 32, 64, 96, 128, 160, 192, 224
  - *(Ex: Le bloc 32 va de 32 à 63)*

## 🟣 Masque /28 ou 255.255.255.240
- **Taille d'un bloc** : 16 IPs
- **IPs pour les machines** : 14
- **Les 16 blocs commencent par** :
  - 0, 16, 32, 48, 64, 80, 96, 112, 128, 144, 160, 176, 192, 208, 224, 240
  - *(Ex: Le bloc 48 va de 48 à 63)*

## 🟤 Masque /29 ou 255.255.255.248
- **Taille d'un bloc** : 8 IPs
- **IPs pour les machines** : 6
- **Les blocs commencent par** :
  - 0, 8, 16, 24, 32, 40, 48, 56, 64, 72, 80, 88, 96, 104, 112, 120, 128... etc. (toujours +8)

## ⚫ Masque /30 ou 255.255.255.252
- **Taille d'un bloc** : 4 IPs
- **IPs pour les machines** : 2 (Parfait pour un câble direct entre deux routeurs !)
- **Les blocs commencent par** :
  - 0, 4, 8, 12, 16, 20, 24, 28, 32, 36, 40, 44, 48... etc. (toujours +4)
