# Mercado Analytics

**Plataforma de análisis de productos y oportunidades comerciales en Mercado Libre Chile.**

Mercado Analytics es un proyecto desarrollado en Python cuyo objetivo es recopilar, organizar y analizar información de productos publicados en Mercado Libre Chile.

La plataforma busca proporcionar herramientas para explorar categorías, comparar precios, identificar productos relevantes y estudiar tendencias de mercado mediante dashboards interactivos.

El proyecto contempla una arquitectura modular y contenerizada, utilizando Docker y PostgreSQL desde el inicio, con capacidad de ejecución local y preparada para un futuro despliegue en Internet.

> **Estado:** En desarrollo.

## 1. Arquitectura general

```mermaid
flowchart TD
    A["API Mercado Libre"] --> B["Backend Python"]
    B --> C["Extracción y procesamiento"]
    C --> D["SQLAlchemy / ORM"]
    D --> E[("PostgreSQL")]
    E --> F["Capa de análisis"]
    F --> G["Dashboard Streamlit"]
    G --> H["Visualizaciones Plotly"]
    G --> I["Exportación Excel"]

    subgraph Docker["Docker Compose"]
        B
        C
        D
        E
        F
        G
        H
        I
    end
```

### Componentes principales

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Integración | Mercado Libre API | Obtención de información de productos y categorías. |
| Backend | Python | Autenticación, consultas y procesamiento. |
| Procesamiento | Pandas | Limpieza, transformación y análisis de datos. |
| ORM | SQLAlchemy | Interacción entre Python y PostgreSQL. |
| Migraciones | Alembic | Control de versiones del esquema de base de datos. |
| Base de datos | PostgreSQL | Almacenamiento relacional e histórico. |
| Dashboard | Streamlit | Interfaz web de análisis. |
| Visualización | Plotly | Gráficos y visualizaciones interactivas. |
| Contenedores | Docker | Aislamiento y ejecución de servicios. |
| Orquestación | Docker Compose | Administración de servicios y dependencias. |

## 2. Módulos funcionales

### Extracción de datos
- Integración con la API de Mercado Libre.
- Autenticación mediante OAuth 2.0.
- Consulta de productos y categorías.
- Control de errores y límites de solicitudes.

### Procesamiento de datos
- Normalización y validación.
- Clasificación por categorías.
- Identificación de registros duplicados.
- Cálculo de indicadores y métricas.

### Almacenamiento
PostgreSQL centralizará la información recopilada y permitirá conservar registros históricos.

Entidades principales:
- Products.
- Categories.
- Product Snapshots.
- Collection Runs.

SQLAlchemy gestionará la interacción con la base de datos y Alembic permitirá administrar cambios en su estructura.

### Dashboard de análisis
Interfaz web desarrollada con Streamlit y Plotly.

Secciones previstas:
- Resumen general y KPIs.
- Catálogo y búsqueda de productos.
- Rankings por categoría.
- Comparación de categorías.
- Evolución histórica y tendencias.
- Identificación de oportunidades comerciales.
- Exportación de reportes.

## 3. Estructura del proyecto

```text
mercado-analytics/
│
├── app/
│   ├── main.py
│   ├── config/
│   ├── database/
│   ├── services/
│   └── dashboard/
│
├── migrations/
├── docker/
├── exports/
│
├── .env.example
├── .gitignore
├── Dockerfile
├── compose.yaml
├── alembic.ini
├── requirements.txt
└── README.md
```

La estructura podrá ampliarse a medida que se incorporen nuevos módulos y funcionalidades.

## 4. Infraestructura y contenedorización

El proyecto utiliza Docker para ejecutar y aislar sus principales servicios.

Docker Compose permitirá administrar conjuntamente:

- **Aplicación:** ejecución del backend y dashboard.
- **PostgreSQL:** almacenamiento persistente.
- **Red interna:** comunicación entre servicios.
- **Volúmenes:** conservación de información de la base de datos.

La configuración permitirá reproducir el entorno de desarrollo y facilitar su posterior despliegue.

## 5. Tecnologías

- Python
- Streamlit
- Pandas
- Plotly
- PostgreSQL
- SQLAlchemy
- Alembic
- Docker
- Docker Compose
- Git y GitHub

## 6. Ejecución local

### Requisitos

- Docker Desktop.
- Git.
- Credenciales de una aplicación registrada en Mercado Libre Developers.

### Instalación

Clonar el repositorio:

```bash
git clone https://github.com/USUARIO/mercado-analytics.git
cd mercado-analytics
```

Crear el archivo de variables de entorno a partir del ejemplo:

```bash
cp .env.example .env
```

Configurar las variables necesarias en `.env`.

Construir e iniciar los servicios:

```bash
docker compose up -d --build
```

Consultar los servicios:

```bash
docker compose ps
```

Acceder al dashboard:

```text
http://localhost:8501
```

Detener los servicios:

```bash
docker compose down
```

Para detener los servicios sin eliminar los datos persistidos, no utilizar la opción `-v`.

## 7. Persistencia y gestión de datos

PostgreSQL será utilizado desde el inicio para centralizar los datos de la aplicación.

Se contempla:
- Persistencia mediante volúmenes Docker.
- Modelado relacional.
- Registro histórico de información.
- Migraciones controladas mediante Alembic.
- Separación entre modelos, repositorios y lógica de negocio.

## 8. Seguridad

- Gestión de credenciales mediante variables de entorno.
- Exclusión de archivos `.env` del repositorio.
- Protección de Access Tokens, Refresh Tokens y Client Secrets.
- Configuración de usuarios y permisos de PostgreSQL.
- Uso de redes internas para la comunicación entre contenedores.

## 9. Hoja de ruta

- [ ] Validación de la aplicación en Mercado Libre Developers.
- [ ] Implementación de OAuth 2.0 y renovación de tokens.
- [ ] Integración con los endpoints disponibles.
- [ ] Configuración de PostgreSQL y Docker Compose.
- [ ] Modelado de entidades y migraciones con Alembic.
- [ ] Desarrollo del módulo de extracción.
- [ ] Implementación del almacenamiento histórico.
- [ ] Desarrollo del dashboard en Streamlit.
- [ ] Incorporación de KPIs, rankings y visualizaciones.
- [ ] Análisis comparativo y tendencias.
- [ ] Automatización de recopilación de datos.
- [ ] Exportación de reportes.
- [ ] Preparación para despliegue en Internet.

## 10. Proyección

Mercado Analytics busca evolucionar hacia una plataforma de inteligencia comercial que permita explorar información de productos, analizar indicadores y estudiar oportunidades de mercado.

La arquitectura modular y contenerizada permitirá ampliar sus capacidades, incorporar nuevas fuentes de información y preparar una futura implementación accesible desde Internet.

---

**Proyecto personal de desarrollo de software y análisis de datos.**
