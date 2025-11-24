# Predicción de Carreras (Runs) — MLB 2008

Se ha desarrollado un modelo basado en **Random Forest** para estimar el número de carreras anotadas a partir del número de bateos. El objetivo fue construir un predictor sencillo y robusto utilizando la variable disponible.

## Resultados principales
- R² en test: **0.804**
- RMSE: **37.12**
- MAE: **31.45**

## Contenido del repositorio
- `beisbol.csv` — dataset con los registros utilizados.
- `Algoritmo de regresión besibol.ipynb` — notebook con el análisis, optimización de hiperparámetros y visualizaciones.
- `best_rf_model.pkl` — modelo entrenado y listo para usar.

## Uso rápido
```python
import joblib
modelo = joblib.load('best_rf_model.pkl')
# Ejemplo: predicción para 5600 bateos
print(modelo.predict([[5600]]))
```
