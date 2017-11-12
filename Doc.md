<h1>Documentation développeur</h1>

<h2>Utilisation des API Google</h2>

<h3>Formatage du nom de l'arrêt</h3>

Afin de pouvoir faire des requêtes à l'API Google et ainsi de retrouver les données des bus, il faut commencer par formater le nom de l'arrêt. En effet, le nom de l'arrêt seul ne suffit pas. Le monde étant trop vaste, si je fais une requête avec un nom d'arrêt un peu trop conventionnel, prenons par exemple "Ecluse", il y a de fortes probabilités pour que Google trouve des "Ecluse" dans d'autres pays.

<p>
    Pour ainsi donc récupérer le nom de l'arrêt exact, il faut faire une requête de ce type au service "GeoCoding" de Google :
</p>

`https://maps.google.com/maps/api/geocode/json?address=Marin-Gare&components=administrative_area:Neuchâtel|country:CH&key=<votre clé>`

Dans cet exemple, nous allons rechercher la localité de l'arrêt "Marin-Gare". Remarquez le paramètre `administrative_area:Neuchâtel`, il est de rigueur de remplacer la valeur de ce champs par le nom de la région de l'arrêt. Il y aura donc les valeurs possibles suivantes :

<ul>
    <li>
        "Neuchâtel" pour la région "Littoral & Val-de-Ruz".
    </li>
    <li>
        "La Chaux-de-Fonds" pour la région "La Chaux-de-Fonds (jour)" et "La Chaux-de-Fonds (soir et dimanche)".
    </li>
    <li>
        "Le Locle" pour la région "Le Locle, Montagnes & Val-de-Travers".
    </li>
</ul>

Google nous fourni alors une tonne de donnée relative à l'arrêt "Marin-Gare" sous format JSON. L'information qui nous intéresse le plus est l'attribut `long_name` lui-même contenu dans l'attribut `address_components`. Cet attribut contient la localité de l'arrêt qui sera dans notr exemple `Marin-Epagnier`.

En concaténant le nom de notre arrêt ainsi que la localité précédemment récupérée, notre nom d'arrêt final pour la requête des horaire est "Marin-Gare, Marin-Epagnier".

<h3>Récupération des horaires</h3>

La récupération des horaire ce fait grâce à l'api "Directions" de Google. La requête à effectuer pour récupérer le prochain départ à l'arrêt "Marin-Gare" est la suivante :

`https://maps.googleapis.com/maps/api/directions/json?origin=Marin%20Gare,%20Marin-Epagnier&destination=St-Honoré,%20Neuchâtel&region=ch&mode=transit&key=<votre clé>`

À noter qu'il est obligatoire de renseigner le paramètre `destination` afin de préciser à Google dans quelle direction l'on part. Nous prendrons dans notre cas le dernier arrêt de la ligne qui sera donc "St-Honoré".

Le problème majeur est que Google ne nous retourne que le prochain départ à cette arrêt, n'importe qu'elle ligne qu'il soit. Notre arrêt Marin-Gare accueil deux lignes, 101 et 107, et il n'est pas possible de préciser la ligne désirée.

Nous utiliserons, pour palier à ce problème, le paramètre `departure_time` pour renseigner l'heure de départ. Pour choisir donc le prochain prochain départ, nous affecterons à ce paramètre l'heure de départ du départ précédent. On peut, de cette manière, "boucler" en vérifiant à chaque itération la valeur du paramètre `short_name` de `line`. Si la ligne correspond à la ligne sélectionnée par l'utilisateur, nous enregistrerons le paramètre `text` de `departure_time` comme étant l'heure du prochain départ.

 