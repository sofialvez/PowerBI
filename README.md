# Práctica — Conectividad y Transformación de Datos en Power BI

## Preparación del set de ventas para el análisis

### 1. Objetivo

El objetivo de esta práctica fue importar un archivo de ventas proveniente de un sistema legacy y realizar un proceso de limpieza y transformación utilizando **Power BI y Power Query**.

El archivo original contenía información de clientes y transacciones en una misma estructura, además de nombres de columnas poco descriptivos, diferentes tipos de datos, valores nulos, registros duplicados y valores inconsistentes.

El objetivo final fue obtener tres tablas organizadas y preparadas para el análisis:

* **Clientes:** información relacionada con cada cliente.
* **Ventas:** información correspondiente a las operaciones realizadas.
* **Productos:** información correspondiente a los productos.

---

## 2. Fuente de datos

La fuente utilizada fue el archivo:

`Ventas_export_legacy.xlsx`

El archivo contiene información relacionada con clientes, productos y operaciones de venta.

La estructura original estaba compuesta por **20 columnas y 949 filas**, incluyendo registros vacíos y duplicados.

---

## 3. Transformaciones realizadas

Las transformaciones se realizaron en Power Query siguiendo un orden lógico para asegurar la calidad de los datos antes de utilizarlos en el modelo.

### 3.1 Eliminación de filas completamente vacías

Se identificaron y eliminaron **4 filas completamente vacías**.

Esta transformación evita conservar registros sin información que podrían afectar la cantidad de filas del dataset y generar problemas durante el análisis.

---

### 3.2 Eliminación de duplicados

Se identificaron **48 filas duplicadas exactas**, correspondientes a **45 operaciones (`COD_OP`) repetidas**.

Para evitar contar dos veces una misma operación, se utilizó `COD_OP` como identificador de la transacción y se eliminaron los registros duplicados.

De esta manera, cada operación queda representada una sola vez en la tabla de ventas.

---

### 3.3 Renombrado de columnas

Los nombres técnicos originales fueron reemplazados por nombres descriptivos y fáciles de interpretar.

| Nombre original | Nombre utilizado       |
| --------------- | ---------------------- |
| `COD_OP`        | `codigo_operacion`     |
| `COD_CLI`       | `codigo_cliente`       |
| `NOM_CLI`       | `nombre_cliente`       |
| `MAIL_CLI`      | `email_cliente`        |
| `TEL_CLI`       | `telefono_cliente`     |
| `CIU_CLI`       | `ciudad_cliente`       |
| `PROV_CLI`      | `provincia_cliente`    |
| `SEG_CLI`       | `segmento_cliente`     |
| `FLG_ACT`       | `cliente_activo`       |
| `F_ALTA_CLI`    | `fechaalta_cliente`   |
| `F_VTA`         | `fecha_venta`          |
| `COD_PROD`      | `codigo_producto`      |
| `DESC_PROD`     | `descripcion_producto` |
| `RUBRO_PROD`    | `rubro_producto`       |
| `CANT`          | `cantidad`             |
| `PU_VTA`        | `precio_unitario`      |
| `DTO_PCT`       | `descuento_porcentaje` |
| `TOT_VTA`       | `total_venta`          |
| `COD_MON`       | `codigo_moneda`        |
| `CANAL_VTA`     | `canal_venta`          |

El cambio facilita la lectura y mantenimiento del modelo, evitando depender de nombres técnicos provenientes del sistema legacy.

---

## 4. Corrección de tipos de datos

Se revisaron los tipos de datos de todas las columnas para que fueran coherentes con el contenido y con el uso posterior en Power BI.

| Columna                | Tipo seleccionado | Justificación                                               |
| ---------------------- | ----------------- | ----------------------------------------------------------- |
| `codigo_operacion`     | Text              | Identifica la operación y no requiere cálculos matemáticos. |
| `codigo_cliente`       | Text              | Es un identificador, no una magnitud.                       |
| `nombre_cliente`       | Text              | Contiene nombres.                                           |
| `email_cliente`        | Text              | Contiene direcciones de correo.                             |
| `telefono_cliente`     | Text              | Los teléfonos deben conservarse como texto.                 |
| `ciudad_cliente`       | Text              | Contiene nombres de ciudades.                               |
| `provincia_cliente`    | Text              | Contiene nombres de provincias.                             |
| `segmento_cliente`     | Text              | Representa categorías.                                      |
| `cliente_activo`       | Text              | Contiene información de estado.                             |
| `fecha_alta_cliente`   | Date              | Permite realizar análisis temporales.                       |
| `fecha_venta`          | Date              | Permite analizar las ventas por período.                    |
| `codigo_producto`      | Whole Number      | Identifica numéricamente al producto.                       |
| `descripcion_producto` | Text              | Contiene la descripción del producto.                       |
| `rubro_producto`       | Text              | Representa categorías de productos.                         |
| `cantidad`             | Whole Number      | Representa unidades vendidas.                               |
| `precio_unitario`      | Decimal Number    | Puede contener valores con decimales.                       |
| `descuento_porcentaje` | Decimal Number    | Representa un porcentaje utilizado en cálculos.             |
| `total_venta`          | Decimal Number    | Representa importes monetarios.                             |
| `codigo_moneda`        | Text              | Identifica la moneda utilizada.                             |
| `canal_venta`          | Text              | Representa categorías como ONLINE o SUCURSAL.               |

En particular, las fechas fueron convertidas desde su formato original para que Power BI pueda utilizarlas correctamente en filtros, agrupaciones y análisis temporales.

---

## 5. Tratamiento de valores nulos

Durante la revisión del archivo se encontraron diferentes cantidades de valores faltantes:

* `email_cliente`: **95 valores nulos**
* `telefono_cliente`: **166 valores nulos**
* `descuento_porcentaje`: **50 valores nulos**
* `total_venta`: **46 valores nulos**

No todos los valores nulos fueron tratados de la misma manera, ya que la decisión depende del significado de cada campo.

### Email y teléfono

Los valores faltantes de `email_cliente` y `telefono_cliente` se mantienen como información no disponible, reemplazándolos por un valor descriptivo como:

`Sin informar`

No se inventaron datos para completar estos campos.

### Descuento

Los valores nulos de `descuento_porcentaje` se interpretaron como ausencia de descuento y se reemplazaron por **0**, ya que esto permite realizar correctamente los cálculos relacionados con el importe de la venta.

### Total de venta

Los valores faltantes de `total_venta` no se reemplazaron directamente por cero.

Cuando fue posible determinar el importe a partir de la cantidad, precio unitario y descuento, se utilizó el cálculo:

`cantidad × precio_unitario × (1 - descuento)`

De esta forma se evita considerar como una venta de importe cero una operación cuyo valor simplemente no había sido informado en el archivo original.

---

## 6. Normalización del canal de venta

Se detectaron inconsistencias en los valores de `CANAL_VTA`.

Por ejemplo, el mismo canal podía aparecer escrito como:

* `ONLINE`
* `online`
* `Sucursal`
* `SUCURSAL`
* `Telefonico`
* `TELEFONICO`

Para solucionar esta inconsistencia se normalizó el formato utilizando mayúsculas.

Los valores quedan representados de forma uniforme, por ejemplo:

* `ONLINE`
* `SUCURSAL`
* `TELEFONICO`

Esto evita que Power BI interprete una misma categoría como diferentes valores durante los análisis y visualizaciones.

---

## 7. Separación entre clientes y ventas

El archivo original mezclaba información descriptiva de los clientes con información correspondiente a las transacciones.

Para mejorar la estructura del modelo se separó la información en dos tablas.

### Tabla `Clientes`

Contiene información propia de cada cliente:

* `codigo_cliente`
* `nombre_cliente`
* `email_cliente`
* `telefono_cliente`
* `ciudad_cliente`
* `provincia_cliente`
* `segmento_cliente`
* `cliente_activo`
* `fecha_alta_cliente`

Se utilizó `codigo_cliente` como identificador del cliente y se eliminaron duplicados para obtener una única fila por cliente.

### Tabla `Productos`

Contiene información propia de cada cliente:

* `codigo_producto`
* `descripcion_producto`
* `rubro_producto`
* `precio_unitario`

Se utilizó `codigo_producto` como identificador del producto y se eliminaron duplicados para obtener una única fila por producto.

### Tabla `Ventas`

Contiene la información correspondiente a cada operación:

* `codigo_operacion`
* `codigo_cliente`
* `fecha_venta`
* `cantidad`
* `precio_unitario`
* `descuento_porcentaje`
* `total_venta`
* `codigo_moneda`
* `canal_venta`

Las columna `codigo_cliente` y `codigo_producto` funcionan como vínculo entre las tablas.

La relación conceptual queda de la siguiente manera:

`Clientes (1) → (N) Ventas (N) ← (1) productos `

Esto significa que un cliente puede realizar varias operaciones, asi como un producto puede tener varias ventas, mientras que cada operación corresponde a un único cliente / producto.

---

## 8. Orden de las transformaciones

Las transformaciones se realizaron siguiendo este flujo:

1. Importación del archivo Excel.
2. Revisión de la estructura y los datos.
3. Eliminación de filas completamente vacías.
4. Eliminación de registros duplicados.
5. Renombrado de columnas.
6. Corrección de tipos de datos.
7. Tratamiento de valores nulos.
8. Normalización de los valores de canal de venta.
9. Corrección de los valores faltantes de `total_venta`.
10. Separación de la información de clientes y transacciones.
11. Eliminación de duplicados en la tabla de clientes.
12. Preparación de las tablas finales para el modelo de Power BI.

Este orden permite realizar primero las tareas generales de limpieza y posteriormente las transformaciones necesarias para estructurar el modelo.

---

## 9. Resultado final

Luego de las transformaciones, los datos quedan preparados para ser utilizados en Power BI.

El resultado está compuesto por:

### `Clientes`

Tabla con información única y descriptiva de cada cliente.

### `Productos`

Tabla con información única y descriptiva de cada producto.

### `Ventas`

Tabla con las operaciones comerciales, cantidades, importes, fechas y canales de venta.

La separación permite evitar la repetición innecesaria de información de los clientes en cada transacción y facilita la construcción posterior del modelo y de las visualizaciones.

---

## 10. Conclusión

El proceso permitió transformar un archivo exportado desde un sistema legacy en un conjunto de datos más limpio, consistente y preparado para el análisis.

Las principales mejoras fueron la eliminación de registros vacíos y duplicados, la utilización de nombres descriptivos, la corrección de tipos de datos, el tratamiento de valores faltantes, la normalización de categorías y la separación de clientes y transacciones.

De esta manera, los datos quedan preparados para las siguientes etapas del proyecto en Power BI: **modelado, creación de relaciones, medidas y visualizaciones**.
