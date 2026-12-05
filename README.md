# 📊 Andes Capital Real Estate · Análisis Comercial Inmobiliario

![Tableau](https://img.shields.io/badge/Tableau-Public-E97627?logo=tableau&logoColor=white)
![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![Periodo](https://img.shields.io/badge/Periodo-2023--2024-4e79a7)
![License](https://img.shields.io/badge/License-MIT-green)

Análisis del desempeño comercial de una empresa inmobiliaria con operaciones en **Bogotá** y **Ciudad de México** (2023-2024): cómo crece, de dónde vienen sus ingresos y qué tan recurrentes son sus clientes. El resultado es un dashboard ejecutivo de 3 páginas en Tableau Public, acompañado de un notebook en Python que reproduce y valida las cifras.

### 👉 [Ver el dashboard interactivo en Tableau Public](https://public.tableau.com/app/profile/jefferson.velasco/viz/AndesCapitalRealEstate_17956562865060/OverviewEjecutivo#1)

![Overview Ejecutivo](images/01_overview_ejecutivo.png)

---

## 📌 Resumen

| Ingreso total | Ventas | Ticket promedio | Comisión total | Crecimiento YoY |
|:---:|:---:|:---:|:---:|:---:|
| **$6.012.502.170** | **8.500** | **$707.353** | **$200.627.166** | **+11,1%** |

## 🎯 Preguntas de negocio

**Desempeño general**
- ¿Cuál es el ingreso total, la cantidad de propiedades vendidas, el precio promedio y la comisión total?

**Análisis comercial**
- ¿Qué tipo de propiedad genera más ingresos?
- ¿Qué segmento de clientes compra más propiedades?
- ¿Qué canal de venta genera mayores ingresos?

**Análisis temporal**
- ¿Cómo evolucionan las ventas en el tiempo y el negocio crece año contra año?

**Cohortes de clientes**
- ¿Los clientes vuelven a comprar después de su primera compra?
- ¿Qué cohortes generan más compras e ingresos con el tiempo?

## 📂 Datos

Tres tablas en `data/` (3.500 clientes, 8.000 propiedades, 8.500 ventas entre el 01/01/2023 y el 31/12/2024):

| Tabla | Contenido | Columnas |
|---|---|---|
| `hecho_ventas_propiedades.csv` | Transacciones de venta | `id_venta`, `fecha_venta`, `id_cliente`, `id_propiedad`, `ciudad`, `precio_venta`, `tipo_propiedad`, `canal_venta`, `porcentaje_comision`, `monto_comision` |
| `dim_clientes.csv` | Clientes y segmentación | `id_cliente`, `segmento_comprador`, `pais`, `ciudad` |
| `dim_propiedades.csv` | Características de las propiedades | `id_propiedad`, `tipo_propiedad`, `ciudad`, `barrio`, `habitaciones`, `tamano_m2`, `precio_publicado`, `categoria_propiedad` |

**Calidad de datos:** sin nulos, sin duplicados en claves primarias y con integridad referencial completa (toda venta tiene un cliente y una propiedad existentes). No fue necesario eliminar ni imputar registros.

## 🧩 Modelo de datos

Esquema estrella con `hecho_ventas_propiedades` como tabla de hechos:

- `dim_clientes` → relación por `id_cliente` (1:*)
- `dim_propiedades` → relación por `id_propiedad` (1:*)
- Las fechas se analizan con `fecha_venta` mediante las jerarquías de fecha de Tableau.

## 🧮 Medidas y campos calculados

| Medida | Cálculo (Tableau) |
|---|---|
| Ingreso total | `SUM([precio_venta])` |
| Cantidad de ventas | `COUNTD([id_venta])` |
| Ticket promedio | `AVG([precio_venta])` |
| Comisión total | `SUM([monto_comision])` |
| Participación de ingresos | `SUM([precio_venta]) / SUM({FIXED : SUM([precio_venta])})` |
| Primera compra del cliente | `{FIXED [id_cliente] : MIN([fecha_venta])}` |

**Crecimiento YoY:** ingresos 2024 vs 2023 (+11,1%). **Cohortes:** filas = mes de primera compra, columnas = mes de cada venta.

## 🖥️ Dashboard

### 1. Overview Ejecutivo
KPIs principales, tendencia mensual de ingresos, ingresos por ciudad y crecimiento anual.

![Overview Ejecutivo](images/01_overview_ejecutivo.png)

### 2. Análisis Comercial
Ingresos por tipo de propiedad, canal y segmento, con una tabla de semáforo (Bueno: ingreso ≥ $2.000M · Moderado: ≥ $1.900M · Crítico: < $1.900M).

![Análisis Comercial](images/02_analisis_comercial.png)

### 3. Análisis de Cohortes
Matriz de mes de cohorte contra mes de venta (cantidad de ventas).

![Análisis de Cohortes](images/03_analisis_cohortes.png)

## 🔎 Hallazgos clave

- **Crecimiento:** los ingresos pasaron de $2.847,70M en 2023 a $3.164,80M en 2024 (**+11,1%**), con picos en marzo-abril y septiembre-noviembre.
- **Tipo de propiedad:** **Casa** lidera en ingresos ($2.241M; ticket de $964.086). **Comercial** es segunda ($1.925M) con el ticket más alto ($1.797.098). **Departamento** domina en volumen (5.105 ventas) pero con el ticket más bajo ($361.856).
- **Ciudad:** Ciudad de México ($3.242,23M) supera a Bogotá ($2.770,27M).
- **Canal:** **Corredor** concentra el **72,8%** de los ingresos ($4.380M) frente al 27,2% del canal Directo ($1.633M).
- **Segmento:** **Primera vez** concentra la mayor parte de las compras (5.302) y de los ingresos ($3.784M), seguido de Inversionista (2.093) y Alto patrimonio (1.105).
- **Recurrencia:** el **77,1%** de los clientes (2.421 de 3.139) compró más de una vez, y el **61,2%** de las ventas ocurre después del mes de primera compra del cliente.
- **Cohortes:** las de **2023-03** y **2023-04** son las más grandes (373 y 365 ventas en su mes inicial) y las que más compras acumulan después.

## 💡 Recomendaciones

1. **Priorizar Casa y Comercial**, que sostienen los mayores ingresos, sin descuidar el volumen de Departamento.
2. **Fortalecer los incentivos al canal Corredor** y mejorar la conversión del canal Directo para reducir la dependencia de intermediarios.
3. **Crear un programa de seguimiento postventa** para compradores de primera vez y para las cohortes de 2024 durante los 3 meses posteriores a la compra, dado el alto nivel de recompra.

## ⚠️ Limitaciones

- Las cohortes de 2023 tienen más meses observados que las de 2024, por lo que su recurrencia acumulada no es directamente comparable.
- `segmento_comprador` es un atributo fijo del cliente: un cliente "Primera vez" puede registrar varias compras, así que describe su perfil de entrada y no el orden de la compra.
- La diagonal de la matriz de cohortes cuenta **ventas** del mes de cohorte (puede incluir varias compras del mismo cliente), no clientes únicos.

## 🗂️ Estructura del repositorio

```
andes-capital-real-estate-tableau/
├── data/
│   ├── dim_clientes.csv
│   ├── dim_propiedades.csv
│   └── hecho_ventas_propiedades.csv
├── images/
│   ├── 01_overview_ejecutivo.png
│   ├── 02_analisis_comercial.png
│   └── 03_analisis_cohortes.png
├── notebooks/
│   └── analisis_comercial_inmobiliario.ipynb
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## ▶️ Cómo reproducirlo

```bash
git clone https://github.com/velascojeff040-lab/andes-capital-real-estate-tableau.git
cd andes-capital-real-estate-tableau
pip install -r requirements.txt
jupyter notebook notebooks/analisis_comercial_inmobiliario.ipynb
```

## 👤 Autor

**Jefferson Velasco** · [Perfil en Tableau Public](https://public.tableau.com/app/profile/jefferson.velasco)

## 📄 Licencia

Distribuido bajo licencia MIT. Ver [LICENSE](LICENSE).
