---
{
  "titre": "Utilisation d'Astro pour améliorer les performances du Portfolio",
  "date": "2026-11-28",
  "brouillon": false,
  "source_url": "https://astro.build/",
  "entete": 1,
  "demos": [
    {
      "discriminant": "html",
      "value": {
        "fichier": "demos/0/value/fichier.html",
        "hauteur": 400
      }
    }
  ]
}
---
Le site originel était extrêmement lent et accumulai beaucoup de dette technologique, en effet, celui-ci était écrit en php natif sans framework.

Etant a la recherche d'optimisation, j'ai décidé de pivoter vers Astro, qui est un **framework javascript**.

Cela m'a aiussi permis d'optimiser les médias et les polices d'écritures ce qui est un gain important.

## Gains de performance

Pour vérifier les gains réels, j'ai mesuré les performances de l'ancien site grâce à [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview?hl=fr) :

#### Mobile (connexion et processeur ralentis artificiellement)

{% table %}
- Page
- Score
- LCP (affichage du plus grand élément)
- Poids de la page
---
- Accueil
- 65 → **100**
- 17,6 s → **0,8 s**
- 4,2 Mo → **0,3 Mo**
---
- Projets
- 54 → **100**
- 61 s → **0,8 s**
- 15,6 Mo → **0,4 Mo**
---
- Détail d'un projet (MarketSpider)
- 76 → **96**
- 7,5 s → **2,8 s**
- 2,2 Mo → **0,3 Mo**
---
- Veille
- 77 → **90**
- 3,5 s → 1,6 s
- 2,5 → 2,1 Mo
{% /table %}

#### Desktop

{% table %}
- Page
- Score
- LCP
---
- Accueil
- 83 → **100**
- 2,9 s → **0,3 s**
---
- Projets
- 75 → **100**
- 9,8 s → **0,7 s**
---
- Détail d'un projet
- 97 → **100**
- 1,2 s → **0,6 s**
---
- Veille
- 100 → 100
- 0,7 s → 0,4 s
{% /table %}
