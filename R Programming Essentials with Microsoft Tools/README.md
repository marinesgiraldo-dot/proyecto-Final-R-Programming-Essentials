# CafeHub — Análisis del programa de lealtad

## Descripción

Este proyecto usa R para explorar y analizar los datos de clientes y del programa de lealtad de CafeHub. El script importa los archivos de datos, revisa su estructura y calidad, realiza análisis básicos de compras y clasifica a los clientes según sus puntos de lealtad.

## Funcionalidades

- Importa los datos de clientes desde `customer_data.csv` y los datos de lealtad desde `loyalty_data.txt`.
- Revisa valores faltantes, identificadores duplicados y diferencias entre los clientes de ambos conjuntos de datos.
- Convierte la fecha de compra al formato de fecha de R.
- Filtra clientes mayores de 30 años y clientas que compraron smoothies.
- Calcula el gasto total por cliente.
- Clasifica los niveles de lealtad:
  - **Bronze:** menos de 200 puntos.
  - **Silver:** entre 200 y 499 puntos.
  - **Gold:** 500 puntos o más.
- Exporta los datos seleccionados y la clasificación de lealtad a archivos CSV.

## Requisitos

- R
- Paquete `dplyr`
- Los archivos de datos de entrada

## Ejecución

Abre el script en RStudio y ejecútalo. Asegúrate de que la ruta de trabajo indicada en `setwd()` corresponda a la ubicación de los archivos de datos.

## Archivos generados

- `revised_customer_data.csv`: edades y productos de las clientas que compraron smoothies.
- `revised_loyalty_data.csv`: datos de lealtad con la categoría asignada a cada cliente.
