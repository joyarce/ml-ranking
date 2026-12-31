# Mercado Analytics

**Plataforma de análisis de productos y oportunidades comerciales en Mercado Libre Chile.**

Mercado Analytics es un proyecto desarrollado en Python cuyo objetivo es recopilar, organizar y analizar información de productos publicados en Mercado Libre Chile, proporcionando herramientas para explorar categorías, comparar precios, identificar productos relevantes y estudiar tendencias de mercado.

La plataforma contempla inicialmente una ejecución local, mediante una interfaz web interactiva, con una arquitectura preparada para una futura publicación en Internet.

> **Estado del proyecto:** En desarrollo.

---

## 1. Objetivos del proyecto

- Recopilar información de productos mediante la API oficial de Mercado Libre.
- Organizar y centralizar los datos obtenidos por categoría.
- Construir rankings de productos según los indicadores disponibles.
- Analizar precios, disponibilidad y evolución de productos.
- Conservar registros históricos para realizar comparaciones temporales.
- Visualizar información mediante dashboards interactivos.
- Facilitar la exportación de resultados y reportes a Excel.

## 2. Arquitectura general

El proyecto utiliza una arquitectura modular que separa la obtención de datos, el procesamiento, el almacenamiento y la visualización.

```mermaid
flowchart TD
    A["API de Mercado Libre"] --> B["Extracción de datos - Python"]
    B --> C["Procesamiento y validación"]
    C --> D["Base de datos - SQLite"]
    D --> E["Capa de análisis"]
    E --> F["Dashboard - Streamlit"]
    F --> G["Visualizaciones - Plotly"]
    F --> H["Exportación a Excel"]

    D -.-> I["PostgreSQL - Futuro"]
    F -.-> J["Publicación web - Futuro"]
```

### Componentes principales

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Integración | Mercado Libre API | Obtener información de productos y categorías. |
| Backend | Python | Gestionar consultas, autenticación y procesamiento. |
| Procesamiento | Pandas | Limpiar, transformar y analizar información. |
| Base de datos | SQLite | Almacenar productos y registros históricos. |
| Interfaz web | Streamlit | Presentar información mediante dashboards. |
| Visualización | Plotly | Construir gráficos interactivos. |
| Exportación | Pandas / OpenPyXL | Generar reportes en Excel. |

## 3. Módulos funcionales

### 3.1. Extracción de datos

Responsable de establecer la comunicación con la API de Mercado Libre.

Funciones previstas:
- Autenticación mediante OAuth 2.0.
- Consulta de categorías y productos.
- Recuperación de información disponible.
- Control de errores y respuestas de la API.
- Gestión de límites de solicitudes.

### 3.2. Procesamiento de datos

Encargado de transformar la información recopilada en datos estructurados y utilizables.

Funciones previstas:
- Normalización de registros.
- Validación de campos.
- Identificación de productos duplicados.
- Clasificación por categorías.
- Cálculo de indicadores y métricas.

### 3.3. Almacenamiento

Utiliza una base de datos relacional para conservar la información recopilada.

Entidades principales previstas:

- **Products:** información e identificación de productos.
- **Categories:** clasificación y jerarquía de categorías.
- **Product Snapshots:** registros históricos de precios, disponibilidad y otros indicadores.
- **Collection Runs:** historial de procesos de recopilación.

El almacenamiento histórico permitirá analizar variaciones y comparar información entre diferentes períodos.

### 3.4. Dashboard de análisis

Interfaz web destinada a explorar y visualizar la información recopilada.

Secciones funcionales previstas:

| Sección | Descripción |
|---|---|
| Resumen general | Indicadores principales del mercado. |
| Productos | Catálogo, búsqueda y filtros. |
| Rankings | Clasificación de productos por categoría. |
| Categorías | Comparación de indicadores entre categorías. |
| Tendencias | Evolución histórica de precios y otros indicadores. |
| Oportunidades | Identificación de productos y nichos de interés. |
| Exportaciones | Generación de reportes descargables. |

## 4. Estructura del proyecto

La organización propuesta del repositorio es la siguiente:

```text
mercado-analytics/
│
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
├── config/
│   └── settings.py
│
├── database/
│   ├── connection.py
│   ├── models.py
│   └── repositories.py
│
├── services/
│   ├── mercadolibre_api.py
│   ├── authentication.py
│   ├── product_collector.py
│   └── analytics.py
│
├── dashboard/
│   ├── overview.py
│   ├── products.py
│   ├── rankings.py
│   ├── categories.py
│   └── trends.py
│
├── data/
│
└── exports/
```

*Nota: esta estructura representa la organización objetivo y podrá ajustarse durante el desarrollo.*

## 5. Categorías de análisis

Inicialmente, el proyecto contempla las siguientes categorías de interés:

- Computación y tecnología.
- Herramientas.
- Belleza y cuidado personal.
- Mascotas.
- Tiempo libre.
- Ropa y accesorios.
- Electrónica.

La clasificación definitiva dependerá de la estructura de categorías disponible en Mercado Libre Chile.

## 6. Tecnologías

- **Python:** lenguaje principal del proyecto.
- **Streamlit:** desarrollo de la interfaz web.
- **Pandas:** manipulación y análisis de datos.
- **Plotly:** visualizaciones interactivas.
- **SQLite:** almacenamiento local.
- **PostgreSQL:** alternativa de almacenamiento para una futura implementación en producción.
- **FastAPI:** posible incorporación para separar los servicios backend de la interfaz.
- **Git y GitHub:** control de versiones y documentación.

## 7. Hoja de ruta

- [ ] Configuración y validación de la aplicación en Mercado Libre Developers.
- [ ] Implementación de autenticación OAuth 2.0.
- [ ] Integración con los endpoints disponibles de Mercado Libre.
- [ ] Desarrollo del módulo de extracción de productos.
- [ ] Implementación de la base de datos SQLite.
- [ ] Registro y conservación de información histórica.
- [ ] Desarrollo del dashboard en Streamlit.
- [ ] Incorporación de gráficos, KPIs y filtros interactivos.
- [ ] Análisis comparativo de categorías y tendencias.
- [ ] Automatización de procesos de recopilación.
- [ ] Exportación de reportes a Excel.
- [ ] Preparación para despliegue web y PostgreSQL.

## 8. Ejecución local

La aplicación está proyectada para ejecutarse localmente mediante Streamlit.

### Requisitos

- Python 3.10 o superior.
- pip.
- Credenciales de una aplicación registrada en Mercado Libre Developers.

### Instalación

Clonar el repositorio:

```bash
git clone https://github.com/USUARIO/mercado-analytics.git
cd mercado-analytics
```

Instalar dependencias:

```bash
pip install -r requirements.txt
```

Configurar las variables de entorno utilizando el archivo `.env.example` como referencia.

Finalmente, ejecutar:

```bash
streamlit run app.py
```

La aplicación estará disponible localmente en:

```text
http://localhost:8501
```

*Los comandos de ejecución y dependencias se completarán conforme se implementen los módulos correspondientes.*

## 9. Seguridad y consideraciones

- Las credenciales y tokens de Mercado Libre deben almacenarse mediante variables de entorno.
- Los archivos `.env` no deben incluirse en el repositorio.
- Las consultas deben respetar las condiciones y límites de uso de la API.
- Los indicadores deben distinguir entre datos proporcionados por la API y métricas calculadas por la aplicación.
- La disponibilidad de información dependerá de los recursos y permisos autorizados por Mercado Libre.

## 10. Proyección

Mercado Analytics busca evolucionar desde una herramienta local de recopilación de información hacia una plataforma de análisis comercial, incorporando almacenamiento histórico, automatización y visualizaciones interactivas.

Su arquitectura modular permitirá incorporar nuevas fuentes de información, ampliar las capacidades analíticas y preparar una futura implementación multiusuario accesible desde Internet.

---

**Proyecto personal de análisis de datos y desarrollo de software.**
