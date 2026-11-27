
# Sistema de Gestión Municipal

### Plataforma web de gestión de encuestas e incidencias municipales

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## Sobre el proyecto

Sistema web desarrollado para facilitar la gestión de incidencias, encuestas y procesos administrativos dentro de una municipalidad.

La plataforma busca centralizar la información, mejorar la trazabilidad de las incidencias y facilitar la coordinación entre los distintos departamentos, responsables y cuadrillas de trabajo.

El sistema fue diseñado para adaptarse a diferentes municipalidades, sin depender de la identidad visual de una institución específica.

El proyecto fue desarrollado colaborativamente en el contexto académico de Ingeniería Civil Informática de la Universidad Autónoma de Chile.

## Capturas de la aplicación

Las siguientes imágenes corresponden a una ejecución local del sistema, utilizando datos ficticios generados para fines de demostración.

### Acceso y administración

El sistema cuenta con autenticación de usuarios y un panel administrativo que permite visualizar indicadores generales y acceder a los distintos módulos.

| Inicio de sesión | Panel administrativo |
|:---:|:---:|
| ![Inicio de sesión](docs/capturas/inicio-sesion.png) | ![Dashboard](docs/capturas/dashboard.png) |

### Gestión de usuarios

Administración de cuentas, búsqueda y filtrado de usuarios, asignación de roles y gestión de estados de acceso.

![Gestión de usuarios](docs/capturas/usuarios.png)

### Gestión de incidencias

Centralización de las incidencias registradas, permitiendo consultar su estado, prioridad, departamento responsable y cuadrilla asignada.

![Panel de incidencias](docs/capturas/incidencias.png)

### Registro y seguimiento de incidencias

El sistema permite registrar nuevas incidencias y consultar información asociada a su resolución, incluyendo datos del reporte, responsables, motivos de rechazo y evidencias adjuntas cuando corresponda.

| Creación de incidencias | Detalle de incidencia |
|:---:|:---:|
| ![Crear incidencia](docs/capturas/crear-incidencia.png) | ![Detalle de incidencia](docs/capturas/detalle-incidencia.png) |

### Coordinación de cuadrillas

La plataforma permite reasignar incidencias a las cuadrillas responsables de su atención.

![Reasignación de cuadrilla](docs/capturas/reasignar-cuadrilla.png)

### Interfaces según el rol

El sistema presenta interfaces diferenciadas para facilitar el acceso a las funcionalidades relacionadas con las responsabilidades de cada usuario.

| Panel territorial | Panel de departamento |
|:---:|:---:|
| ![Panel territorial](docs/capturas/panel-territorial.png) | ![Panel departamento](docs/capturas/panel-departamento.png) |

### Gestión de encuestas

Creación y administración de encuestas orientadas a recopilar información y apoyar la evaluación de los servicios municipales.

![Gestión de encuestas](docs/capturas/encuestas.png)

| Creación de encuestas | Detalle y respuestas |
|:---:|:---:|
| ![Crear encuesta](docs/capturas/crear-encuesta.png) | ![Detalle encuesta](docs/capturas/detalle-encuesta.png) |

> Todos los usuarios, incidencias, encuestas y registros visibles en las capturas corresponden a datos ficticios. No representan información de ciudadanos ni de trabajadores municipales reales.

## Funcionalidades principales

### Gestión de incidencias

- Registro, edición y clasificación de incidencias.
- Búsqueda y filtrado por estado, departamento y tipo de incidencia.
- Asignación y reasignación de incidencias a cuadrillas.
- Gestión de prioridades.
- Seguimiento de estados.
- Validación y rechazo de incidencias.
- Registro de motivos de rechazo.
- Registro de evidencias multimedia.
- Registro de coordenadas geográficas.
- Finalización de incidencias.

### Gestión de encuestas

- Creación y administración de encuestas.
- Gestión de preguntas base y preguntas personalizadas.
- Registro y consulta de respuestas.
- Asociación de encuestas a departamentos y tipos de incidencia.
- Activación y bloqueo de encuestas.

### Gestión administrativa

- Administración de usuarios.
- Gestión de roles y permisos.
- Administración de direcciones y departamentos municipales.
- Gestión de cuadrillas de trabajo.
- Administración de tipos de incidencia.
- Interfaces diferenciadas según el rol del usuario.
- Autenticación y recuperación de contraseñas.
- Panel administrativo con indicadores generales.

## Estados de las incidencias

El sistema contempla cinco estados que permiten identificar el avance y resultado de cada incidencia.

| Estado | Descripción |
|---|---|
| Pendiente | Incidencia registrada que se encuentra a la espera de atención. |
| En Progreso | Incidencia que está siendo gestionada. |
| Completada | Incidencia cuya atención ha sido completada. |
| Validada | Incidencia que ha sido revisada y aprobada. |
| Rechazada | Incidencia que ha sido rechazada, registrando el motivo correspondiente. |

La gestión de estados, prioridades y responsables permite mantener la trazabilidad de las incidencias durante su atención.

## Roles del sistema

| Rol | Responsabilidad general |
|---|---|
| Administrador | Administración general del sistema, usuarios y estructura organizacional. |
| Dirección | Supervisión de la gestión organizacional. |
| Departamento | Coordinación y revisión de incidencias asociadas a las operaciones municipales. |
| Territorial | Registro y gestión de incidencias y encuestas. |
| Jefe de Cuadrilla | Atención y seguimiento de las incidencias asignadas. |

## Tecnologías utilizadas

| Área | Tecnología |
|---|---|
| Backend | Django |
| Lenguaje | Python |
| Frontend | HTML, CSS y JavaScript |
| Framework CSS | Bootstrap |
| Base de datos | PostgreSQL |
| API REST | Django REST Framework |
| Gestión de variables de entorno | python-dotenv |
| Control de versiones | Git y GitHub |
| Metodología | Scrum |

## Arquitectura del proyecto

El sistema presenta una estructura modular basada en aplicaciones de Django, permitiendo separar las responsabilidades de las diferentes funcionalidades.

| Directorio | Responsabilidad |
|---|---|
| `encuestas/` | Configuración general del proyecto. |
| `core/` | Funcionalidades centrales y modelos de datos del sistema. |
| `encuestas_app/` | Gestión de encuestas. |
| `incidencias/` | Gestión y seguimiento de incidencias. |
| `organizacion/` | Gestión de la estructura organizacional. |
| `personas/` | Gestión de usuarios y funcionalidades asociadas a sus roles. |
| `registration/` | Autenticación y gestión de perfiles. |
| `territorial_app/` | Funcionalidades de gestión territorial. |
| `templates/` | Plantillas de las interfaces web. |
| `static/` | Recursos estáticos de la aplicación. |

## Mi participación en el proyecto

**Roles: Product Owner y desarrolladora.**

Participé en la gestión del producto y en el desarrollo colaborativo de la aplicación, manteniendo una visión integral de los módulos y flujos funcionales del sistema.

### Gestión del producto

- Participación en la definición y revisión de requerimientos.
- Gestión y priorización de funcionalidades.
- Seguimiento del desarrollo en relación con los objetivos del producto.
- Revisión de las funcionalidades implementadas por el equipo.
- Coordinación de las necesidades funcionales del sistema.

### Desarrollo de software

- Participación transversal en el desarrollo de la aplicación web.
- Revisión del código de los diferentes módulos.
- Análisis de los flujos funcionales del sistema.
- Revisión de la integración entre funcionalidades.

## Configuración del entorno

### Requisitos

- Python.
- PostgreSQL.
- Git.
- Entorno virtual de Python.
- Docker Desktop (opcional para ejecutar PostgreSQL mediante un contenedor).

### Instalación

1. Clonar el repositorio.

   ```bash
   git clone https://github.com/GEZCH/Incidencias-municipales.git
   ```

2. Acceder al directorio del proyecto.

   ```bash
   cd Incidencias-municipales
   ```

3. Crear un entorno virtual.

   ```bash
   python -m venv .venv
   ```

4. Activar el entorno virtual en Windows PowerShell.

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

5. Instalar las dependencias.

   ```bash
   pip install -r requirements.txt
   ```

6. Crear una base de datos en PostgreSQL.

7. Crear un archivo `.env` utilizando `.env.example` como referencia y configurar las variables de entorno correspondientes.

8. Aplicar las migraciones.

   ```bash
   python manage.py migrate
   ```

9. Crear un usuario administrador.

   ```bash
   python manage.py createsuperuser
   ```

10. Iniciar el servidor de desarrollo.

    ```bash
    python manage.py runserver
    ```

11. Acceder a la aplicación desde el navegador.

    ```text
    http://127.0.0.1:8000/
    ```

Por motivos de seguridad, las credenciales de conexión a la base de datos no se incluyen directamente en el código fuente.

## Verificación técnica

Durante la preparación de este repositorio para el portafolio profesional se realizaron las siguientes actividades:

### Configuración y mantenimiento

- Externalización de las credenciales de PostgreSQL.
- Incorporación de variables de entorno.
- Actualización de las dependencias del proyecto.
- Sustitución de contraseñas iniciales fijas por contraseñas aleatorias.
- Verificación de sintaxis de los archivos modificados.
- Comprobación de la configuración de Django mediante `python manage.py check`, sin incidencias detectadas.

### Ejecución local y revisión funcional

- Configuración de PostgreSQL 15 mediante Docker.
- Preparación de un entorno virtual con Python 3.13.
- Instalación de las dependencias.
- Ejecución exitosa de las migraciones.
- Conexión entre Django y PostgreSQL.
- Ejecución local de la aplicación.
- Generación e inserción de datos ficticios mediante Django ORM.
- Acceso a interfaces de distintos roles.
- Revisión visual de los módulos de incidencias, usuarios y encuestas.
- Documentación visual de las funcionalidades mediante capturas de pantalla.

### Datos de demostración

Para la documentación visual se preparó un entorno local con información ficticia, incluyendo:

- Usuarios con distintos roles.
- Direcciones y departamentos municipales.
- Cuadrillas de trabajo.
- 30 incidencias con diferentes estados y prioridades.
- 5 encuestas con preguntas y respuestas de ejemplo.

Estas comprobaciones no constituyen una certificación de seguridad ni una validación funcional completa del sistema.

## Metodología de trabajo

El proyecto fue desarrollado colaborativamente mediante el marco de trabajo Scrum, organizando las actividades de desarrollo en Sprints y utilizando Git y GitHub para el control de versiones.

## Sobre este repositorio

Este repositorio corresponde a una copia de un proyecto universitario desarrollado en equipo, compartida con fines académicos y de portafolio profesional.

Las contribuciones individuales descritas corresponden a mi participación en el proyecto.

La aplicación fue ejecutada localmente para documentar sus funcionalidades. No se presenta como un servicio municipal actualmente desplegado en producción.

## Equipo de desarrollo

- Giuliana Zúñiga.
- Bernardo Arenas.
- Samuel Aburto.
- Lorenzo Cotta.
- Jorge Páez.

Se reconoce la participación y contribución de todos los integrantes en el desarrollo del proyecto original.


