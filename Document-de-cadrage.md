# Quel est le problème abordé / à quel besoin répondez vous ?
*Expliquer en un paragraphe le problème que vous abordez, et le besoin auquel vous souhaitez répondre.*  
**Comment classer les sites internet suivant leur consommation de données ?**  
En considérant que tout un chacun n'a pas un forfait de données illimité, il peut être intéressant de classer les différents sites internet visités *habituellement* suivant leur consommation de cette ressource rare (et *éventuellement* leurs performances).

# À qui s’adresse la visualisation, quelles tâches seront effectuées au travers de votre projet ?
*Clarifier le public principal de votre projet. Lister 3 tâches que votre projet permettra d’effectuer. Par ex. : “identifier l'application qui consomme le plus de données sur mon smartphone”. Expliquer pourquoi ces tâches vous semblent les plus importantes.*  
Le public est les personnes qui sont concernées par leur consommation de données et qui souhaitent plus d'informations sur le poids de leur trafic personnel.  
Les 3 tâches que notre projet permettra d'effectuer (car elles apportent les réponses aux questions fondamentales de notre problématique) :
* Comparer/Classer les principaux sites utilisés selon plusieurs critères
* Identifier les *outliers* peu regardant sur leur consommation
* Comparer la consommation d'un site à la moyenne des sites similaires

# Sources de données choisies
- Lister les sources de données identifiées, pour chacune identifier leur intérêt principal et leurs limites potentielles. Clarifier si vous souhaitez en fusionner plusieurs ou pensez privilégier une en particulier. En cas de surprise/problème imprévu lié aux données, quel est votre plan de secours ?  
  * N'ayant pas trouvé de jeu de données pertinent, nous avons décidé de le construire nous même. Pour cela nous exportons les données de l'inspecteur d'un navigateur en json, après du pré-traitement nous sommes capables d'exploiter ces données avec D3. 

- Travaux important liés au projet
- Lister 3 projets liés au votre, par exemple : des projets avec des jeux de données similaires, des projets proposant des techniques de visualisation que vous trouvez intéressantes, des articles scientifiques présentant une technique ou une description du problème qui vous sera utile... Pour chaque travail, expliquer en quoi il vous semble intéressant par rapport à votre projet, et en quoi il pourrait être amélioré.  
  * __Data consumption of popular video & audio streaming apps compared__ _par muvi.com_ : Compare les consommations des différents sites de streaming audio et vidéo. Ces visualisations sont simples et efficaces, mais de grosses différences affichées sont en fait expliqué par un écart de qualité de streaming mais cela n'est décrit que dans le texte en dessous, il aurait été mieux de l'indiquer directement sur le graphique. Cette visualisation est statique, elle aurait pu être améliorée en étant dynamique, avec tout simplement des tooltips par exemple. https://www.muvi.com/blogs/comparison-data-consumption-favorite-audio-video-streaming-apps.html 

# Organisation
- Quels moyens de communications avez vous mis en place (email, tracking github, slack...) ?
- - Messenger, Issues Github
- Quelles sessions de travail avez vous prévu hors du cours d’ici au 9 janvier ?
- - Nous prévoyons environ 2h de travail par semaine (en présentiel ou non) en avisant le travail à effectuer pour la séance suivante et en réévaluant la quantité de travail restante.
- Quels rôles avez vous identifiés au sein du groupe (design, développement D3, pré-traitement des données, suivi, etc.) ?
- - Rôles identifiés :
- - - Récupération des données : Tout le monde
- - - *Data-engineer* : @jperier
- - - Intégration : @quvil
- - - Réalisation visualisation 1 : @GarySublet
- - - Réalisation visualisation 2 : @pierreelliott  
Ces rôles ne sont pas exclusifs, et il est attendu que tout le monde contribue à la conception et au code des visualisations. Nous utilisons les fonctions de suivi de projet de github pour évaluer en partie la contribution de chacun au projet.
- Scan des esquisses finales  
*Cf, page d'accueil*
- Si votre projet a évolué depuis, en créer de nouvelles.