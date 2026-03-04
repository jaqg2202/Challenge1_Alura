# 🏪 Challenge Alura Store - Análisis de Datos con Python

## 📋 Descripción del Proyecto

Este proyecto es parte del Challenge de Data Science de Alura Latam. El objetivo es ayudar al Sr. Juan, propietario de la cadena **Alura Store**, a tomar una decisión informada sobre qué tienda de su cadena debería vender para iniciar un nuevo emprendimiento.

A través del análisis de datos de ventas, rendimiento y reseñas de las 4 tiendas de Alura Store, se identificó la tienda menos eficiente y se proporcionó una recomendación basada en datos.

## 🎯 Objetivos del Análisis

El análisis se enfocó en evaluar las siguientes métricas clave:

1. **Ingresos Totales**: Facturación por cada tienda
2. **Ventas por Categoría**: Productos más vendidos por categoría
3. **Calificación Promedio**: Satisfacción de clientes
4. **Productos Destacados**: Productos más y menos vendidos
5. **Costos de Envío**: Análisis de gastos de envío promedio
6. **Análisis Comparativo**: Evaluación multidimensional de todas las tiendas

## 🛠️ Tecnologías Utilizadas

- **Python 3.x**
- **Pandas**: Manipulación y análisis de datos
- **Matplotlib**: Visualización de datos
- **Jupyter Notebook**: Entorno de desarrollo interactivo

## 📦 Instalación y Requisitos

### Requisitos Previos

Asegúrate de tener instalado Python 3.7 o superior en tu sistema.

### Instalación de Dependencias

```bash
# Instalar las bibliotecas necesarias
pip install pandas matplotlib jupyter
```

O utilizando el archivo requirements.txt (si existe):

```bash
pip install -r requirements.txt
```

## 🚀 Cómo Ejecutar el Proyecto

### Opción 1: Usando Jupyter Notebook

1. Clona o descarga este repositorio
2. Navega al directorio del proyecto
3. Ejecuta Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Abre el archivo `AluraStoreLatam.ipynb`
5. Ejecuta las celdas secuencialmente desde el menú: `Cell > Run All`

### Opción 2: Usando Google Colab

1. Sube el archivo `AluraStoreLatam.ipynb` a Google Drive
2. Ábrelo con Google Colab
3. Ejecuta todas las celdas

## 📂 Estructura del Proyecto

```
challenge1-data-science-latam-main/
│
├── AluraStoreLatam.ipynb       # Notebook principal con el análisis
├── README.md                   # Este archivo
│
└── base-de-datos-challenge1-latam/
    ├── tienda_1 .csv           # Datos de la Tienda 1
    ├── tienda_2.csv            # Datos de la Tienda 2
    ├── tienda_3.csv            # Datos de la Tienda 3
    └── tienda_4.csv            # Datos de la Tienda 4
```

## 📊 Estructura de los Datos

Cada archivo CSV de las tiendas contiene las siguientes columnas:

- `Producto`: Nombre del producto vendido
- `Categoría del Producto`: Categoría a la que pertenece el producto
- `Precio`: Precio de venta del producto
- `Costo de envío`: Costo de envío asociado
- `Fecha de Compra`: Fecha de la transacción
- `Vendedor`: Nombre del vendedor
- `Lugar de Compra`: Ciudad donde se realizó la compra
- `Calificación`: Valoración del cliente (1-5 estrellas)
- `Método de pago`: Forma de pago utilizada
- `Cantidad de cuotas`: Número de cuotas del pago
- `lat`: Latitud de la ubicación de compra
- `lon`: Longitud de la ubicación de compra

## 📈 Análisis Realizados

### 1. Análisis de Facturación
Cálculo de ingresos totales por tienda mediante la suma de todos los precios de venta.

### 2. Ventas por Categoría
Evaluación de las categorías de productos más populares en cada tienda.

### 3. Calificación Promedio
Análisis de la satisfacción del cliente basado en las calificaciones promedio por tienda.

### 4. Productos Más y Menos Vendidos
Identificación de los productos estrella y aquellos con menor rotación.

### 5. Costo de Envío Promedio
Evaluación de los gastos promedio en envío para cada tienda.

### 6. Dashboard Comparativo
Visualización integral con múltiples gráficos incluyendo:
- Gráfico de radar multidimensional
- Análisis de correlación entre métricas
- Distribución de calificaciones
- Comparación visual de todas las métricas clave

## 🎨 Visualizaciones Incluidas

El proyecto incluye más de 10 visualizaciones diferentes:

- ✅ Gráficos de Barras (múltiples)
- ✅ Gráficos Circulares (Pie Charts)
- ✅ Gráficos de Dispersión (Scatter)
- ✅ Gráficos de Radar (Spider/Polar)
- ✅ Box Plots
- ✅ Gráficos de Barras Horizontales
- ✅ Gráficos de Barras Agrupadas
- ✅ Gráficos de Barras Apiladas

## 🏆 Resultados y Recomendación

### Conclusión Principal

**📍 Recomendación: Vender la TIENDA 4**

#### Factores Clave:

1. **Menor calificación promedio** entre todas las tiendas
2. **Score general más bajo** en el análisis multidimensional
3. **Menor satisfacción del cliente**, lo que puede afectar la reputación de la marca
4. Las otras tiendas (1, 2 y 3) presentan mejor rendimiento y mayor potencial de crecimiento

#### Beneficios de esta Decisión:

- Mantener las tiendas con mejor rendimiento
- Conservar una base de clientes más satisfecha
- Reducir riesgo de impacto negativo en la marca
- Obtener capital para reinvertir en las tiendas restantes

Para más detalles, consulta la sección "7. Informe Final y Recomendación" en el notebook.

## 👤 Autor

**Josean** - Challenge Alura Store Data Science

## 📝 Notas Adicionales

- Los datos utilizados son proporcionados por Alura Latam como parte del Challenge
- Este proyecto es con fines educativos
- Las URLs de los datasets apuntan al repositorio oficial de Alura

## 🔗 Referencias

- [Alura Latam](https://www.aluracursos.com/)
- [Documentación de Pandas](https://pandas.pydata.org/docs/)
- [Documentación de Matplotlib](https://matplotlib.org/stable/contents.html)

## 📄 Licencia

Este proyecto es parte del programa educativo de Alura Latam.

---

**Desarrollado como parte del Challenge de Data Science - Alura Latam 2024**
