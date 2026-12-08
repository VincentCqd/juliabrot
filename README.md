# Juliabrot

Explorateur interactif de l'ensemble **Juliabrot** — l'objet 4D qui réunit les ensembles de **Mandelbrot** et de **Julia** pour la famille `z_{n+1} = z_n^d + c`, rendu en WebGL.

Chaque point est une paire (z₀, c) : la fractale complète vit en 4 dimensions. Juliabrot en montre trois vues liées :

- **Plan de gauche** — fait varier `c` avec z₀ fixé (z₀ = 0 → ensemble de Mandelbrot).
- **Plan de droite** — fait varier `z₀` avec c fixé → ensemble de Julia de c, avec l'orbite de z₀.
- **Seed solid** — une coupe 3D plane de l'ensemble 4D, rendue en ray-marching. L'angle θ fait tourner la coupe d'un plan à l'autre (0° = Mandelbrot, 90° = Julia).

## Fonctionnalités

- Pan, zoom (molette / double-clic), déplacement des marqueurs ◆ (c) et ● (z₀)
- Puissance `d` réelle (1.5 → 6), nombre d'itérations réglable, 4 palettes
- Animations : z₀ en cercle, c le long de la cardioïde, balayage de θ, rotation 3D
- Champs numériques : clic pour taper, glisser pour ajuster, ↑↓ (Shift ×10)
- Préréglages (« Places to start… »)

## Lancer

Aucune dépendance ni build : ouvrir `index.html` dans un navigateur compatible WebGL.

```bash
python3 -m http.server 8000
```

puis http://localhost:8000.
