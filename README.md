# Predicción y explicación de las ventas diarias de un supermercado

Segundo trabajo de teoría de **Inteligencia de Negocio** (Universidad de Oviedo, curso 2026-27).
Autor: Ringo Sánchez García.

## De qué va

Con los datos de *The Complete Journey* de dunnhumby (dos años de compras de 2.500 hogares de una cadena de supermercados) construyo una serie con lo que vende el supermercado cada día y:

1. **Predigo** las ventas de los próximos 14 días con varios métodos de series temporales (referencias, ETS, SARIMA, árboles potenciados y una combinación) evaluados con un banco de pruebas de origen móvil.
2. **Explico** con SHAP qué variables mueven las predicciones del modelo de árboles (día de la semana, festivos, campañas...).

## Estructura

```
trabajo2/
├── datos/                  # no se sube a GitHub (ver abajo)
├── figuras/                # gráficos que se usan en la memoria
└── notebooks/
    ├── 01_datos.ipynb          # serie diaria, ciclo semanal, festivos y variables de calendario
    ├── 02_prediccion.ipynb     # banco de pruebas, referencias, ETS, SARIMA, árboles y combinación
    └── 03_explicacion.ipynb    # SHAP sobre el modelo de árboles
```

## Datos

Los archivos originales no están en el repositorio porque `transaction_data.csv` pesa unos 140 MB y GitHub no admite archivos de más de 100 MB. Se descargan de [Kaggle](https://www.kaggle.com/datasets/frtgnn/dunnhumby-the-complete-journey) y hay que dejar en la carpeta `datos/`:

- `transaction_dataa.csv` (el `transaction_data.csv` de dunnhumby)
- `campaign_desc.csv`

El archivo `datos/serie_diaria.csv` lo genera el notebook `01_datos.ipynb` y lo usan los otros dos.

## Cómo ejecutarlo

1. Instalar las librerías:
   ```
   pip install pandas numpy matplotlib scipy statsmodels scikit-learn shap
   ```
2. Ejecutar los notebooks **en orden**: `01_datos` → `02_prediccion` → `03_explicacion`.

La celda de los árboles potenciados de `02_prediccion` tarda unos minutos, porque entrena un modelo en cada uno de los 29 orígenes.

## Resultados principales

| Método | MASE | Error medio al día |
|---|---|---|
| Persistencia | 1,24 | 2.500 $ |
| Estacional ingenua | 1,05 | 2.120 $ |
| ETS | 0,72 | 1.450 $ |
| SARIMA | 0,71 | 1.430 $ |
| Árboles potenciados | 0,77 | 1.550 $ |
| **Combinación** | **0,70** | **1.410 $** |

- La serie tiene un **ciclo semanal** muy fuerte y unos pocos **festivos** (Acción de Gracias y Navidad) que rompen el patrón.
- ETS y SARIMA aciertan mejor los días normales; los árboles, los festivos. La **combinación** de los tres es la mejor: se equivoca un 11 % de lo que se vende.
- Según SHAP, lo que más pesa es el **día de la semana**. Festivo y víspera tienen muchísimo efecto aunque solo sean unos pocos días, y el efecto que parecen tener las campañas está mezclado con la Navidad.
