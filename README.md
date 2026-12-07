# data-analytics-practicas

Proyecto integrador **RetailPro** del curso de Data Analytics de Coderhouse.

RetailPro es una distribuidora de tecnología. La pregunta de negocio que guía el proyecto es **por qué bajó el ticket promedio si la cantidad de ventas se mantuvo, y qué categorías y regiones explican esa caída**. El proyecto recorre el ciclo completo de análisis: diseño y carga de una base en SQL Server, consultas de negocio, limpieza de datos con Power Query y un modelo en estrella con medidas DAX en Power BI.

## Datasets

El proyecto usa **dos fuentes de datos distintas**, así que los números de la parte SQL y de la parte Power BI no coinciden:

| Parte | Fuente | Contenido |
|---|---|---|
| SQL (módulos 3 a 5) | Base `Ventas_Tech_DB`, creada por `ventas_tech_db.sql` | 4 categorías, 5 clientes, 6 productos y 10 ventas de marzo 2024 |
| Power BI (módulos 6 y 8) | Excel `Pipeline_ETL_Dataset.xlsx`, provisto por el curso | 11 clientes de LATAM, 12 productos y 50 ventas entre enero 2023 y julio 2024, con duplicados y nulos para practicar limpieza |

## Herramientas

- **SQL Server** + **SSMS** — base de datos y consultas
- **Power BI Desktop** — modelado y visualización
- **Power Query (lenguaje M)** — limpieza y transformación de datos
- **DAX** — medidas y cálculos del modelo
- **GitHub** — control de versiones

## Estructura del repositorio

```
data-analytics-practicas/
├── ventas_tech_db.sql                  # Creación de la base, tablas, datos de ejemplo y validación
├── m4_consultas_negocio.sql            # Consultas de negocio
├── m5_consultas_joins.sql              # Consultas con JOINs y UNION ALL
├── Pipeline_ETL_Cicchitti_Pablo.pbix   # Limpieza de datos en Power Query
├── Cicchitti_Pablo_Checkpoint2.pbix    # Modelo en estrella y medidas DAX
└── README.md
```

### Scripts SQL

**`ventas_tech_db.sql`**
Crea la base `Ventas_Tech_DB` con 4 tablas (`categorias`, `clientes`, `productos`, `ventas`), carga datos de ejemplo y valida los conteos de registros. Se puede ejecutar varias veces: borra las tablas antes de crearlas.

**`m4_consultas_negocio.sql`**
4 consultas de negocio:
1. Resumen ejecutivo mensual
2. Ranking de productos por facturación
3. Clientes recurrentes
4. Productos por encima y por debajo del promedio (`WITH` + `CASE WHEN`)

**`m5_consultas_joins.sql`**
Consultas que combinan tablas:
1. Vista base de ventas (`INNER JOIN`)
2. Clientes sin ventas (`LEFT JOIN`)
3. Productos sin ventas (`LEFT JOIN`)
4. Consolidado por período (`UNION ALL`)

### Archivos Power BI

**`Pipeline_ETL_Cicchitti_Pablo.pbix`**
Limpieza del Excel con Power Query y lenguaje M: quita duplicados por ID, resuelve los nulos con un criterio justificado, asigna tipos de datos y combina ventas con productos. Los pasos están comentados en el Editor avanzado.

**`Cicchitti_Pablo_Checkpoint2.pbix`**
Modelo en estrella con 4 relaciones 1:N, tabla calendario `Dim_Fechas` y las medidas DAX en la tabla `_Medidas`.

## Cómo ejecutar los scripts SQL

**Requisitos:** SQL Server y SQL Server Management Studio (SSMS).

1. Abrí SSMS y conectate a tu instancia de SQL Server.
2. Abrí `ventas_tech_db.sql` y ejecutalo completo (`F5`). Crea la base, las tablas y los datos.
3. Revisá la validación al final del script: tiene que devolver **4, 5, 6 y 10 filas** (categorías, clientes, productos y ventas).
4. Abrí y ejecutá `m4_consultas_negocio.sql` y después `m5_consultas_joins.sql`. Los dos ya incluyen `USE Ventas_Tech_DB;`, así que no hace falta elegir la base a mano.

> **Orden importante:** `ventas_tech_db.sql` tiene que ejecutarse primero, porque los otros dos scripts consultan las tablas que crea.

## Cómo abrir los archivos Power BI

1. Abrí los archivos `.pbix` con **Power BI Desktop** (solo Windows).
2. Los `.pbix` leen el Excel `Pipeline_ETL_Dataset.xlsx` desde `C:\RetailPro\`. No se conectan a SQL Server.
3. Si guardaste el Excel en otra carpeta, cambiá la ruta en **Inicio → Transformar datos → Configuración de origen de datos**.

## Autor

**Pablo Cicchitti**
