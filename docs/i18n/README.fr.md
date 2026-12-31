<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Avis concernant la version 0.12.1** — nous enquêtons sur un problème dans la 0.12.1. Ne téléchargez pas et n'utilisez pas la 0.12.1 pour le moment. Les téléchargements de la **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) et des versions antérieures sont de retour**. Après avoir installé la 0.11.0, désactivez les mises à jour automatiques dans **Paramètres > À propos** en éteignant **Mettre à jour automatiquement**.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · [Español (Latinoamérica)](README.es-419.md) · **Français** · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="Logo de NyxCord" width="180">

# NyxCord

**Discord à votre façon : capsules de verre, néon violet et animation partout — vraiment léger.**

[![Version 0.11.0](https://img.shields.io/badge/version-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licence PolyForm Noncommercial](https://img.shields.io/badge/licence-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM légère](https://img.shields.io/badge/RAM-dizaines%20de%20Mo-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Avis sur les performances**
>
> La version actuelle de NyxCord peut être un peu plus lourde à cause des effets de verre réel de **rust-glass**, mais elle reste plus légère que le Discord original. Bientôt — et cela ne prendra pas longtemps — nous lancerons **NyxCord Lite**, une version optimisée au maximum pour celles et ceux qui privilégient les performances. Elle sera moins jolie et stylée, mais conçue pour être aussi légère que possible.

## 📸 Aperçus

🎨 **Personnalisez à votre façon : thème, couleurs et interface, c'est vous qui choisissez.**

<div align="center">

<h3>Écran d'accueil</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Écran d'accueil" width="100%">

<h3>Serveur</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Serveur" width="100%">

<h3>Paramètres</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Paramètres" width="100%">

<h3>Planète 3D</h3>

<p><em>🌍 Tes serveurs en orbite autour d'une planète 3D que tu fais tourner à la souris — clique sur un serveur pour voir ses salons avec de nouveaux messages.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — Planète 3D" width="100%">

<h3>Boutique de thèmes</h3>

<p><em>🎨 Boutique de thèmes : choisis un style et applique-le instantanément, en un clic — tout NyxCord change de visage.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Boutique de thèmes" width="100%">

<h3>Exemple de thème par défaut</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Exemple de thème par défaut" width="100%">

</div>

---


Client Discord natif écrit en Rust, léger, rapide et au design propre :
capsules de verre, coins arrondis, néon personnalisable et animation
partout — sans devenir un poids pour l'ordinateur. Au repos, NyxCord ne consomme presque pas de
processeur et reste dans les dizaines de Mo de RAM.

> Le code source sera publié dans ce dépôt très bientôt. Pour l'instant,
> cette page documente ce que NyxCord a déjà.

> 🪟 **Windows 10/11 pour le moment**

## Avertissement important

NyxCord est un client **non officiel** et n'a aucun lien avec
Discord Inc. Utiliser des clients non officiels peut enfreindre les Conditions d'utilisation de
Discord et peut entraîner une restriction ou un bannissement du compte. À utiliser à vos
risques et périls.

Le projet est gratuit et sans but commercial (voir la [licence](../../LICENSE)).
Les fonctionnalités payantes de Discord, comme Nitro, restent vendues par
Discord : tout bouton d'achat mène au site officiel, rien n'est facturé
dans NyxCord.

## Ce que NyxCord propose

### Design et personnalisation

- Interface propre en **capsules de verre** avec blur, serveurs à
  l'horizontale en haut et **onglets style navigateur** (icône, titre et X sur chaque
  onglet, avec un bouton « + » pour en ouvrir un nouveau).
- **Estilo iOS 28** : l'option verre de l'interface, séparée de la mise en page.
- Thèmes blanc, gris, sombre, Onyx et Violet appliqués à tout le client,
  thèmes colorés et **créateur de thème personnalisé** avec jusqu'à 10 couleurs en
  pastilles, dégradé en direction diagonale, verticale ou horizontale et couleur
  maximale pour de vrai (le noir, c'est vraiment `#000`).
- **Image de fond** séparée pour les Paramètres et pour l'écran d'accueil
  (accepte jusqu'à 8K, avec un avertissement de maximum recommandé de 4K).
- Couleur des capsules automatique selon le thème ou manuelle, **néon sur les bords** avec couleur, mode RGB et intensité de 0 à 200 %, et transparence et flou simplifiés : seulement trois réglages — Transparence, Flou de l'arrière-plan et Marge des capsules.
- Environ 10 formes d'icône de serveur et **66 variantes d'icône de
  l'application** (par défaut, couleurs, drapeaux de pays, emojis et plus).
- **Polices personnalisées** : polices Windows et importation de fichier de
  police, en plus d'une couleur de texte personnalisée.
- Pop-ups en capsule de verre, barre de défilement suivant le thème, zone de
  texte bien ronde et contraste net entre canal lu et non lu.
- Connexion à l'aspect violet foncé propre sur la page de connexion officielle de
  Discord (formulaire, QR, captcha et MFA intacts).
- Enregistrer et charger l'apparence et la mise en page dans un fichier, pour emporter votre style
  sur un autre PC.

### Éditeur de mises en page (« Déplacer les mises en page »)

- Sélectionnez n'importe quelle capsule ou carte et déplacez, redimensionnez et changez la couleur de
  cette pièce en direct, avec un panneau d'édition au centre de l'écran.
- Déplacer déplace le dessin **et** la zone cliquable ensemble ; la pièce reste ancrée dans la
  bonne proportion et ne disparaît pas quand on change le zoom ou la marge.
- Valable pour l'écran d'accueil, les Paramètres, le profil, le serveur et les pop-ups
  principaux. Raccourci : `Ctrl+Shift+L`.

### Mouvement et animation

- Effet **wobbly** style compiz sur les fenêtres et les capsules, avec son propre interrupteur.
- Animations fluides de changement d'écran, d'onglet et de compte, qui restent fluides
  même avec des clics rapides.
- Option pour retirer toutes les animations pour ceux qui préfèrent tout sec.

### Fonctions du quotidien

- **Favoris sans limite** (option « Briser la limite de favoris », local uniquement) :
  épinglez des personnes, des canaux et des appels ; un DM épinglé peut monter et descendre dans la liste.
- **Changement rapide de compte** dans sa propre capsule, y compris en faisant défiler
  dessus, avec une carte de notification de DM et de mentions des autres comptes.
- Messages envoyés **à droite**, style messagerie, avec photo, pseudo, étiquette de
  serveur et heure alignés (interrupteur dans Apparence).
- La flèche vers le bas dans le chat récupère le dernier message que vous avez envoyé.
- Mettre un serveur en sourdine en un clic, Paramètres du serveur directement au
  clic gauche et boîte de réception dans la mise en page NyxCord.
- Son « bloop » au clic, avec importation de son personnalisé.
- **Visionneuse de processus** repensée, avec Mode simple et Mode nerd.
- Mode test d'applications dans Développeur (collez l'ID et confirmez).
- Easter eggs cachés pour ceux qui cliquent trop sur le logo ou tapent le
  bon mot.

### Voix et messages

- **Fake Voice natif** : Fake Mute et Fake Deafen ensemble et synchronisés dans les
  pop-ups du microphone et du casque, avec tutoriel dans les Paramètres et raccourci
  optionnel.
- **Fake Message** : modifiez l'apparence d'un message uniquement sur votre écran, sans
  rien envoyer à Discord.

### Langues

- Les nouvelles fonctions naissent traduites dans **toutes les langues de l'application**
  dans la même version, en suivant la langue configurée sur le compte. Le portugais
  brésilien est la langue d'origine du projet.

## Historique des versions

- **0.2** — NyxCord naît : nom, logo et exécutable propres, onglets style
  navigateur, serveurs à l'horizontale, thème Violet et badges locaux.
- **0.3** — Verre dans les Paramètres et mise en page NyxCord en capsules.
- **0.4** — Thèmes, image de fond, blur et néon réglables, zone de texte en
  pilule, pop-ups en capsule et créateur de thème coloré.
- **0.5** — Fonds séparés, marge par défaut de 14px, Amis en trois capsules,
  couleur et dégradé des capsules, formes d'icône de serveur, néon RGB, changement
  rapide de compte et favoris locaux sans limite.
- **0.6** — Éditeur de mises en page, couleur complète dans le thème personnalisé, bouton
  Coller, boîte de réception, en-têtes arrondis, contraste de canal lu et
  visionneuse de processus.
- **0.7** — Fake Voice natif, Fake Message, polices personnalisées, couleur
  personnalisée des textes, 66 variantes d'icône de l'application, intensité du
  néon de 0 à 200 % et transparences séparées de Card et Pop-Up.
- **0.8** — Néon RGB sur tous les néons, pastille de notification devant le
  néon, en-tête de serveur arrondi, Music Workspace avec YouTube, bloop
  au clic, enregistrer/charger apparence et mise en page, messages à droite,
  notifications d'autres comptes, icônes de drapeaux de 202 pays et
  territoires, verre renommé « Estilo iOS 28 » et animation wobbly.
- **0.9.1** — Interface entièrement nouvelle, panneau Rich Presence, mises à jour dans l'application et installateur en 32 langues.
- **0.10.0** — Music Workspace entièrement supprimé (la musique passe dans l'application séparée **NyxSong**, bientôt) ; le chat ne remonte plus tout seul et ne gèle plus ; les personnalisations s'enregistrent désormais correctement ; les fenêtres de nouveautés n'apparaissent qu'une fois ; transparence et flou simplifiés (trois réglages) ; mises à jour automatiques optionnelles téléchargeant l'exécutable autonome (interrupteur dans À propos) ; démarrage avec Windows.
- **0.12.1** — Lecteur de musique de l'activité (recherche, suivant/précédent, pause et copier le lien) ; bulle **Important** pour les mentions ; chronologie et médias de la conversation ; **Planète 3D** avec vos serveurs en orbite ; **boutique de thèmes** avec application immédiate ; éditeur de photo dans les pièces jointes ; activité personnalisée avec logo officiel et mode Test sans ID ; enregistrer la disposition avec le seul nom choisi ; chat vide, plantage en répondant, violet fixe dans les thèmes et sourdine directe permanente corrigés ; la capsule est devenue une carte.
- **0.11.0** — Lecteur de musique de l'activité (recherche, suivant/précédent, pause et copier le lien) ; bulle **Important** pour les mentions ; chronologie et médias de la conversation ; **Planète 3D** avec vos serveurs en orbite ; **boutique de thèmes** avec application immédiate ; éditeur de photo dans les pièces jointes ; activité personnalisée avec logo officiel et mode Test sans ID ; enregistrer la disposition avec le seul nom choisi ; chat vide, plantage en répondant, violet fixe dans les thèmes et sourdine directe permanente corrigés ; la capsule est devenue une carte.

## Licence

Distribué sous la **PolyForm Noncommercial License 1.0.0** — utilisation, modification et
partage autorisés à des fins non commerciales, en conservant les mentions de la
[licence](../../LICENSE). Le vendre ou l'utiliser pour gagner de l'argent n'est pas autorisé.

## Liens

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC