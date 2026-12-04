# EDA: [Nombre del Proyecto o Dataset]

Breve descripción del propósito del análisis y la pregunta principal que busca responder (por ejemplo: identificar patrones de fuga de clientes, estacionalidad de ventas o anomalías en sensores).

## Hallazgos clave

- **Hallazgo 1:** [Resumen conciso del patrón o métrica principal encontrada].
- **Hallazgo 2:** [Correlación, segmento destacado o diferencia relevante entre grupos].
- **Hallazgo 3:** [Calidad de datos, sesgos, valores atípicos o huecos temporales detectados].

## Estructura del proyecto

```text
├── data/
│   ├── raw/                  # Datos originales (sin modificar)
│   └── processed/            # Datos limpios o intermedios generados
├── notebooks/
│   └── 01_eda_exploracion.ipynb
├── src/
│   ├── data_cleaning.py      # Funciones de limpieza y transformación
│   └── visualizations.py     # Funciones para generar gráficos
├── reports/
│   └── figures/              # Gráficos exportados (.png, .svg, .html)
├── requirements.txt
└── README.md