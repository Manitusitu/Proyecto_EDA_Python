# 📊 Proyecto_EDA_PYTHON

- Este es un proyecto que he hecho para el master de Data & Analytics de ThePowerMBA, en esta ocasión he recibido unos archivos csv y xlsx para que los abra en Python y usando Numpy y Panda haga un análisis de los datos de ambos archivos. En este caso trabaje con los datos de la campaña de marketing de una institución bancaria.

## 🗂️ Estructura del proyecto

```text
├── archivos.py/              # Scripts de Python del análisis EDA, limpieza y gráficos
│   ├── analisis_eda.ipynb    # Script principal de exploración
├── datos_brutos/             # Archivos originales del dataset (CSV, Excel, JSON, etc.)
│   ├── bank-additional.csv   # Archivo csv entregado para el analisis
│   ├── customer-details.xlsx # Archivo excel entregado para el analisis
└── README.md                 # Documentación del proyecto y resultados
```

## 🧹 Limpieza y preprocesamiento

- Al empezar el proyecto lo primero que hice fue convertir los datos dentro de Python para que pudiera ser utilizable,

<img width="1473" height="576" alt="image" src="https://github.com/user-attachments/assets/8d642819-5b3d-4ea2-84b7-f7919112c37a" />

<img width="1478" height="507" alt="image" src="https://github.com/user-attachments/assets/d662e19b-835f-4efe-8808-a3115ff7260d" />


- Luego de pasarlos a Python y de asegurarme de que no tuviera filas duplicadas me encargue de fusionar ambas bases de datos.

<img width="1469" height="896" alt="image" src="https://github.com/user-attachments/assets/fa9776e8-f159-4f01-955f-2bd2d0fd834b" />



## 📈 Resultados de la exploración
- Calcule la media, la mediana y la desviacion estandar de los ingresos de la campaña de marketing siendo 93.087,21€, 92.962,00€ y 50.614,80 euros respectivamente

<img width="1478" height="127" alt="image" src="https://github.com/user-attachments/assets/d24b4cd8-a008-4b8c-8d36-70e1f9dbe92d" />


🎯 **Objetivo:** Tras mirar los datos que había en la base de datos decidí centrarme en analizar la variante "y" la cual representa el hecho de si los clientes están o no suscritos a los productos o servicios de la institución bancaria.

- Solo el 11,27% de los clientes se suscribe a nuestros productos y servicios mientras que el 88,73% restante prefieren no hacerlo.
- La gran mayoria de la gente que esta suscrita son estudiantes con una tasa de aceptacion del 31,3% mientras que los que menos tienden a aceptar son los trabajadores "blue collar" con un tasa del 6,9%.
- Los contactos que tienen más exito tienden a ser los realizados a traves del telefono movil con un 14,7% de tasa de aceptacion mientras que los realizados por telefono fijo tienen una tasa del 5,2%
- Los clientes con los que hemos tenido exito en el pasado tienen una alta probabilidad de volver a aceptar con una tasa del 65,3% mientras que la gente con la que no se ha tenido exito o que directamente no hemos hablado antes tienen una tasa de aceptacion del 14,2% y 8,8% respectivamente

- **Calidad y alcance:** He analizado 11 columnas y he podido notar como hay muchos filas las cuales no tienen coincidencia entre el CSV y el Excel habiendo un total de 22.982 filas sin coincidencia entre ambos y un total de 20.018 filas que si las tenia   .
- **Limitaciones:** las diferencias observadas son asociaciones, no demuestran causalidad. Los resultados de las columnas del Excel solo describen los registros que coincidieron al unir los archivos.

## 🎓 Agradecimientos
- Agradecimientos a ThePowerMBA por la facilitacion de conocimientos y herramientas para hacer el proyecto.
- A la comunidad de MySQL por proveer la base de datos de ejemplo Sakila.
