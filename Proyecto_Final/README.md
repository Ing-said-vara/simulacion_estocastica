# Simulación estocástica de ingresos de profesionales de TI
Por: Pedro Said Vara Chacón
Proyecto final del curso de Simulación Estocástica de la Maestría en Estadística Aplicada, Universidad Juárez del Estado de Durango.

## Descripción

El proyecto estudia la distribución hipotética de ingresos mensuales de profesionales de tecnologías de la información mediante simulación Monte Carlo. Se consideran la experiencia laboral, el uso de inteligencia artificial y una perturbación aleatoria. Se comparan tres probabilidades de adopción (20 %, 50 % y 80 %) y se analiza la sensibilidad a la probabilidad de uso y a la diferencia salarial condicional supuesta.

Los datos son sintéticos y se generan en el propio notebook. Los parámetros no se estimaron con salarios reales y los resultados no permiten realizar inferencias causales ni generalizar al mercado laboral de América Latina.

## Archivos

| Archivo | Contenido |
|---|---|
| `simulacion_monte_carlo.ipynb` | Notebook ejecutado, código, tablas, figuras e interpretación. |
| `informe_final.pdf` | Informe académico con metodología, resultados y referencias. |
| `requirements.txt` | Versiones de las librerías utilizadas en la ejecución de referencia. |

## Ejecución local (opcional)

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter
jupyter notebook simulacion_monte_carlo.ipynb
```

## Metodología

- 10 000 perfiles independientes por escenario, con números aleatorios comunes entre escenarios.
- Modelo log-lineal con ingresos positivos por construcción.
- Comparación con la media teórica y 30 repeticiones independientes del escenario moderado.
- Intervalos de confianza Monte Carlo y percentiles de ingresos individuales.
- Análisis de sensibilidad de 12 combinaciones de parámetros.

Los intervalos de confianza cuantifican el error de simulación de la media, no la incertidumbre de salarios reales. Los resultados y referencias se detallan en el informe y en el notebook.
