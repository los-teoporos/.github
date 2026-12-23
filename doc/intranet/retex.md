# Retour d'expérience

Après 6 mois de développement et de conception auprès des usagers de la fanfare, deux solutions en sont sorties :
- un intranet (dans le repo [intranet](https://github.com/los-teoporos/intranet));
- un site vitrine (maintenant séparé de l'intranet, dans le repo [website](https://github.com/los-teoporos/website));

## Utile, des testeurs contents

L'intranet est-il utile ? Oui, il automatise des processus ennuyants, il permet de réduire la charge du bureau, d'améliorer la participation des fanfarons et de mieux communiquer;

Suite à des tests utilisateurs lors du développement d'intranet, les retours sont positifs :

- l'interface est fluide, plus agréable que le google sheet
- le site est accessible
- les fonctionnalités de base sont implémentés (calendrier, gestion des évènements), le reste (covoiture, notation) est du plus

## Utilisable, nécessite une maintenance

L'intranet est-il utilisable ? Oui, il est disponible à toute personne munnie d'un téléphone, qu'importe l'OS, pas besoin de compte google, anciens appareils plutôt bien supportés.

Une maintenance est obligatoire pour :
- faire face aux [failles de sécurité](https://www.cybermalveillance.gouv.fr/tous-nos-contenus/actualites/alerte-cyber-failles-de-securite-critiques-dans-php-202610);
- assurer la prise en charge des appareils.

Une maintenance est hautement probable pour :
- ajouter des fonctionnalités;
- respecter la législation.

Un budget monétaire est obligatoire pour :
- payer le nom de domaine
- payer l'hébergement

Des compétences sont nécessaires pour :
- comprendre comment fonctionne l'ensemble domaine<->dns<->serveur<->code
- payer les services
- mettre à jour les dépendances et le code

## Pas Utilisé, nécessite une migration

L'intranet est-il utilisé ? Non, parce qu'il n'est pas synchronisé avec le Gsheet (qui reste la source de vérité).

Le 28 novembre 2026, la source de vérité est toujours le Gsheet. Ce Gsheet comporte de la donnée non structurée, que n'importe qui peut faire évoluer (en bien et en mal). L'intranet fait table rase de la dette technique contenue dans la donnée du Gsheet pour ajouter nativement des relations (morceaux <-> setlists <-> évènements <-> membres <-> morceaux).

La migration totale en dehors du Gsheet est théoriquement possible car toutes les fonctionnalités sont portées sur l'intranet (agenda, annuaire, setlists, morceaux, paroles, tri sélectif, suivi fanfaron, etc). Elle reste cependant difficile en pratique : il faut l'accord de l'ensemble de la fanfare (vote) et cela rompt avec les habitudes des plus ancienn.es qui continuent à passer voir la fanfare. **C'est un cas typique de migration d'usage**.

Une solution plus douce pour une migration qui convainc l'ensemble serait d'avoir le Gsheet et l'intranet en parallèle : une modification sur le Gsheet serait visible sur l'intranet, et vice-versa, au moins pour la partie la plus importante qu'est le planning. Ainsi, la fanfare pourrait s'habituer et voir les limites de la nouvelle solution.

Un projet d'API reliée au Gsheet est portée par le bureau 2026/2027 :
```mermaid
flowchart LR
    sheet[(Sheet)] <--> api[/API/]

    api<-->intranet[/Intranet/]
    api<-->discord_bot[/Discord Bot/]

    discord_bot<-->discord[/Discord/]
```

## Ouverture

Cela posé, que peut-on faire ?

La fanfare utilise :
- Gdrive (documents, classeurs, photos) pour le planning, les comptes, le suivi des instruments
- Gsheet pour le planning
- Gmail pour les contrats
- Whatsapp pour les annonces, les discussions

### Améliorer le Gsheet

Peut-être que l'on peut modifier le Gsheet pour obtenir une expérience prioraiterment meilleure sur téléphone ?

### Centraliser les usages sur Discord

Discord, via des salons, un bot et des widgets, permet d'avoir une application de discussion interactive et d'y gérer les annonces et manipulations des évènements. Une solution synchronisée avec le Gsheet est à ce jour en essai par le nouveau bureau.

### Ne rien faire

En fait, la fanfare continue de fonctionner, mais les nouvelles initiatives sont les bienvenues !
