# Proyecto Integrador M1: Conociendo al cliente 360°

Proyecto Integrador del Módulo 1 de Data Science, Henry. Autor: **Brayan Maldonado**.

## 1. De qué se trata

InsightReach es una agencia de marketing digital que arma campañas para negocios locales. Quiere mejorar la forma en que segmenta a sus clientes para que las campañas de restaurantes sean más efectivas.

Para eso trabajé con una base de **30.000 comensales de 10 ciudades de Estados Unidos**: la exploré, la limpié, la filtré para una ciudad (Miami), respondí preguntas de negocio con gráficos y la crucé con datos de restaurantes que obtuve de la **API de Yelp**. Con todo eso propongo una segmentación y acciones concretas para el equipo de marketing.

## 2. Estructura del repositorio

```
ProyectoM1_BrayanMaldonado/
├── README.md
├── requirements.txt
├── Notebooks/
│   ├── Avance_EDA.ipynb          # Avance 1 y 3: limpieza, EDA, preguntas de negocio, segmentación
│   └── Avance_API_Yelp.ipynb     # Avance 2: conexión a Yelp e integración
├── Documentacion/
│   ├── README.docx               # versión en Word de este README
│   └── Recomendaciones.pdf       # propuestas de segmentación para marketing
├── data/
│   ├── raw/                      # datos originales del curso
│   ├── clientes_limpio.csv       # 30.000 clientes ya limpios
│   ├── clientes_miami_segmentados.csv
│   ├── clientes_miami_yelp.csv   # clientes de Miami enriquecidos con Yelp
│   ├── yelp_miami.csv            # 200 restaurantes de Miami traídos de la API
│   ├── yelp_oferta_por_categoria.csv
│   └── yelp_respuesta_ejemplo.json
└── img/                          # gráficos exportados desde los notebooks
```

## 3. Cómo ejecutarlo

- Instalar las librerías: `pip install -r requirements.txt`
- Correr primero `Notebooks/Avance_EDA.ipynb` (genera los CSV limpios) y después `Notebooks/Avance_API_Yelp.ipynb`.
- Para consultar Yelp en vivo hay que definir la variable de entorno `YELP_API_KEY` con la clave (no está en el repositorio porque es público). Si no está definida, el notebook usa los datos que quedaron guardados en `data/`, así que se puede correr igual.

## 4. Pasos que seguí

### 4.1 Exploración inicial

Cada fila es un cliente con datos demográficos (edad, género, ciudad), económicos (estrato e ingresos), de hábitos (frecuencia de visita a restaurantes, gasto por comida, consumo de licor, preferencia alimenticia, membresía premium, medio de pago) y de contacto (teléfono y correo). Encontré valores imposibles (edades de -5 y 300, frecuencias de -3), nulos en varias columnas y teléfono y correo vacíos en la mitad de los casos. No había duplicados.

### 4.2 Limpieza

| Problema | Casos | Qué hice y por qué |
|---|---|---|
| Nombre, apellido, teléfono, correo | 4 columnas | Los eliminé porque son datos sensibles y no aportan al análisis. Antes guardé si cada cliente tiene correo y/o teléfono, porque eso define si se le puede llegar con una campaña. |
| Edad -5 o 300 | 207 | Son imposibles: las pasé a nulo. |
| Edad nula | 308 en total | Mediana (49 años). Son menos del 1% y la mediana no se ve afectada por extremos. |
| Frecuencia de visita -3 | 1.547 | Esas personas sí tienen gasto, así que sí van. Como cada estrato tiene su propio rango de frecuencia (Bajo 0-3, Medio 2-5, Alto 4-6, Muy Alto 5-10), rellené con la mediana de su estrato. |
| Gasto por comida nulo | 145 | Mediana de su estrato, por la misma razón. |
| Preferencia alimenticia nula | 1.403 | Categoría "Sin dato". No hay forma de adivinar el gusto de alguien y no quería perder el resto de su información. |

No eliminé ningún cliente. Además creé dos columnas: **gasto_mensual** (frecuencia × gasto por comida) y **grupo_edad**.

### 4.3 Filtro por ciudad: Miami

Comparé las 10 ciudades y elegí **Miami** porque es la de mayor gasto mensual promedio por cliente (~226 USD, 14% más que la segunda), la de mayor porcentaje de membresía premium (53%) y la de más clientes de estrato Alto o Muy Alto (61,5%). Tiene 3.186 clientes, suficientes para sacar conclusiones, y el material de Yelp del curso está hecho para Miami. Las preguntas que comparan ciudades las respondí con toda la base; el perfil detallado y la segmentación, solo con Miami.

### 4.4 API de Yelp

Usé el endpoint **Business Search** de Yelp Fusion (`term=restaurants`, `location=Miami`, `limit=50`) y paginé con `offset` (0, 50, 100, 150) para traer **200 restaurantes** con nombre, categorías, calificación, cantidad de reseñas, nivel de precio, ubicación y delivery. Además hice una consulta por tipo de comida con el parámetro `categories` para obtener el total de restaurantes de cada tipo en Miami (por ejemplo `seafood`, `vegetarian`, `vegan`).

Como no hay una columna en común entre clientes y restaurantes, los integré por dos dimensiones: la preferencia alimenticia del cliente con la categoría del restaurante, y el estrato del cliente con el nivel de precio ($ = Bajo, $$ = Medio, $$$ = Alto, $$$$ = Muy Alto). Con eso agregué columnas de Yelp a cada cliente de Miami.

### 4.5 Preguntas de negocio y segmentación

Respondí con gráficos las preguntas del Avance 3: clientes por ciudad, distribución por estrato, gasto mensual por ciudad, frecuencia vs gasto por estrato, gasto vs ingresos, preferencias por ciudad, perfil de los clientes de mayor gasto, membresías por ciudad y consumo de licor por edad. Usé correlaciones de Pearson y Spearman y una prueba chi-cuadrado para confirmar las relaciones más importantes.

Para segmentar a los clientes de Miami crucé **frecuencia de visita** y **gasto por comida** usando la mediana de cada una como corte, lo que da cinco grupos fáciles de explicar a un equipo de marketing.

## 5. Resultados principales

- El estrato socioeconómico explica casi todo el gasto. A mayor estrato, más visitas y más gasto por comida. La correlación entre ingreso y gasto mensual es 0,71 (Spearman 0,81), pero funciona por escalones: dentro de un mismo estrato, ganar más no implica gastar más.
- Miami es la ciudad más valiosa por cliente (226 USD al mes) y la de mayor tasa de membresía (53%). Chicago tiene más membresías en cantidad (2.215) solo porque tiene más clientes.
- Miami tiene gustos propios: Mariscos es la preferencia número uno (26%) y vegetarianos + veganos son 35%, cuando en el resto del país manda Carnes.
- Los clientes de mayor gasto (top 10%, más de 422 USD al mes) son 96% de estrato Muy Alto y 95% premium. Su preferencia de comida es igual a la del resto: se identifican por ingreso y frecuencia, no por lo que comen.
- Licor y edad: el 90% de los clientes de 18 a 29 años consume licor en restaurantes, contra ~55% del resto (chi-cuadrado significativo).
- Segmentación de Miami: el 24% de los clientes (Frecuentes de alto gasto) genera el 56% del gasto. Los Ocasionales de ticket alto (25%) son el grupo con más potencial de crecimiento.
- Yelp: los restaurantes top de Miami tienen rating promedio 4,3, son mayormente de precio medio ($$) y el precio no mejora la calificación. Hay una gran brecha entre demanda y oferta: 35% de los clientes es vegetariano o vegano y solo ~1% de los restaurantes tiene esas categorías. En Mariscos, 26% de demanda contra 6% de oferta.
- Contacto: 1 de cada 4 clientes no tiene ni correo ni teléfono cargado.

![Peso de cada segmento de Miami en cantidad de clientes y en gasto.](img/10_segmentos_miami.png)

![Preferencias de los clientes de Miami vs oferta de restaurantes en Yelp.](img/12_demanda_vs_oferta.png)

Las propuestas concretas para el equipo de marketing están en `Documentacion/Recomendaciones.pdf`.

## 6. Limitaciones

- Tomé `frecuencia_visita` como visitas por mes; el dataset no lo aclara.
- Los 200 restaurantes de Yelp no son una muestra al azar sino los mejor posicionados por Yelp.
- La equivalencia entre preferencias y categorías de Yelp es aproximada (por ejemplo, muchos restaurantes tienen platos vegetarianos sin estar etiquetados como tales).
- Comparar estrato con nivel de precio es una aproximación, no una medida exacta.
- El dataset no tiene datos de "duración de sesión" ni calificaciones propias, por eso las calificaciones vienen de Yelp.

## 7. Herramientas

Python 3, Jupyter Notebook, pandas, numpy, matplotlib, seaborn, scipy y requests. API de Yelp Fusion.
