# 🏦 Proyecto Big Data – Análisis de Pacientes, MongoDB y GitHub
## 📘 Descripción General

El proyecto simula un caso real del sector Salud, desde la creación y depuración de datos de pacientes, hasta su almacenamiento en una base de datos NoSQL y visualización analítica, aplicando buenas prácticas de versionamiento con GitHub e integración continua con Jenkins.

El proyecto está orientado al Centro Médico Bienestar 2026 y busca conocer el comportamiento de los pacientes, los servicios médicos que utilizan y los montos registrados según su distrito de procedencia.

## 🎯 Objetivo General

Desarrollar un flujo de procesamiento de datos que permita generar, limpiar, almacenar, consultar y visualizar información de pacientes, utilizando herramientas de Python, MongoDB y tecnologías de versionamiento e integración continua.

## 🛠️ Tecnologías Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- MongoDB
- MongoDB Atlas
- Visual Studio Code
- Git y GitHub
- Jenkins
- Jupyter Notebook

## 🗂️ Estructura del Proyecto

```bash
SaludDigital_2026/
│
├── data/
│   ├── pacientes.csv
│   └── base.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── reports/
│
├── ci/
│
├── git/
│
├── scripts/
│   ├── 1_Crear_Carpetas.ipynb
│   ├── 2_Crear_Estructura.ipynb
│   ├── 3_Generar_Data_Pacientes.ipynb
│   ├── 4_Proceso_ETL.ipynb
│   ├── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│
├── main.py
├── README.md
└── .gitignore
```

## ⚙️ Desarrollo del Proyecto

### Fase 1: Creación de Carpetas

Se desarrolla la estructura de directorios del proyecto utilizando Python y la librería pathlib, aplicando el método 3 de creación de carpetas.

### Fase 2: Creación de la Estructura

Se genera el archivo `base.csv`, estableciendo las columnas que conformarán los registros de pacientes.

### Fase 3: Generación de Datos

Se generan 100 000 registros simulados de pacientes mediante Pandas y NumPy, incorporando valores nulos, valores NA y registros duplicados para su posterior procesamiento.

### Fase 4: Proceso ETL

Se realiza la extracción, transformación y carga de los datos mediante Pandas.

Las actividades incluyen:

- Identificación y eliminación de registros duplicados.
- Tratamiento de valores nulos y NA.
- Conversión de tipos de datos.
- Formateo de fechas.
- Validación de los registros.

El resultado se almacena en `database/pacientes_clean.csv`.

### Fase 5: Almacenamiento en MongoDB

Se realiza la conexión con MongoDB local y MongoDB Atlas.

Se crea la base de datos `SaludDigital_2026` y la colección `pacientes`, donde se almacenan los registros previamente limpiados.

Se aplica un procedimiento de sobrescritura para evitar acumular registros anteriores al realizar una nueva carga.

También se realizan consultas para recuperar y verificar la información almacenada.

### Fase 6: Visualización de Datos

Se utiliza Pandas, Matplotlib y Seaborn para generar los siguientes resultados:

1. **Gráfico de barras:** número de pacientes atendidos por servicio.
2. **Gráfico circular:** distribución de pacientes por sexo.
3. **Histograma:** distribución de edades de los pacientes.
4. **Reporte tabular:** promedio de montos por distrito.

Se realiza la interpretación de los resultados obtenidos para identificar patrones, diferencias y características de la población atendida.

## 📊 Interpretación de Resultados

Las visualizaciones permiten analizar diferentes características de los registros de pacientes:

- **Servicios médicos:** identificar cuáles presentan mayor y menor cantidad de pacientes atendidos.
- **Distribución por sexo:** conocer la proporción de pacientes según su sexo.
- **Distribución de edades:** identificar los rangos etarios con mayor concentración de pacientes.
- **Montos por distrito:** comparar los promedios registrados según el distrito de procedencia.

Estos resultados permiten comprender el comportamiento de los datos y obtener información útil para apoyar la toma de decisiones del centro médico.

## 📝 Conclusiones

1. Se desarrolló un flujo de procesamiento de datos que comprende la generación, limpieza, almacenamiento y visualización de información de pacientes.

2. El proceso ETL permitió organizar y depurar los registros, tratando valores faltantes, duplicados y formatos de datos.

3. La integración con MongoDB permitió almacenar y consultar los registros limpios mediante una base de datos NoSQL.

4. Las visualizaciones permitieron identificar la distribución de pacientes por servicio, sexo y edad, así como comparar los promedios de montos por distrito.

5. El proyecto permitió aplicar herramientas de Big Data y análisis de información para transformar registros en resultados visuales y tabulares que pueden apoyar la toma de decisiones.

## ▶️ Instalación y Ejecución

### 1. Crear entorno virtual

```bash
python -m venv venv
```

### 2. Activar entorno virtual

```bash
venv\Scripts\activate
```

### 3. Instalar dependencias

```bash
pip install pandas numpy matplotlib seaborn pymongo jupyter nbformat nbconvert
```

### 4. Ejecutar los notebooks

Abrir la carpeta `scripts` y ejecutar los notebooks respetando el siguiente orden:

1. `1_Crear_Carpetas.ipynb`
2. `2_Crear_Estructura.ipynb`
3. `3_Generar_Data_Pacientes.ipynb`
4. `4_Proceso_ETL.ipynb`
5. `5_Loading_MongoDB.ipynb`
6. `6_Reportes.ipynb`

### 5. Ejecución automática

El proyecto incluye `main.py` como orquestador opcional para ejecutar las fases automáticamente.

Desde la raíz del proyecto:

```bash
python main.py
```

**Nota:** MongoDB debe estar disponible y las credenciales de Atlas deben configurarse mediante una variable de entorno cuando corresponda.

## 👨‍🏫 Autor

```bash
Proyecto desarrollado aplicando conceptos de Big Data, VS Code, Python, MongoDB, GitHub y Jenkins.

PORTAL BACON JHEFERSON DANIEL

Universidad Nacional de Cajamarca

Fecha: 14.12.2026
```