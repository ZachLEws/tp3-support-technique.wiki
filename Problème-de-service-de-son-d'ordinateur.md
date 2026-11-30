# Comment faire sortir du son d'un ordinateur Windows

> **Catégorie**: Logiciel | **Complexité**: Faible | **Urgence**: Élevée<br>
> **Mots-clés**: `Audio`, `service`, `Windows`, `périphérique`


## Objectif
Cette procédure démontre comment sortir du son dans un ordinateur et dans un laptop.  Ce problème se produit si l'ordinateur indique qu'aucun périphérique audio est disponible et que le l'icône de volume affiche un X dans un rond. 

## Portée
Applicable aux clients avec le système d'exploitation Windows et que le son ne fonctionne pas.

## Étapes
### 1. Vérification des périphériques
* Diriger vers le **Gestionnaire des périphériques** (raccourci: icône Windows + X, puis cliquez sur Gestionnaire des périphériques)
<img width="282" height="564" alt="raccourci" src="https://github.com/user-attachments/assets/b0aff12e-5758-4d49-878e-a5787c1f3d70" />
 
* Cliquer sur "Contrôleurs audio, vidéo et jeu" et vérifier si **Realtek(R) Audio** est dans cette section
<img width="858" height="250" alt="périphérique" src="https://github.com/user-attachments/assets/7d7db8f0-15f6-4d12-9c76-cb24d472f75f" />

* Si **Realtek(R) Audio** est bien dedans, cela veut dire que c'est un problème de services.  Sinon, veuillez-vous renseigner à une autre procédure

### 2. Vérifier les services
* Dirigez-vous vers les **Services** (raccourci: icône Windows + R et tapez services.msc)
<img width="772" height="480" alt="services" src="https://github.com/user-attachments/assets/8972c383-533a-497c-9d40-12e4cdaa77dd" />

* Chercher **Audio Windows** et vérfier si le seul option est de **Démarrer le service**
<img width="434" height="484" alt="Capture d’écran 2026-11-30 120300" src="https://github.com/user-attachments/assets/4dd85a09-5573-4f1a-a234-1e9eff15c221" />

* Si c'est le cas, démarrer le.

### 3. Tester l'audio
* Appuyer sur l'icône de volume et jouer un peu avec le curseur.
* S'il joue un son, c'est-à-dire que le problème est réglé.
* Si le problème persiste, veuillez-vous renseigner à une autre procédure