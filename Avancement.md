# Evolution du projet

Après la séance de brainstoriming, nous avons refait une nouvelle séance afin de clarifier encore plus précisément le rendu final de notre visualisation :

![](img/draw_rank.jpg)

Grace à cette nouvelle visualisation, nous avons une idée plus claire quant à l'affichage du ranking des sites, et nous avons aussi mis à jour la visualisation qui compare un site selectionné avec le site moyen.

Et peu de temps après nous sommes parvenus à cette idée pour la visualisation finale de la partie de ranking :

![](img/draw_rank_2.jpg)

En parallèle, nous avons monté un site web statique grâce à [jekyll](https://jekyllrb.com/) pour n'avoir qu'à éditer du *markdown* et ainsi faciliter la création du site.

Il nous était possible avec jekyll d'intégrer facilement les visualisations de *d3.js* et était en plus compatible avec le moteur de rendu des *Pages* de *Github* :

![](img/website_begin.jpg)

Pour la première visualisation du ranking des sites, nous avons commencé sur [blockbuilder](https://bl.ocks.org/pierreelliott/4152df6e66f6e9386ca439922b78cd02/ef1cc2c4f9c58626a42a6f2b0d2ac329759096bb) avec une vue pour les différentes catégories et l'affichage des sites :

![](img/ranking_1.png)

On retrouve aussi une première visualisation pour la vue de comparaison, toujours sur [blockbuilder](https://bl.ocks.org/pierreelliott/83aabd3640a5fc3effd1734a101aabd2/fa8a151781524f64e4aaec2e681ccc59565c8b52) :

![](img/compare_1.png)

Nous avons commencé à partir de là de réunir les différentes parties (les visualisations et le site web) :

![](img/expand_navigation_1.png)

Et enfin commencer à rajouter un peu de *style* aux élements html, comme les *checkboxes* ou les *buttons* :

![](img/expand_navigation_2.png)

Et avec un meilleur affichage des données on avait la première visualisation de ranking affichée sur le site web :

![](img/ranking_print.png)

Vient après l'ajout de fonctionnalités supplémentaires, comme la comparaison par catégories :

![](img/cat_ranking.png)

Puis la réinitialisation des sliders

![](img/reset_sliders.png)

Et enfin plus d'informations lorsqu'on bouge un slider, au début le tooltip ne s'affichait seulement que quand la souris se trouvait au dessus du slider :

![](img/toolti_range_1.png)

Puis le choix à été fait de garder l'information au dessus de chacun des sliders :

![](img/toolti_range_2.png)

Pour enfin arriver à une visualisation finale :

![](img/group10-teaser.png)
