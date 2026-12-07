# Politique de confidentialité de GeoSweeper

**Date d'entrée en vigueur :** 7 décembre 2026

**Dernière mise à jour :** 8 décembre 2026

## En bref

GeoSweeper ne collecte, ne transmet, ne vend ni ne partage aucune information personnelle.
Chaque plateau auquel vous jouez, chaque réglage que vous choisissez et chaque pays que
vous avez terminé est stocké uniquement sur votre appareil. Rien ne nous est envoyé, et il
n'existe d'ailleurs aucun compte à créer. GeoSweeper ne se connecte à quoi que ce soit que
dans trois cas : StoreKit qui communique avec Apple lorsque vous effectuez ou restaurez un
achat, une vérification de l'App Store, une fois par jour, pour savoir s'il existe une
version plus récente de GeoSweeper, et les pages que vous ouvrez volontairement depuis un
lien dans l'application (ce site, l'App Store ou les pages légales d'Apple elles-mêmes).
Ces trois cas sont détaillés plus bas, et aucun d'eux ne transporte votre progression ni
aucun identifiant vous concernant. Les deux rappels que GeoSweeper peut envoyer sont
programmés sur votre appareil et ne passent jamais par un serveur.

## Qui nous sommes

GeoSweeper est développé par Ivan Cayabyab. Toute question sur cette politique ou sur
l'application peut être envoyée à ivnsjdev@gmail.com.

## Ce que l'application stocke, et où

Tout ce qui suit ne vit que sur votre appareil, dans l'un de ces trois emplacements :
`UserDefaults` (petites valeurs de réglages), des fichiers JSON dans le dossier
Application Support propre à l'application, ou des bases de données SQLite locales.

| Quoi | Stockage principal | Envoyé automatiquement chez nous ? |
|---|---|---|
| Réglages d'affichage — thème du plateau, couleur néon, effet d'explosion, son d'impact, projection de la carte (globe ou plate), difficulté de la carte (Normal ou Expert), difficulté d'Infinite Tower (Normal ou Expert), son et retours haptiques activés/désactivés | `UserDefaults` | Non |
| Langue choisie dans l'application | `UserDefaults` | Non |
| Le dernier mode auquel vous avez joué, et les écrans de bienvenue et d'explication des règles que vous avez déjà vus | `UserDefaults` | Non |
| Le dernier pays que vous avez commencé sur chaque carte, pour que le raccourci **Continue** puisse vous y ramener | `UserDefaults` | Non |
| La taille de plateau et la difficulté que vous avez choisies en dernier dans le mode Classic | `UserDefaults` | Non |
| Progression de Reverse Minesweeper — les puzzles que vous avez ouverts, ceux que vous avez résolus, et le dernier que vous avez ouvert | `UserDefaults` | Non |
| Suivi de l'invite de notation — les dates auxquelles GeoSweeper a demandé à iOS d'afficher la feuille de notation native, et quel jalon a déclenché la dernière | `UserDefaults` | Non |
| Suivi de la vérification des mises à jour — la date à laquelle GeoSweeper a vérifié l'App Store pour la dernière fois, le numéro de version le plus récent qu'il y a vu, et quel avis de mise à jour vous avez déjà vu ou masqué | `UserDefaults` | Non |
| Compteurs de l'essai gratuit — combien de vos 5 pays gratuits de la carte et de vos 5 parties gratuites de Classic vous avez utilisés | `UserDefaults` | Non |
| Record par pays — victoires, défaites, meilleur temps, et date de déblocage, pour chaque pays auquel vous avez joué, conservé séparément pour chaque carte | Deux fichiers JSON dans le dossier Application Support de l'application : `progress.json` pour Expert et `progress-normal.json` pour Normal | Non |
| Historique du mode Classic — la taille du plateau, la difficulté, le nombre de mines, le temps et la victoire ou défaite de chaque partie de Classic terminée | Un fichier JSON (`Classic/history.json`) dans le dossier Application Support de l'application | Non |
| Progression d'Infinite Tower — la ligne atteinte, votre vue enregistrée, et les lignes franchies, conservées séparément pour chaque tour | Deux bases de données SQLite locales : `Tower/world.sqlite` pour Expert et `Tower/world-normal.sqlite` pour Normal | Non |
| Rappels que vous avez autorisés — les deux notifications programmées décrites plus bas | Le planificateur de notifications d'iOS lui-même, sur votre appareil | Non |

Rien de tout cela n'est transmis, vendu ou partagé avec qui que ce soit, y compris
nous-mêmes. Le trafic propre à StoreKit, la vérification des mises à jour et les liens
externes que vous ouvrez (tous décrits ci-dessous) n'en transportent rien. Une sauvegarde
de votre appareil iOS peut inclure ces fichiers dans le cadre de la sauvegarde de
l'application dans son ensemble — cette sauvegarde est déclenchée par vous ou par iOS,
jamais par GeoSweeper, et elle reste là où vous l'envoyez (iCloud ou votre ordinateur),
pas chez nous.

## Aucun compte, aucune connexion, aucun cloud

GeoSweeper ne demande jamais de nom, d'adresse e-mail, de numéro de téléphone, de date de
naissance ni aucune autre information d'identification — il n'y a rien avec quoi se
connecter, puisqu'il n'y a pas de compte. Votre progression ne se synchronise pas via
iCloud, CloudKit ou tout autre service : elle ne vit que sur l'appareil sur lequel vous
jouez. Jouez au même pays sur un second appareil et il repart de zéro là-bas, car il
n'existe nulle part de copie sur un serveur avec laquelle se synchroniser.

## Ce qui n'est volontairement pas conservé

Le plateau en cours de partie — chaque case ouverte, chaque drapeau posé — n'est conservé
qu'en mémoire pendant que vous jouez. C'est vrai sur la carte (Normal ou Expert), dans le
mode Classic et dans Reverse Minesweeper, où les mines que vous avez placées sur un puzzle
non résolu ne sont pas enregistrées. Fermez l'application en pleine partie et ce plateau
disparaît ; il n'est jamais écrit sur le disque, et il n'existe aucune sauvegarde
automatique pour reprendre un plateau inachevé. Seule une partie *terminée* (une victoire
ou une défaite) met à jour le record par pays ou l'historique de Classic, et seul un
puzzle résolu marque un puzzle de Reverse Minesweeper comme résolu. Infinite Tower est la
seule exception, par conception : la ligne sur laquelle vous êtes est enregistrée après
chaque coup, comme décrit ci-dessus.

## La seule chose qui a l'air de ne pas être locale

La première fois que vous lancez l'application, la carte s'ouvre près de votre propre pays
— sur celui-ci, ou sur un petit pays voisin, pour que le premier plateau soit rapide. Cela
provient du **réglage régional** de votre appareil (le pays associé à votre langue et à
vos paramètres régionaux, le même qu'iOS utilise pour choisir un clavier et un calendrier)
— pas du GPS, du Wi-Fi, ni d'aucune autre forme de suivi de localisation. GeoSweeper ne
demande aucun accès à la localisation et ne pourrait pas lire vos coordonnées même s'il le
voulait.

## Rappels

Sur l'écran de bienvenue, la première fois que vous ouvrez GeoSweeper, iOS vous demande si
l'application peut vous envoyer des notifications. C'est la seule fois où GeoSweeper le
demande, et vous pouvez refuser ; l'application fonctionne exactement de la même façon
dans les deux cas. Si vous les autorisez, GeoSweeper programme au plus deux rappels : l'un
trois jours après la dernière ouverture de l'application, et l'autre sept jours après,
chacun délivré à 19 h, heure locale. Chaque fois que vous ouvrez l'application, les deux
sont repoussés, si bien qu'une personne qui continue à jouer n'en voit jamais aucun, et
après le second, il n'y en a plus d'autres.

Les rappels sont des notifications locales : ils sont programmés sur votre appareil par
iOS lui-même, et non envoyés depuis un serveur, et GeoSweeper n'a aucun service de
notifications push, aucun jeton d'appareil, et aucun moyen de vous envoyer quoi que ce
soit depuis l'extérieur de l'application. Leur texte est fixe — une courte invitation à
revenir sur la carte — et ne contient aucun chiffre de progression ni rien de
promotionnel. Vous pouvez les désactiver à tout moment dans **Settings → Notifications →
GeoSweeper** sur votre appareil ; l'application ne vous le redemandera pas.

## Vérification des mises à jour

Au plus une fois par jour, lorsque vous ouvrez GeoSweeper, l'application demande au
service public de recherche de l'App Store d'Apple (`itunes.apple.com/lookup`) quelle
version de GeoSweeper est actuellement disponible sur l'App Store. La requête ne contient
que l'identifiant App Store propre à GeoSweeper, qui est le même pour tout le monde —
aucun compte, aucun identifiant d'appareil, aucune progression, et rien sur votre façon de
jouer. La réponse est un numéro de version. S'il est plus récent que celui que vous
utilisez, un point apparaît sur le bouton Settings et un avis dans Settings propose un
lien vers la fiche App Store. Le numéro de version est conservé sur votre appareil, afin
que l'avis puisse disparaître de lui-même une fois la mise à jour effectuée.

Comme pour toute requête sur Internet, le serveur d'Apple voit l'adresse IP de votre
appareil lorsqu'il répond. Celle-ci est traitée par Apple selon la [politique de
confidentialité d'Apple](https://www.apple.com/legal/privacy/), et non par nous :
GeoSweeper ne reçoit jamais votre adresse IP, et nous n'avons aucun serveur que la requête
pourrait atteindre. Si la vérification échoue, par exemple parce que vous êtes hors ligne,
rien ne se passe et l'application réessaie plus tard.

## Autorisations

La seule autorisation que GeoSweeper demande est celle de vous envoyer des notifications,
pour les deux rappels décrits ci-dessus. Il ne demande jamais l'accès à l'appareil photo,
à la photothèque, au microphone, à la localisation, aux contacts, au calendrier, aux
données de santé ni aux données de mouvement. Cela correspond au fichier `Info.plist` de
l'application : il ne contient pas une seule entrée de description d'usage, car
l'autorisation des notifications n'en nécessite aucune.

## Achats

GeoSweeper est gratuit à télécharger, et chacun de ses quatre modes a son propre essai
gratuit. Vos 5 premiers pays — sur l'une ou l'autre carte, de n'importe quel niveau,
Beginner compris — sont gratuits, et une fois qu'un pays a été joué, il reste rejouable
pour de bon, sur les deux cartes, même après épuisement de cet essai. Le mode Classic vous
offre 5 parties gratuites de la même façon. Infinite Tower est gratuit jusqu'à la ligne
5, sur la tour Normal comme sur la tour Expert. Reverse Minesweeper vous permet d'ouvrir
2 puzzles différents gratuitement, et tout puzzle que vous avez ouvert reste rejouable
pour de bon. Au-delà de ces points, il existe quatre achats indépendants et un pack, tous
uniques, non consommables, proposés via StoreKit d'Apple et traités entièrement par
Apple :

- **All Countries** — débloque de façon permanente les 204 pays sur la carte Normal comme
  sur la carte Expert.
- **Classic Lifetime** — débloque de façon permanente les parties illimitées de Classic
  une fois vos 5 parties gratuites épuisées.
- **Infinite Tower Lifetime** — débloque de façon permanente la progression au-delà de la
  ligne 5 sur les deux tours.
- **Unlock Reverse** — débloque de façon permanente un puzzle de Reverse Minesweeper pour
  chaque pays.
- **Unlock Everything** — un seul achat qui accorde d'un coup les quatre achats ci-dessus.
  Il n'est proposé que tant que vous ne possédez aucun des quatre.

Aucun de ces achats ne se renouvelle, et GeoSweeper ne propose aucun abonnement d'aucune
sorte.

Apple, et non GeoSweeper, traite chaque paiement. Aucun numéro de carte, adresse de
facturation ni identifiant de votre compte Apple ne nous est jamais visible — StoreKit ne
communique à l'application que ce dont elle a besoin pour afficher un écran d'achat et
accorder l'accès : le prix à afficher, et si vous possédez actuellement chaque élément. Ces
réponses restent sur votre appareil ; GeoSweeper ne gère aucun serveur d'achats propre et
n'a nulle part où les envoyer. Restaurer les achats demande à Apple de reconfirmer ce que
possède votre compte Apple et applique la réponse localement — cela ne crée ni ne transmet
aucun nouvel enregistrement.

Voir aussi les documents d'Apple [App Store &
Privacy](https://www.apple.com/legal/privacy/data/en/appstore/), les [Media Services
Terms](https://www.apple.com/legal/internet-services/itunes/), et le [Standard
EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), qui régissent
l'achat lui-même.

## Communications de support

Si vous écrivez à ivnsjdev@gmail.com, nous recevons votre adresse e-mail, ce que vous
écrivez et toute pièce jointe que vous choisissez d'ajouter. Nous l'utilisons uniquement
pour vous répondre et résoudre le problème que vous avez signalé — notre base légale est
notre intérêt légitime à répondre aux personnes qui nous contactent. Cette boîte de
réception est un compte Gmail standard, traité par Google LLC selon la [politique de
confidentialité de Google](https://policies.google.com/privacy), et hébergé sur une
infrastructure pouvant se trouver hors de votre propre pays, raison pour laquelle ce
transfert est mentionné ici. Nous conservons les e-mails de support jusqu'à 24 mois puis
les supprimons ; vous pouvez nous demander de supprimer un e-mail précis plus tôt à tout
moment en écrivant à la même adresse.

## Liens externes

Les écrans d'achat de GeoSweeper renvoient vers la politique de confidentialité de ce site
et vers le Standard EULA d'Apple. Settings peut renvoyer vers la page de rédaction d'avis
de l'App Store et, lorsqu'une mise à jour est disponible, vers la fiche App Store de
GeoSweeper. Aucune donnée utilisateur ni identifiant propre à l'application n'est ajouté à
ces liens — ce sont de simples URL, identiques pour tout le monde.

## Rien à miser

GeoSweeper n'a aucune monnaie interne, aucun butin, aucun tirage au sort, et aucune
fonctionnalité où un résultat serait misé ou risqué. Chaque achat correspond à un prix
fixe et annoncé pour un accès permanent à du contenu ; rien ne peut être gagné, perdu ou
joué.

## Ce que nous NE faisons PAS

- Aucun suivi analytique, rapport de plantage ou télémétrie d'aucune sorte
- Aucune publicité, aucun réseau publicitaire, et aucun identifiant publicitaire
- Aucun suivi entre applications ou sites, et aucun courtier en données
- Aucun compte, aucune connexion, aucun mot de passe
- Aucun serveur de notifications push — les deux rappels sont programmés sur votre
  appareil
- Aucun accès à l'appareil photo, à la photothèque, au microphone, aux contacts, à la
  localisation précise ou approximative, ni aux données de santé
- Aucun entraînement de modèles d'apprentissage automatique sur vos données
- Aucun SDK tiers d'aucune sorte — le seul code de cette application est le nôtre

Cela correspond à l'étiquette **Data Not Collected (données non collectées)** que
GeoSweeper porte sur l'App Store.

## Conservation et suppression

Supprimer l'application supprime tous les fichiers qu'elle a stockés sur votre appareil —
réglages, votre record par pays sur les deux cartes, l'historique de Classic, la
progression de Reverse Minesweeper et vos deux ascensions d'Infinite Tower — et annule
tout rappel encore programmé, immédiatement et entièrement, puisqu'il n'y a jamais eu de
copie sur un serveur que nous pourrions conserver ou supprimer de notre côté. Une
sauvegarde iCloud de l'appareil effectuée avant la suppression peut encore en contenir une
copie ; cette sauvegarde reste entièrement sous votre contrôle via **Settings → your name
→ iCloud → Manage Account Storage** sur votre appareil. Les e-mails de support sont
conservés et supprimés séparément, comme décrit ci-dessus.

## Vos droits

Comme GeoSweeper ne conserve aucune copie de vos données internes, les droits d'accès, de
rectification, d'exportation et de suppression que décrivent le RGPD, le RGPD britannique
et le CCPA/CPRA sont des droits que vous exercez déjà directement, sur votre propre
appareil — il n'existe ici aucun enregistrement que nous pourrions produire ou effacer en
votre nom. Le seul endroit où nous détenons effectivement quelque chose est un e-mail de
support que vous nous avez envoyé, et vous pouvez demander à le consulter, le corriger ou
le supprimer à tout moment en écrivant à ivnsjdev@gmail.com. Nous ne vendons ni ne
partageons d'informations personnelles à des fins de publicité comportementale
intercontextuelle, et ne l'avons jamais fait. Si vous estimez que nous avons mal géré vos
données, vous avez le droit de déposer une plainte auprès de votre autorité locale de
protection des données.

## Enfants

GeoSweeper porte une classification d'âge adaptée à un public général et ne s'adresse pas
spécifiquement aux enfants. Nous ne collectons sciemment aucune information personnelle
auprès de qui que ce soit, y compris les enfants de moins de 13 ans, et rien dans
l'application ne le permettrait — ni discussion, ni partage, ni fonctionnalité sociale, ni
publicité, ni compte par lequel un tiers pourrait atteindre un enfant.

## Modifications de cette politique

Si cette politique change, la date en haut de page changera avec elle, et tout changement
important concernant ce que GeoSweeper fait des données sera également signalé dans les
notes de version de cette mise à jour.

La mise à jour du 7 décembre 2026 ajoute les deux rappels facultatifs et la vérification
quotidienne des mises à jour, et couvre Reverse Minesweeper, les tours Normal et Expert,
et le pack Unlock Everything.

## Contact

ivnsjdev@gmail.com
