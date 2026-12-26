<div align="center">
  <img src="docs/brand/exadious.png" width="136" alt="Exadious">
  <h1>Exadious Tanoth Companion</h1>
  <hr width="85%">
  <p>Gérez votre session Tanoth depuis un tableau de bord local.</p>
  <p>
    <img alt="Runtime Node.js" src="https://img.shields.io/badge/Runtime-Node.js-E8212B?style=for-the-badge&amp;labelColor=1B191A">
    <img alt="Browser Chromium" src="https://img.shields.io/badge/Browser-Chromium-242122?style=for-the-badge&amp;labelColor=B81721">
  </p>
  <p><a href="CHANGELOG.md">Historique</a></p>
  <p><a href="README.md">English</a> · <a href="README.de.md">Deutsch</a> · <strong>Français</strong> · <a href="README.ru.md">Русский</a></p>
</div>

## À propos du projet

Les joueurs peuvent consulter leur personnage et choisir les activités à automatiser. Tant que la session reste valide, vous pouvez suivre les résultats du jour et modifier vos priorités sans vous reconnecter.

## Fonctionnalités

<p align="left">
  <img width="367" src="docs/features/fr/user.svg" alt="Session enregistrée — Réutilisez votre connexion Chromium locale.">&nbsp;&nbsp; <img width="367" src="docs/features/fr/screen.svg" alt="Tableau de bord — Démarrez et arrêtez le bot dans le navigateur."></p>

<p align="left">
  <img width="367" src="docs/features/fr/list.svg" alt="Personnage — Consultez équipement, inventaire et compagnons.">&nbsp;&nbsp; <img width="367" src="docs/features/fr/chart.svg" alt="Bilans quotidiens — Suivez vos activités et statistiques."></p>

<p align="left">
  <img width="367" src="docs/features/fr/play.svg" alt="Automatisation — Configurez aventures, JcJ et donjons.">&nbsp;&nbsp; <img width="367" src="docs/features/fr/globe.svg" alt="Quatre langues — Anglais, allemand, français ou espagnol."></p>

> Projet communautaire non officiel, sans affiliation à Gameforge ou Tanoth. Vérifiez le règlement du jeu et les conditions du service avant utilisation. Utilisation à vos risques et périls.

## Installation et première connexion

Prévoyez Windows 10 ou 11, [Node.js](https://nodejs.org/) 18 ou ultérieur avec npm, Git pour le téléchargement ci-dessous, un compte Tanoth et une connexion Internet.

~~~powershell
git clone https://github.com/Exadious/exadious-tanoth-companion.git
cd exadious-tanoth-companion
npm install
npx playwright install chromium
npm run login
~~~

Connectez-vous dans Chromium et choisissez le serveur et le personnage. Attendez le chargement complet du jeu avant d’appuyer sur `Entrée` dans le terminal. La session reste dans `.browser-profile/`. Les identifiants ne figurent pas dans la configuration.

~~~powershell
npm start
~~~

Ouvrez <http://127.0.0.1:3210>. Pilotez le bot dans le tableau de bord et laissez le terminal ouvert. `Ctrl+C` arrête le serveur. `npm run check` vérifie la syntaxe JavaScript.

## Configuration

Au premier démarrage, `config.json` est créé à partir du [modèle](config.example.json). De nombreux réglages sont accessibles dans le tableau de bord.

| Élément | Description |
| --- | --- |
| `serverUrl` | Adresse du serveur Tanoth |
| `dashboardHost` | Adresse locale du tableau de bord |
| `dashboardPort` | Port, 3210 par défaut |
| `autoStart` | Lancer le bot avec le serveur |
| `uiLocale` | Langue du tableau de bord et du jeu |

À côté des boutons de démarrage et d’arrêt, choisissez `en-EN` (par défaut), `de-DE`, `fr-FR` ou `es-ES`.

## Activités et rapports

Choisissez l’or ou l’expérience, la difficulté et les réserves d’or et de pierres de sang. Réglez le niveau des adversaires JcJ plus faibles, les combats gratuits sur la carte et en donjon et les dépenses facultatives de pierres. Planifiez la fin du travail à minuit. Après redémarrage, le bot attend la fin des tâches en cours.

Améliorez les attributs ou achetez des objets pour le cercle d’invocation. Définissez les priorités d’équipement par personnage et compagnon et filtrez les ventes par rareté, valeur et attributs protégés. Les dons de guilde respectent une réserve d’or. Les améliorations en or suivent des priorités et des plafonds quotidiens.

Les sections repliables affichent ressources, rang, renommée, potions, membres de guilde, bonus, niveaux, temps restant et derniers résultats. Les statistiques du jour survivent aux redémarrages. Discord peut transmettre bilans, résultats, événements d’inventaire et de guilde, changements de connexion et erreurs. Réglez les seuils et les heures silencieuses.

## Confidentialité et dépannage

Ne publiez aucun des fichiers ou dossiers suivants.

~~~text
.browser-profile/
config.json
.env*
.player-cache.json
.daily-stats.json
.reports.json
*.log
node_modules/
~~~

En cas de problème, vérifiez le serveur et le port configuré. Si Chromium manque, relancez `npx playwright install chromium`. Si la session expire ou si les données sont absentes, arrêtez avec `Ctrl+C`, répétez `npm run login` puis `npm start`.

## Licence

Aucune licence n’a été accordée. Tous les droits restent réservés au titulaire.

## Contributeurs

Exadious

<div align="center">

EXADIOUS

BUILDING TOOLS. CREATING EXPERIENCES.

Made with passion by Exadious.

</div>
