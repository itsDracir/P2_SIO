# P2_SIO — Filtrado colaborativo

Predicción de las 40.000 valoraciones ocultas de restaurantes con **k-NN por ítems** sobre residuos de sesgos
(μ + b_u + b_i). **MAE oficial: 3,132.**

## Contenido

- `filtrado_colaborativo_knn.ipynb`: código completo (carga, validación, métodos, predicción final y comprobación).
- `resultats.csv`: predicciones finales (mismo formato que `template.csv`).
- `InformeP2.pdf`: informe de la práctica.- `ConjuntDades_P2/`: ficheros oficiales del enunciado (sin modificar).
- `predicciones/validacion_knn.csv`: predicciones sobre nuestra validación propia.

## Cómo ejecutarlo

```
pip install -r requirements.txt
jupyter notebook filtrado_colaborativo_knn.ipynb
```

Ejecutar el notebook desde la carpeta `P2_SIO` (usa rutas relativas) y lanzar todas las celdas. Genera
`resultats.csv` y lo evalúa con `ConjuntDades_P2/compute_mae.py`. Tarda unos 20 segundos.

Comprobación manual del MAE:

```
python ConjuntDades_P2/compute_mae.py ConjuntDades_P2/target_recommendations.csv resultats.csv
```
