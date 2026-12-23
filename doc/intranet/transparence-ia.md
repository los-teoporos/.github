# Transparence IA

## Consommation

Claude Code a été utilisé intensivement pour générer des commits jusqu'au 10 avril.
D'après [claude-carbon](https://github.com/gwittebolle/claude-carbon), 7 137 g de C02 ont été émis sur une vingtaine de
sessions de développement.

Cela représente environ 60 km en voiture (7 137 / 120 gCO2e/km). Soit L'équivalent d'un aller retour Bordeaux-Libourne
en voiture.

Ce n’est que le coût d’utilisation de l’IA, le coût d’entraînement étant inconnu et sans doute très grand.

## Constatations

> Ce projet était l'occasion de mesure la capacité de développement d'une IA sur un projet dès sont départ.

Le travail avec Laravel+Filament+Tailwind+Claude est très efficace, robuste (1er bug introduit par du code humain) et
nécessite très peu d'aller retours.

La complexité croissante du site rend l'IA moins performante au fil du temps si on ne cadre pas le contexte à charger,
ni la tâche à réaliser.

Le code produit par l'IA est plutôt fait pour l'IA car beaucoup de répétitions (peut-être que le prompt n'est pas assez
exhaustif malgré les guidelines laravel). Après passage d'un humain, le code redevient plus cadré, refactorisé.

L'IA pense bien mieux aux edge-cases lors des développement et refactorisations.
