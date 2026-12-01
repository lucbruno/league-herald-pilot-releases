<div align="center">
<img src="docs/views/icon.png" width="112" height="112" alt="Icône de League Herald Pilot">

# League Herald Pilot

Un compagnon de bureau pour League of Legends sous Windows : il pilote ta sélection des champions, annonce la partie à voix haute, ajoute quelques aides en jeu et enregistre tes parties.

[![Télécharger](https://img.shields.io/badge/T%C3%A9l%C3%A9charger-installateur%20Windows-c8aa6e?style=for-the-badge&labelColor=010a13)](https://github.com/lucbruno/league-herald-pilot-releases/releases/latest/download/League-Herald-Pilot-Setup.exe)
[![Guide](https://img.shields.io/badge/Guide-utilisation-0ac8b9?style=for-the-badge&labelColor=010a13)](#utilisation)
[![English](https://img.shields.io/badge/English-version-a09b8c?style=for-the-badge&labelColor=010a13)](README.en.md)

</div>

---

Ce qu'elle fait, en six onglets :

- **Pick & Ban** : acceptation de la file, une liste de picks et une liste de bans par rôle, les sorts d'invocateur de chaque pick, la bonne page de runes, des conseils de matchup.
- **Assistance vocale** : une voix annonce le début de partie, l'arrivée des sbires et chaque objectif majeur avant son apparition. Tu peux mettre tes propres sons.
- **Live** : les écarts d'or sur le tableau des scores (Tab), un suivi des sorts d'invocateur ennemis, et des minuteurs d'inhibiteurs et de buffs.
- **Stats** : un tableau des 10 joueurs (rang, winrate, parties récentes) sur un raccourci, un rapport de fin de partie, et ton historique.
- **Enregistrement** : enregistre chaque partie automatiquement, avec des chapitres à tes kills, tes morts et aux objectifs.
- **Réglages** : langue, démarrage, clé API Riot, compte, export et import.

<img src="docs/views/fr/pickban.png" width="560" alt="Onglet Pick & Ban : listes de picks et de bans par rôle avec les sorts d'invocateur, et les réglages d'automatisation">

Tout tourne sur ton PC. L'application ne parle qu'aux API locales officielles de Riot : le client League (LCU) pour la sélection des champions, et l'API Live Client Data, en lecture seule, pour l'horloge de la partie. Elle ne lit pas la mémoire du jeu et n'injecte rien. Les aides en jeu sont de simples fenêtres transparentes affichées par-dessus le jeu.

## Installation

1. Télécharge **[League-Herald-Pilot-Setup.exe](https://github.com/lucbruno/league-herald-pilot-releases/releases/latest/download/League-Herald-Pilot-Setup.exe)** et lance-le.
2. L'installateur n'est pas signé, donc Windows SmartScreen affiche « Windows a protégé votre PC ». Clique **Informations complémentaires → Exécuter quand même**.
3. Pour les annonces vocales en français : installe la voix Windows française (Paramètres → Heure et langue → Langue et région → Ajouter Français, avec **Synthèse vocale** cochée).

L'application se met à jour toute seule quand une nouvelle version est publiée ici. Pour la désinstaller, passe par **Applications → Applications installées** dans Windows.

## Utilisation

Lance l'application, puis le client League. Par défaut, la fenêtre se colle à droite du client et le suit quand tu le réduis ou le restaures.

Tout est désactivé par défaut, sauf les annonces vocales. Active ce que tu veux dans chaque onglet. Chaque changement est enregistré tout de suite.

**Boutons de la barre de titre :**

| Bouton | Ce qu'il fait |
|---|---|
| **Stats** | Ouvre ou ferme le rapport de ta dernière partie (hors partie seulement). |
| **Mon historique** | Ouvre ton historique de parties dans la fenêtre des stats. |
| **Replay** | Ouvre la dernière vidéo enregistrée. |
| **op.gg** | Ouvre la page op.gg de ta partie en cours dans le navigateur. Pas besoin de clé API. |
| **Cloche** | Les problèmes récents, par exemple une page de runes qui n'a pas pu être importée. |
| **Réduire** | Passe au widget réduit (voir plus bas). |

**Mode d'affichage :** les aides en jeu (tableau Tab, suivi des sorts, minuteurs, panneau des stats) ne s'affichent qu'en mode **Sans bordure** ou **Fenêtré**. En **Plein écran** exclusif, le jeu les recouvre. La voix et l'enregistrement marchent dans tous les modes.

### Widget réduit

<img src="docs/views/fr/mini.png" width="320" alt="Widget réduit : statut, rôle, pick et ban pendant la sélection des champions">

Le bouton réduire de la barre de titre transforme l'application en petit widget. Il affiche le statut (en attente, file trouvée, champ select, en partie), ton rôle, ton pick et ton ban, les LP de la session, et les boutons **Stats** et **Replay**. Les réglages se changent dans la grande fenêtre. Chaque mode garde sa propre taille de fenêtre.

### Sélection des champions : onglet Pick & Ban

#### Listes de picks et de bans

Pour chaque rôle (Top, Jungle, Mid, ADC, Support), tu as une liste **Picks** et une liste **Bans**, par ordre de priorité. Tape un nom dans **Ajouter un champion…** pour en ajouter un. Glisse-dépose pour réordonner, et clique le ✕ pour en retirer un. Si ton premier choix est banni ou déjà pris, l'application passe au suivant.

Chaque pick a deux cases, **D** et **F**, pour ses sorts d'invocateur. Ils sont appliqués une seule fois, quand ce champion est sélectionné, et tu peux encore les changer dans le client ensuite. Une case vide ne touche pas à tes sorts. Si tu choisis le sort déjà présent dans l'autre case, les deux s'échangent.

Les onglets au-dessus des listes sont **Global**, **Solo/Duo**, **Flexible** et **Normale (draft)**. Dans une file qui a son onglet, ses listes passent en premier. Quand elles sont vides, ou que tous leurs champions sont pris ou bannis, les listes **Global** prennent le relais.

L'automatisation fonctionne en Solo/Duo, Flexible, Normale (draft) et en parties personnalisées. Elle ne s'active pas dans un salon League Classic, dont les champions forment une liste à part.

#### Automatisations

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Accepter la file automatiquement | Non | Accepte la fenêtre « Partie trouvée ». |
| Accepter automatiquement les échanges d'ordre de pick | Non | Accepte les demandes d'échange d'ordre (1er pick, 2e pick…). Les échanges de rôle et de champion ne sont jamais acceptés automatiquement. |
| Sélectionner ma page de runes selon le champion + rôle | Non | Une fois ton champion verrouillé, active ta page existante dont le nom contient le rôle et le champion (voir plus bas). |
| ↳ Sans page correspondante : créer la page recommandée par Riot | Non | Si aucune page ne correspond, crée la page recommandée par Riot, nommée RÔLE + CHAMPION. Échoue si tous tes emplacements de pages sont pleins. |
| ↳↳ Utiliser la page méta OP.GG plutôt que celle de Riot | Non | La page créée vient d'OP.GG. Si OP.GG n'est pas disponible, la page de Riot est utilisée. |
| Proposer la page de runes méta (OP.GG) après le verrouillage | Non | Affiche la page d'OP.GG avec son taux de victoire et un bouton **Importer la page de runes**. |
| Rang de référence (OP.GG) | Diamant+ | Le rang dont les statistiques OP.GG sont utilisées. |
| Délai avant le pré-pick | 0 s | Attend ce temps après l'ouverture de la sélection avant de survoler ton pick. |
| Verrouiller le pick à | 5 s restantes | Verrouille ton pick quand il reste ce temps. L'application ne verrouille jamais à moins de 3 s. |
| Accepter la file à | 5 s restantes | Quand accepter la partie trouvée. |
| Ban à | 5 s restantes | Quand verrouiller le ban. |

**Nommer ses pages de runes.** L'application cherche une page dont le nom contient le rôle et le champion, par exemple « MID VELKOZ » ou « Support Vel'Koz ». Mots de rôle reconnus : mid, jgl ou jungle, bot ou adc, supp ou support, top. Majuscules, accents et apostrophes sont ignorés. Si une seule page mentionne le champion, elle est choisie même sans rôle dans son nom. La page n'est appliquée qu'une fois : si tu en choisis une autre à la main ensuite, elle reste.

#### Conseils de matchup

<img src="docs/views/fr/tips.png" alt="Conseils de matchup : ta voie, le jungler ennemi et les objectifs pendant la sélection des champions">

Quand les **Conseils de matchup** sont activés (dans l'onglet **Stats**), une carte au-dessus des listes montre ton matchup de voie, le jungler ennemi, ton jungler et les objectifs. Chaque partie se prépare dès que ses champions sont verrouillés, jamais sur un survol. Au début de la partie, les vrais rôles corrigent ceux qui avaient été devinés. Les mêmes conseils apparaissent dans le widget réduit et dans le panneau du raccourci en jeu. Tes propres stats viennent de ton historique sur ce PC. Faille de l'invocateur uniquement.

### Onglet Assistance vocale

<img src="docs/views/fr/voice.png" width="560" alt="Onglet Assistance vocale : volume, annonces personnalisées et objectifs">

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Activer les annonces vocales | Oui | Active ou coupe toutes les annonces. |
| Volume | 50 % | 50 % correspond au volume normal du système. Au-delà, la voix est amplifiée jusqu'à 10 fois, pour l'entendre par-dessus le jeu. **Tester** joue un exemple. |
| Annoncer le début de partie | Oui | Parle au début de la partie. |
| Annoncer à | 5 s | Temps de jeu de l'annonce de début de partie. |
| Annonces personnalisées | 3 lignes | N'importe quelle phrase, lue à un temps de jeu en secondes. Les annonces des sbires sont déjà prêtes : 0:20, 0:30 et 0:55. **+ annonce** en ajoute une, ✕ en retire une. |
| Annoncer les objectifs | Non | Annonce le crabe, les larves, le dragon, le héraut et le Nashor. Chacun peut être désactivé. |
| Annoncer avant l'objectif | 45 s | Combien de temps avant l'apparition l'annonce est lue. |

**Tes propres sons.** Chaque annonce a un emplacement ♫. Dépose un fichier audio dessus (wav, mp3, ogg…) pour remplacer la voix Windows sur cette ligne. Clique le ✕ du fichier pour revenir à la voix.

**Avancé : temps d'apparition.** Pour chaque objectif, tu peux changer la première apparition et la réapparition, en secondes de jeu. Le dragon et le Nashor sont réannoncés après chaque prise, grâce aux événements de la partie. Une réapparition à 0 veut dire première apparition seulement. Une fois l'âme du dragon prise, le dragon Ancestral passe automatiquement à 6 minutes. Si un patch change les temps, change-les ici.

| Objectif | Première apparition | Réapparition |
|---|---|---|
| Crabe | 2:55 | aucune |
| Larves | 8:00 | aucune |
| Dragon | 5:00 | 5:00 |
| Héraut | 15:00 | aucune |
| Nashor | 20:00 | 6:00 |

### En jeu : onglet Live

<img src="docs/views/fr/live.png" width="560" alt="Onglet Live : session, écarts d'or, suivi des sorts ennemis et minuteurs">

Le bloc **Session** en haut montre l'état du client et ta session Solo/Duo : LP par partie, série, tendance, LP jusqu'à la division suivante, winrate de la saison et pic de la session. Les boutons **op.gg** et **Voir les stats de la dernière partie** sont là aussi.

#### Écarts d'or sur le tableau des scores (Tab)

<img src="docs/views/game/tab.png" alt="Tableau des scores (Tab) en jeu : écart d'or sur chaque ligne et total d'équipe en haut, cooldowns des sorts ennemis (250, 251) sur les icônes du tableau">

Pendant que tu maintiens **Tab**, l'application écrit l'écart d'or de chaque voie au milieu du tableau des scores : vert quand ton camp est devant, rouge quand c'est l'ennemi. L'écart est la valeur boutique des objets portés par chaque joueur, sans les consommables utilisés ni l'or non dépensé.

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Afficher les écarts d'or pendant que Tab est maintenu | Non | Active la fonction. |
| Écart par voie | Oui | Un écart par ligne du tableau. |
| Écart d'équipe | Oui | L'écart total, au-dessus de la première ligne. |
| Première ligne du tableau (% hauteur) | 29,5 | Avancé. Position verticale de la première ligne. |
| Espacement des lignes (% hauteur) | 6,9 | Avancé. Distance entre deux lignes. |
| Écart d'équipe : position horizontale / verticale (%) | 50 / 22,5 | Avancé. Où se place le total d'équipe. |
| Mode calibrage | Non | Avancé. Garde l'overlay affiché avec des lignes-guides, sans tenir Tab, pour ajuster les valeurs ci-dessus. |

Les positions par défaut ont été mesurées en 1920×1080. Avec une autre résolution ou une autre taille de HUD, active le mode calibrage dans une partie d'entraînement et ajuste les deux valeurs en % jusqu'à ce que les nombres tombent sur les lignes.

#### Sorts d'invocateur ennemis

<img src="docs/views/game/widget.png" width="405" alt="Widget des sorts ennemis : les 5 ennemis avec leurs sorts d'invocateur et les décomptes en cours">

Un petit widget liste les 5 ennemis et leurs sorts d'invocateur.

- **Clic gauche** sur un sort : lance son vrai cooldown.
- **Double-clic** pendant le décompte : retire 5 secondes.
- **Clic droit** : le remet à zéro.

Le cooldown tient compte de la hâte des sorts d'invocateur. Les bottes de Lucidité sont lues dans les objets de l'ennemi au moment du clic. Cosmic Insight est lu grâce à ta clé API Riot si elle est renseignée. Sinon, l'application le suppose quand l'ennemi joue l'arbre Inspiration, et le point sur son icône le corrige d'un clic. Déplace le widget par son bandeau, redimensionne-le par le coin, et verrouille-le avec le cadenas.

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Afficher le widget des sorts ennemis en jeu | Non | Active le widget. |
| Démarrer le décompte avec N secondes déjà écoulées | 0 s | Compense ton temps de réaction entre le sort et ton clic. |
| Afficher le retour des Flash ennemis | Non | Une ligne sous le widget, par exemple « TOP 6:30, MID 10:20 », en temps de jeu, à recopier dans le chat. |
| N'afficher le widget que lorsque Tab est enfoncé | Non | Cache le widget jusqu'à ce que tu tiennes Tab. Déverrouillé, il reste visible pour que tu puisses le déplacer. |
| Afficher les décomptes sur le tableau des scores (Tab) | Oui | Les décomptes en cours apparaissent aussi par-dessus les vraies icônes de sorts du tableau. Cliquer un sort à cet endroit le lance aussi. |
| Transparence du fond du widget | 10 % | 100 % n'affiche que les icônes. |
| Décomptes sur Tab : positions | calibrées en 1080p | Avancé. Position horizontale côté bleu et côté rouge, première ligne, espacement des lignes, écart entre les deux sorts. |
| Synchroniser les cooldowns ennemis avec les coéquipiers | Non | Tes coéquipiers qui utilisent l'application dans la même partie voient les décomptes que tu lances, et tu vois les leurs. L'appairage est automatique. Seuls les décomptes sont envoyés ; désactivé, rien n'est envoyé. |

#### Minuteurs de réapparition

<img src="docs/views/fr/respawn.png" width="300" alt="Widget des minuteurs : décomptes des inhibiteurs et des buffs">

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Afficher un widget des décomptes | Non | Quand un inhibiteur ou une tourelle du Nexus tombe, ou qu'une équipe prend le Nashor ou le dragon Ancestral, un décompte apparaît : inhibiteur 5:00, tourelle du Nexus 3:00, buff Nashor 3:00, buff Ancestral 2:30. Vert = ton camp, rouge = l'ennemi. |
| Transparence du fond du widget | 10 % | Avancé. 100 % n'affiche que les décomptes. |

### Onglet Stats

<img src="docs/views/fr/stats.png" width="560" alt="Onglet Stats : historique des joueurs, rapport de fin de partie, conseils, scouting et apparence">

Le tableau des joueurs et le rapport de fin de partie ont besoin d'une **clé API Riot**. Elle est gratuite ; voir [Réglages](#réglages).

#### Historique des joueurs

Tes parties enregistrées s'affichent d'abord. Cherche un joueur croisé dans une partie enregistrée, puis ouvre une de ses parties dans la fenêtre des stats, de son point de vue. **Cette saison avec toi** montre ton bilan avec et contre ce joueur depuis le 1er janvier. Rien n'est redemandé à Riot : seules les parties déjà sur ton PC sont utilisées.

#### Rapport de fin de partie

<img src="docs/views/fr/postgame.png" alt="Rapport de fin de partie : tableau des scores, dégâts, courbe d'avance en or et objets achetés">

Riot publie ses statistiques 1 à 2 minutes après la fin de la partie. Le rapport montre alors la participation aux kills, la répartition des dégâts, la vision, l'avance en or au fil du temps, les achats de chaque joueur et de courtes étiquettes. Ouvre-le avec le bouton **Stats**.

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Analyser la dernière partie | Non | Récupère et garde le rapport de ta dernière partie. |
| Ouvrir le rapport automatiquement à la fin de la partie | Non | Ne s'ouvre jamais pendant la sélection des champions ni en partie. |
| Désigner le meilleur et le pire joueur de la partie | Non | Une étiquette pour rire, sur le joueur le mieux et le moins bien noté. |
| Afficher la note de chaque joueur | Non | Une note relative au rôle sur chaque ligne : 100 = une partie moyenne. |
| Équipes dans le rapport de fin de partie | Classique | Classique (même sens), miroir avec les champions sur les bords, ou miroir avec les champions au centre. |

#### Conseils de matchup

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Conseils de matchup | Non | Ta voie, le jungler ennemi et les objectifs, pendant la sélection et dans le panneau du raccourci. |
| Utiliser le serveur | Non | Ajoute les données Master+ : matchups, builds, picks et bans suggérés pour ton rôle. Demande un compte connecté. Seuls les champions, les rôles, la file et la langue sont envoyés, jamais ton Riot ID. |
| Mes stats : parties classées uniquement | Non | Tes propres chiffres ne comptent que les parties classées. |

#### En partie : tableau des joueurs (scouting)

<img src="docs/views/game/scout.png" alt="Tableau des joueurs en partie : rang, winrate, parties récentes et badges des 10 joueurs">

Au début de la partie, l'application cherche les 10 joueurs : rang, winrate, parties récentes, et des badges comme SMURF, série de victoires ou de défaites, AUTOFILL (hors de son rôle principal) et son bilan sur le champion joué. Elle montre aussi si tu as récemment joué avec ou contre chaque joueur. Avec une clé personnelle, le tableau se remplit en 1 à 2 minutes : les rangs d'abord, puis les parties récentes.

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Scouter les 10 joueurs en début de partie | Non | Active le scouting. |
| Raccourci en jeu : afficher/masquer le panneau des stats | Non | Permet d'ouvrir le tableau en jeu. |
| Raccourci du panneau | Ctrl+X | Clique le champ et appuie sur une combinaison de touches. Le raccourci ne marche qu'en partie. |
| Champions dans le panneau | Sur les bords | Sur les bords comme Tab, ou au centre avec les stats vers l'extérieur. |
| Sans clé valide : ouvrir op.gg automatiquement en début de partie | Non | Une solution de repli sans clé Riot. |
| Afficher les rangs des joueurs sur le Tab | Non | Un badge de rang à côté de chaque nom sur Tab. Ses deux positions horizontales sont dans Avancé. |

#### Apparence du panneau de stats

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Ouvrir le panneau de stats sur le second écran | Non | En partie, il s'ouvre sur l'écran qui n'affiche pas le jeu. |
| Thème du panneau de stats | Sombre | Sombre ou clair. |
| Opacité du panneau des stats | 90 % | Plus bas, on voit davantage le jeu derrière. |

Le panneau se déplace par son bandeau et se redimensionne par son coin ; il garde sa taille et sa position. **Échap** le ferme.

### Onglet Enregistrement

<img src="docs/views/fr/recording.png" width="560" alt="Onglet Enregistrement : dossier, nombre de vidéos, micro, chapitres et qualité">

Une fois activé, chaque partie est enregistrée du chargement à la fin : l'écran du jeu, le son du PC (jeu, Discord…) et ton micro. Les événements cochés deviennent des chapitres dans le fichier vidéo ; tu peux sauter dessus dans VLC. Le fichier s'appelle « joueur - champion VS adversaire ».

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Enregistrer automatiquement chaque partie | Non | Active l'enregistrement. |
| Dossier des vidéos | Vidéos\League Herald Pilot | **Choisir…** le change, **Ouvrir le dossier** l'ouvre. |
| Nombre maximum de vidéos conservées | 20 | Au-delà, les plus anciennes sont supprimées. 0 les garde toutes. |
| Enregistrer aussi mon micro | Oui | Ajoute ton micro. |
| Écran à enregistrer | Auto | Auto prend l'écran où se trouve le jeu. |
| Chapitres | tous cochés | Mes kills, mes morts, mes assists, objectifs (drake, Nashor, héraut, larves), tourelles, inhibiteurs, multikills et aces. |
| Placer les chapitres N secondes avant l'événement | 0 s | Sauter sur un chapitre tombe alors juste avant l'action. 60 s au maximum. |
| Source du son du PC | Sortie par défaut | **Sortie par défaut** suit le périphérique Windows par défaut. Choisir un périphérique précis l'enregistre directement, sur une piste séparée calée sur la vidéo. |
| Micro à enregistrer | Périphérique par défaut | Choisis un micro. **Actualiser les périphériques** recharge les listes. |
| Volume enregistré du micro | 100 % | Niveau du micro dans le mix, jusqu'à 1000 %. Un gain très élevé peut saturer. |
| Images par seconde | 60 | Avancé. 30 ou 60. |
| Résolution | 1080p | Avancé. Native, 1080p ou 720p. |
| Débit vidéo à 1080p30 | 8 Mbps | Avancé. Ajusté à la vraie résolution et aux images par seconde : 8 Mbps deviennent environ 16 Mbps en 1080p60. |
| Démarrer N secondes après l'apparition du jeu | 5 s | Avancé. Évite le bureau au début. |
| Volume enregistré du son du PC | 100 % | Avancé, périphérique précis seulement. Ce mode capte le son après le volume Windows, souvent bas. |
| Décalage son du PC / vidéo | 0 ms | Avancé, périphérique précis seulement. Positif retarde le son, négatif l'avance. |

La vidéo contient une piste **Mix** (son du PC plus micro), et aussi les pistes brutes **System** et **Mic** pour le montage. **Clip test (10 s)** enregistre 10 secondes de ton bureau pour vérifier tes réglages. **Ouvrir la dernière vidéo** ouvre le dernier fichier.

### Réglages

<img src="docs/views/fr/settings.png" width="560" alt="Onglet Réglages : langue, démarrage, clé API Riot, compte et export">

| Option | Défaut | Ce qu'elle fait |
|---|---|---|
| Langue | Français | Français ou anglais, pour toute l'application et la voix. |
| Coller la fenêtre à droite du client League | Oui | Suit aussi réduire et restaurer. |
| Démarrer avec Windows | Non | L'application tourne en arrière-plan et sa fenêtre s'ouvre et se ferme avec le client League. |
| Mode widget réduit | Non | Comme le bouton réduire de la barre de titre. |
| Clé API Riot | vide | Nécessaire pour le scouting et le rapport de fin de partie. **Tester la clé** la vérifie. Stockée uniquement sur ce PC. |
| Compte | déconnecté | Facultatif et sur invitation : garde ton historique et tes réglages sur le serveur, pour qu'un nouveau PC les récupère. Déconnecté, tout reste sur ce PC. |
| Synchroniser ma clé Riot avec mon compte | Non | Stocke la clé chiffrée sur le serveur, pour tes autres PC. |
| Exporter… / Importer… | | Un seul fichier avec tous tes réglages et tes sons, pour les transférer sur un autre PC. Il contient ta clé Riot : ne le partage pas. À l'import, le dossier d'enregistrement, l'écran, le micro et la source audio de ce PC sont conservés. |
| Vérifier les mises à jour | | Les mises à jour s'installent toutes seules ; ce bouton vérifie tout de suite. |

**Obtenir une clé API Riot.** Va sur [developer.riotgames.com](https://developer.riotgames.com) et connecte-toi avec ton compte Riot. Le tableau de bord donne une **Development API Key** qui expire toutes les 24 heures. Pour une clé qui n'expire pas, choisis **Register Product → Personal API Key**. Colle la clé dans Réglages et clique **Tester la clé**.

## Dépannage

| Problème | Solution |
|---|---|
| Les overlays ne s'affichent pas en jeu | Passe le jeu en **Sans bordure** ou **Fenêtré**. Le Plein écran exclusif les cache. |
| Les écarts d'or ou les décomptes ne tombent pas sur les lignes du tableau | Utilise le mode calibrage (onglet Live → Positionnement) et ajuste les valeurs en % pour ta résolution. |
| La voix parle anglais alors que l'application est en français | Installe la voix Windows française (voir [Installation](#installation)). |
| Le tableau des joueurs reste vide | Vérifie la clé avec **Tester la clé**. Une clé de développement expire après 24 heures. |
| La page de runes n'est pas sélectionnée | Renomme la page avec le rôle et le champion, par exemple « MID AHRI ». |

*Ce dépôt ne contient que les versions publiées ; le code source est privé. League Herald Pilot n'est pas approuvé par Riot Games et ne reflète pas les opinions de Riot Games ni de quiconque officiellement impliqué dans la production ou la gestion de League of Legends.*
