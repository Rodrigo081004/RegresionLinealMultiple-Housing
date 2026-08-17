# 🏠 Simulador de Precios de Casas — Regresión Lineal Múltiple

Simulador interactivo de precios de casas basado en el dataset **California Housing** (`housing.csv`, 20,433 registros después de limpiar valores faltantes), usando regresión lineal múltiple entrenada con **scikit-learn**.

## 🔗 Demo en vivo

Disponible en **GitHub Pages**: https://rodrigo081004.github.io/RegresionLinealMultiple-Housing/

## 📂 Estructura

| Archivo | Descripción |
|---|---|
| `housing.csv` | Dataset original (9 variables + `ocean_proximity`) |
| `train_model.py` | Entrena la regresión lineal múltiple y exporta `model.json` |
| `model.json` | Coeficientes, intercepto, métricas y rangos de entrada (generado) |
| `index.html` | Interfaz del simulador |
| `simulador.js` | Predicción en el navegador (JS puro, sin servidor) |
| `requirements.txt` | Dependencias de Python |

## 🧠 Modelo

- **Método**: `LinearRegression` de scikit-learn (mínimos cuadrados ordinarios).
- **Predictores (12)**: longitud, latitud, edad mediana de la casa, total de habitaciones, dormitorios, población, hogares, ingreso medio + 4 variables dummy de `ocean_proximity` (one-hot, base `<1H OCEAN`).
- **Preprocesado**: imputación de 207 valores faltantes con la mediana; split 80/20 con `random_state=42`.
- **Rendimiento (test)**:
  - R² = **0.6488**
  - MAE = **$50,413**
  - RMSE = **$69,298**

La predicción se calcula como:

```
precio = intercepto + Σ (coeficienteᵢ × variableᵢ)
```

El navegador replica exactamente esta fórmula con los coeficientes de `model.json` (paridad verificada contra scikit-learn), así que **no requiere servidor**.

## 🚀 Uso local

```bash
pip install -r requirements.txt
python train_model.py     # regenera model.json
python -m http.server 8000
# abre http://localhost:8000
```

## 📦 Despliegue en GitHub Pages

1. Sube el repo a GitHub (rama `main`).
2. Ve a **Settings → Pages**.
3. En *Build and deployment*, elige **Deploy from a branch** y selecciona `main` / carpeta raíz (`/`).
4. Guarda y espera a que el sitio se publique (1–2 min).

Sin build ni configuración adicional: el simulador corre 100 % en el navegador.

## ⚠️ Notas

- El modelo es de regresión lineal simple sobre datos crudos; el R² (~0.65) es el esperado para este dataset sin ingeniería de características. Es un modelo educativo, no apto para valoración real.
- El precio máximo del dataset está truncado en $500,001 (dato oficial de California), lo que limita las predicciones altas.