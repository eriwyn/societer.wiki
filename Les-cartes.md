# Génération des cartes

La génération des cartes est la dernière opération réalisée lors de la création d'un nouveau monde. Les cartes sont des images au format PNG. Elles son stockées dans le dossier utilisateur du terrain \:

`user://terrain/<nom du monde>/<nom du fichier image>.png`

La génération des cartes s'effectue par un parcours des `VoronoiCenter` d'une instance de la classe `Terrain` \:

```gdscript
for center in terrain.get_centers():
  if not center.get_data("water"):
    var voronoi = center.get_data("voronoi")
    var voronoi_bounding_box = center.get_data("voronoi_bounding_box")
```

La variable `voronoi` contient le _polygone_ que forme le **_voronoi_** pour ce point. Il s'agit d'un tableau de [`Vector2`](https://docs.godotengine.org/fr/stable/classes/class_vector2.html).

La variable `voronoi_bounding_box` est un objet de la classe [`Rect2`](https://docs.godotengine.org/fr/stable/classes/class_rect2.html).
Cet objet mémorise la _**position**_ ainsi que la _**taille**_ du rectangle qui contient le _**voronoi**_.

On commence par créer une image de la taille du `voronoi_bounding_box` \:

```gdscript
var voronoi_image = Image.new()
voronoi_image.create(int(voronoi_bounding_box.size.x), int(voronoi_bounding_box.size.y),false,Image.FORMAT_RGBA8)
```

On remarque au travers du format de l'image `Image.FORMAT_RGBA8` qu'elle contient une _**couche alpha**_. Nous allons maintenant calculer, pour chaque pixel de cette petite image, la valeur de cette couche alpha. Il s'agit d'un nombre compris entre `0.0` et `1.0` et qui va donner pour ce pixel son degré de transparence.

Donc, pour chaque pixel de cette petite image \:

```gdscript
for x in int(voronoi_bounding_box.size.x):
  for y in int(voronoi_bounding_box.size.y):
```

Nous allons calculer le _**polygone**_ du pixel \:

```gdscript
var pixel = []
pixel.append(Vector2(voronoi_bounding_box.position.x + x, voronoi_bounding_box.position.y + y))
pixel.append(Vector2(voronoi_bounding_box.position.x + x + 1, voronoi_bounding_box.position.y + y))
pixel.append(Vector2(voronoi_bounding_box.position.x + x + 1, voronoi_bounding_box.position.y + y + 1))
pixel.append(Vector2(voronoi_bounding_box.position.x + x, voronoi_bounding_box.position.
```

Nous avons maintenant deux polygones \:
- `voronoi`
- `pixel`

![voronoi_carte](https://user-images.githubusercontent.com/563483/190249423-00b510a8-ccb2-4383-858f-1a19278699ac.svg)

Sur l'image ci-dessus \:
- en rouge, nous avons le `voronoi_bounding_box`
- en bleu, nous avons le _**polygone**_ `pixel`
- en vert (plein), nous avons le _**polygone**_ `voronoi`

L'intersection entre le polygone voronoi et le polygone pixel nous donne une nouvelle forme qui, si nous calculons sa surface, nous donne exactement ce dont vous avons besoin, a savoir le pourcentage de remplissage du pixel, c'est a dire la valeur de le couche alpha pour notre pixel.

Il s'agit de la fonction suivante \:

```gdscript
var alpha = Global.pixel_area(voronoi, pixel)
```

Cette fonction est implémentée dans la classe Global \:

```gdscript
func pixel_area(voronoi, pixel):
  var polygons = Geometry.intersect_polygons_2d(voronoi, pixel)
  var number = polygons.size()
  var area = 0.0
  if(number == 0):
    return(0.0)
    if(number > 1):
      print_debug("Number of polygons : %d" % (number))
      for idx in number:
        area += polygon_area(polygons[idx])
  return(area)
```

Et la fonction `polygon_area()` est elle aussi implémentée dans la classe Global \:

```gdscript
func polygon_area(polygon):
  var a = 0.0
  var b = 0.0
  var next = 0
  var size = polygon.size()
  if(Geometry.is_polygon_clockwise(polygon)):
    for idx in range(size-1, -1, -1):
      next = idx - 1
      if(next == 0):
        next = size - 1
      a += polygon[idx].x * polygon[next].y
      b += polygon[idx].y * polygon[next].x
  else:
    for idx in size:
      next = idx + 1
      if(next == size):
        next = 0
      a += polygon[idx].x * polygon[next].y
      b += polygon[idx].y * polygon[next].x
  return((a - b) / 2.0)
```
Il s'agit de l'algorithme de calcul de la [surface d'un polygone irrégulier](https://fr.wikihow.com/calculer-la-surface-d%27un-polygone#Trouver-l.E2.80.99aire-d.E2.80.99un-polygone-irr.C3.A9gulier).

Nous pouvons maintenant calculer la couleur du pixel en fonction du _**biome**_ du _**center**_ et initialiser le pixel dans l'image \:

```gdscript
var color
if center.get_data("coast"):
  color = Color(0.708, 0.646, 0.138, alpha)
else:
  color = Color(0.253, 0.621, 0.229, alpha)
voronoi_image.set_pixel(x,y,color)
```

Il ne nous reste plus qu'à appliquer cette petite image du _**voronoi**_ à la grande image de la carte \:

```gdscript
image.blend_rect(voronoi_image,
                 Rect2(0.0,
                       0.0,
                       voronoi_bounding_box.size.x,
                       voronoi_bounding_box.size.y),
                 voronoi_bounding_box.position)
```