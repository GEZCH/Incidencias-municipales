# Sistema de Gestión Municipal

### Plataforma web de gestión de encuestas e incidencias municipales

Sistema web desarrollado para facilitar la gestión de incidencias, encuestas y procesos administrativos dentro de una municipalidad.

La plataforma busca centralizar la información, mejorar la trazabilidad de las incidencias y facilitar la coordinación entre los distintos departamentos, responsables y cuadrillas de trabajo.

El sistema fue diseñado para adaptarse a diferentes municipalidades, sin depender de la identidad visual de una institución específica.

## Funcionalidades principales

### Gestión de incidencias

- Registro, edición y clasificación de incidencias.

- Asignación y reasignación de incidencias a cuadrillas.

- Seguimiento de estados.

- Validación y rechazo de incidencias.

- Registro de evidencias.

- Finalización de incidencias.

### Gestión de encuestas

- Creación y administración de encuestas.

- Gestión de preguntas.

- Registro de respuestas.

- Administración de tipos de encuestas.

### Gestión administrativa

- Administración de usuarios.

- Gestión de roles y permisos.

- Administración de direcciones y departamentos municipales.

- Gestión de cuadrillas de trabajo.

- Interfaces diferenciadas según el rol del usuario.

- Autenticación y recuperación de contraseñas.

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

| `core/` | Funcionalidades centrales y administración de usuarios. |

| `encuestas\_app/` | Gestión de encuestas. |

| `incidencias/` | Gestión y seguimiento de incidencias. |

| `organizacion/` | Gestión de la estructura organizacional. |

| `personas/` | Gestión de usuarios y funcionalidades asociadas a sus roles. |

| `registration/` | Autenticación y gestión de perfiles. |

| `territorial\_app/` | Funcionalidades de gestión territorial. |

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

### Instalación

1. Clonar el repositorio.

2. Crear un entorno virtual mediante `python -m venv .venv`.

3. Activar el entorno virtual.

4. Instalar las dependencias mediante `pip install -r requirements.txt`.

5. Crear una base de datos en PostgreSQL.

6. Crear un archivo `.env` utilizando `.env.example` como referencia.

7. Configurar las variables de entorno correspondientes.

8. Ejecutar `python manage.py migrate`.

9. Crear un usuario administrador mediante `python manage.py createsuperuser`.

10. Iniciar el servidor mediante `python manage.py runserver`.

Por motivos de seguridad, las credenciales de conexión a la base de datos no se incluyen directamente en el código fuente.

## Verificación técnica

Durante la preparación de este repositorio para el portafolio profesional se realizaron las siguientes actividades:

- Externalización de las credenciales de PostgreSQL.

- Incorporación de variables de entorno.

- Actualización de las dependencias del proyecto.

- Sustitución de contraseñas iniciales fijas por contraseñas aleatorias.

- Verificación de sintaxis de los archivos modificados.

- Comprobación de la configuración de Django mediante `python manage.py check`, sin incidencias detectadas.

Estas comprobaciones no constituyen una certificación de seguridad ni una validación funcional completa del sistema.

## Metodología de trabajo

El proyecto fue desarrollado colaborativamente mediante el marco de trabajo Scrum, organizando las actividades de desarrollo en Sprints y utilizando Git y GitHub para el control de versiones.

## Sobre este repositorio

Este repositorio corresponde a una copia de un proyecto universitario desarrollado en equipo, compartida con fines académicos y de portafolio profesional.

Las contribuciones individuales descritas corresponden a mi participación en el proyecto.

## Equipo de desarrollo

- Giuliana Zúñiga.

- Bernardo Arenas.

- Samuel Aburto.

- Lorenzo Cotta.

- Jorge Páez.

Se reconoce la participación y contribución de todos los integrantes en el desarrollo del proyecto original.


