Pour La documentation de l'API,

il faut aller sur un navigateur(Firefox,Chrome,Edge etc...) et aller sur ce lien:

http://localhost:3000/api-docs/

Sur ce lien, vous pourriez voir les routes avec les GET,POST,PUT,PATCH et DELETE.

Pour la mise à jour d'une pizza nous avons décider de choisir PATCH au lieu de PUT car on modifie seulement 1 valeur qui est le 
prix de la pizza donc c'est plus rapide et plus sur d'utiliser PATCH pour cela.

Documentation Technique : API Ingredients
Cette API permet la gestion complète des ingrédients utilisés dans le projet Pizza du Jour. Elle est construite avec Node.js, Express, et communique avec une base de données MySQL.

Vue :
Base URL : /ingredients

Format de données : JSON

Documentation interactive : Disponible via Swagger

Spécifications des Endpoints : 
Méthode Get : Retourne la liste complète des ingrédients enregistrés en base de données, triés par ID (URL : /)

Méthode Post : Ajoute un nouvel ingrédient à la base de données

Méthode Get (pour récupérer les ingrédients par ID) : Récupère les détails d'un ingrédient spécifique

Méthode Put : Modifie le nom d'un ingrédient existant

Méthode Delete : Supprime définitivement un ingrédient de la base


Documentation Technique : API Pizzas
Cette API gère le catalogue de pizzas, leurs prix, leurs compositions (ingrédients) et la gestion dynamique de la Pizza du Jour

Vue: 
URL : /pizzas

Format de données : JSON

Tables SQL impactées : pizzas, pizza_du_jour, ingredients, pizzas_has_ingredients

Spécifications des Endpoints :
Méthode Get : Récupère la liste de toutes les pizzas disponibles au menu (URL : /pizzas)

Méthode Post : Ajoute une nouvelle pizza à la base de données

Méthode Get (pour récupérer les ingrédients par ID) : Récupère les détails d'une pizza spécifique

Méthode Put : Modifie les détails d'une pizza existante

Méthode PATCH (/pizzas/:id/price) : Modifie uniquement le prix d'une pizza existante.

Méthode Delete (/pizzas/:id) : Supprime définitivement une pizza de la base

Méthode Get (/pizzas/:id/ingredients) : Récupère une pizza et la liste complète de ses ingrédients associés via une jointure SQL

Gestion pizza de jour : 
GET /pizzas/jour : 
Récupère les informations de la pizza actuellement définie comme "spéciale du jour"

POST /pizzas/jour : 
Initialise la pizza du jour

PUT /pizzas/jour : 
Modifie la pizza du jour actuelle par une autre


