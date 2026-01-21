<h1 align="center">Discord Tauri</h1>
<p align="center">
    Discord Tauri est un wrapper Discord en cours de développement créé avec <a href="https://tauri.studio">Tauri</a>.
</p>

---

# Objectif

Je me suis demandé : comment serait Discord s'il était construit avec Tauri ? Je ne pouvais qu'imaginer une utilisation mémoire ultra faible, alors j'ai obtenu une preuve de concept fonctionnelle en une semaine.

L'objectif de ce projet est non seulement de savoir comment serait Discord s'il était construit avec Tauri, mais aussi d'en apprendre davantage sur le fonctionnement interne de Discord et possiblement de faire connaître [Tauri](https://tauri.studio) à plus de personnes !

# Benchmarks

Réalisés avec la même procédure et sur le même système (WINDOWS).
Vos résultats varieront probablement, ce benchmark a été pris il y a plusieurs années.
Si ces résultats sont bons, c'est grâce à Tauri, pas parce que l'équipe de développement Discord est mauvaise.
Si ces résultats sont mauvais, Tauri reste une excellente bibliothèque ! Et bravo à Discord !

| Détail                                  | Discord Tauri | Discord   |
| --------------------------------------- | ------------- | --------- |
| Taille de l'installateur                | 2,83 MiB      | 67,57 MiB |
| Taille installée (sans cache)           | 20 MiB        | 326 MiB   |
| Utilisation mémoire maximale            | 650 MB        | 630 MB    |
| Utilisation mémoire moyenne (après load)| 550 MB        | 535 MB    |
| Utilisation mémoire minimale (après load)| 500 MB       | 490 MB    |
| Temps de lancement                      | 5,08s         | 7,41s     |

Les résultats suivants ont été obtenus avec un compte presque neuf : 3 serveurs, 1 ami.

| Détail                                  | Discord Tauri | Discord   |
| --------------------------------------- | ------------- | --------- |
| Utilisation mémoire maximale            | 580 MB        | 640 MB    |
| Utilisation mémoire moyenne (après load)| 512 MB        | 516 MB    |
| Utilisation mémoire minimale (après load)| 460 MB       | 450 MB    |
| Temps de lancement                      | 3,06s         | 2,83s     |

---

# Liste des fonctionnalités

- [x] Encapsulation de Discord
- [x] Extensibilité avec les plugins Tauri
- [x] Chargement ultra rapide
- [x] Icône système (Tray)
- [ ] Support Rich Presence
- [ ] Notifications
- [x] Redimensionnement de fenêtre
- [ ] Glisser-déposer de fichiers
- [ ] Push To Talk
- [ ] Paramètres personnalisés
- [x] Fonctionne sur Linux

---

# Compilation

Vous pouvez trouver les instructions de compilation sur le [wiki](https://github.com/DiscordTauri/discord-tauri/wiki) !

---

# FAQ

### Qu'est-ce que Discord Tauri ?

C'est un wrapper Discord qui utilise la bibliothèque légère [Tauri](https://tauri.studio). Dans l'état actuel du développement, nous reproduisons le comportement du client Discord original.

### Est-ce que cela viole les conditions d'utilisation de Discord ?

Oui. Chaque mod Discord va à l'encontre des CGU, bien que Discord ne semble pas trop s'en préoccuper pour le moment. Citant [l'article de Wired sur BetterDiscord](https://www.wired.com/story/betterdiscord-lets-users-mod-chat-app/) : "BetterDiscord n'est pas une application officiellement approuvée et viole probablement les conditions d'utilisation de Discord, qui interdisent la modification de Discord. Mais le logiciel a été installé plus de 5,3 millions de fois depuis 2015, et ses développeurs affirment ne pas avoir vu Discord prendre des mesures contre les utilisateurs pour modification du client".

### Ce projet est-il abandonné ?

Non. Mais je suis en projet et il est difficile d'ajouter des fonctionnalités et de corriger des bugs tout en devant faire mes devoirs.

### Attendez, ce n'est pas si léger que ça. Que se passe-t-il ?

Eh bien, considérez Tauri et Electron comme des navigateurs. Lorsque vous avez une application comme Discord, qui contient beaucoup d'images, l'utilisation de la RAM explose. La seule façon de créer un client Discord "vraiment léger" serait de créer une interface native avec quelque chose comme Qt.
