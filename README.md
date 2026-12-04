# GDA El Hannachia — Gestion de l'eau

**مجمع التنمية الفلاحية بالحناشية**

Application web **bilingue (français / arabe)** de suivi de la consommation d'eau des abonnés du Groupement de Développement Agricole d'El Hannachia : relevés de compteurs, factures par tranches, paiements et blocage des abonnés.

## Fonctionnalités

- **Abonnés** : numéro progressif automatique, nom, prénom, téléphone, compteur, lieu, **index initial** saisi à la mise en service.
- **Relevés** : saisie en série du nouvel index de chaque compteur, avec calcul immédiat de la consommation et du montant. Les factures sont générées en un clic.
- **Tarifs par tranches** (modifiables dans *Paramètres*) :
  - jusqu'à 40 m³ : 0,660 DT/m³
  - au-delà de 40 m³ : 0,800 DT/m³
  - mode **par palier** (par défaut) : dès 40,001 m³, tout le volume est facturé à 0,800 DT. Le mode **progressif** est aussi disponible.
- **Factures imprimables** (A4) : index, détail des tranches, impayés antérieurs, net à payer, talon détachable.
- **Dette résiduelle** : la partie non payée des factures précédentes est reportée sur la facture suivante (détail facture par facture, total dû, net à payer). Les paiements encaissés depuis le tableau de bord ou la fiche abonné sont imputés automatiquement sur la dette la plus ancienne.
- **Statut des factures** : *Payée*, *Partiellement payée*, *Non payée*, avec historique des encaissements.
- **Tableau de bord** : qui a payé, qui a payé une partie, qui n'a pas payé, total à recouvrer, factures en retard.
- **Blocage temporaire** d'un abonné (motif, date, historique), avec suggestion automatique pour les abonnés qui ont plusieurs factures en retard.
- **Fiche abonné** : informations, graphique de consommation, factures, paiements, blocages. Elle peut être imprimée.
- **Sauvegarde / restauration** (fichier JSON), export CSV (Excel), code PIN administrateur.

## Charger la liste des abonnés

Le fichier `liste-abonnes-hannachia.json` contient les 270 abonnés du registre (feuilles 1 à 11, numérotés dans l'ordre).
Au premier lancement, cliquez sur **Restaurer une sauvegarde…** et choisissez ce fichier.
L'index initial de chaque compteur est saisi lors du premier relevé (page *Relevés*), sans générer de facture.

⚠️ Ne publiez **pas** ce fichier dans un dépôt GitHub public : il contient les noms des abonnés. Seul `index.html` va sur GitHub.

## Fichiers à déposer sur GitHub

`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` (et ce `README.md`).

## Mise en ligne sur GitHub Pages

1. Créer un dépôt (ex. `gda-hannachia`) et y déposer les fichiers ci-dessus (tous à la racine).
2. *Settings → Pages → Branch: `main` / root* → **Save**.
3. L'application est disponible à l'adresse `https://<compte>.github.io/gda-hannachia/`.

## Important : les données

Les données sont enregistrées **dans le navigateur de l'ordinateur utilisé** (localStorage). Elles ne sont pas envoyées sur GitHub.

- Utilisez toujours le même ordinateur et le même navigateur.
- Faites une **sauvegarde régulière** (*Paramètres → Télécharger une sauvegarde*). Un rappel s'affiche si la dernière date de plus de 7 jours.
- Pour changer d'ordinateur : téléchargez une sauvegarde, puis faites *Restaurer une sauvegarde* sur le nouveau poste.
- Vider l'historique ou les données du navigateur efface les données de l'application. Une sauvegarde permet de les récupérer.

## Installer sur le téléphone

- **Android (Chrome)** : ouvrir l'adresse GitHub Pages, puis *Paramètres → Installer l'application* (ou menu ⋮ → *Installer l'application*).
- **iPhone (Safari)** : bouton *Partager* → *Sur l'écran d'accueil*.

Une fois installée, l'application s'ouvre en plein écran et fonctionne sans internet.
⚠️ Sur iPhone, les données de l'application installée sont séparées de celles de Safari : restaurez la liste des abonnés **depuis l'application installée**.


## Archive en ligne (Google Sheets + Apps Script)

L'application garde ses données sur le téléphone (elle fonctionne sans internet) et les envoie automatiquement vers une feuille Google après chaque modification. Si la connexion manque, l'envoi se fait dès qu'elle revient.

1. Créer une feuille Google Sheets, par exemple « GDA Hannachia — Archive ».
2. *Extensions → Apps Script* : coller le contenu de `Code.gs` et remplacer `CHANGER-CETTE-CLE` par une clé secrète.
3. *Déployer → Nouveau déploiement → Application Web* : exécuter en tant que **Moi**, accès **Tout le monde**. Autoriser l'accès demandé, puis copier l'URL `…/exec`.
4. Dans l'application : *Paramètres → Archive en ligne → Configurer*, coller l'URL et la clé, *Tester la connexion*, puis *Enregistrer*.

Dans la feuille, l'archive contient :
- les onglets *Abonnés*, *Factures*, *Paiements* et *Résumé*, réécrits à chaque envoi (pour consultation seulement : les modifications se font dans l'application) ;
- le fichier `gda-hannachia-donnees.json`, avec toutes les données, à côté de la feuille ;
- une copie par jour dans le dossier *GDA Hannachia — Historique*, conservée 60 jours.

Nouveau téléphone : installer l'application, choisir *Récupérer depuis l'archive*, saisir l'URL et la clé.

Fichiers à publier sur GitHub : `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`. `Code.gs` va dans Apps Script, pas sur GitHub.
