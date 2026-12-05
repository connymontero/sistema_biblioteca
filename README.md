# Sistema de Gestión de Biblioteca

Aplicación web para administrar el catálogo de una biblioteca: libros, editoriales y géneros, con inicio de sesión y paneles de administración.

Proyecto en equipo desarrollado en la carrera de Ingeniería en Informática (INACAP).

<!-- Agrega aquí una captura del panel de libros:
![Panel de libros](docs/panel-libros.png) -->

## Funcionalidades

- Inicio y cierre de sesión con el sistema de autenticación de Django; todas las vistas internas están protegidas con `@login_required`.
- Paneles CRUD (crear, listar, editar y eliminar) para **libros**, **editoriales** y **géneros**, con formularios en ventanas modales.
- Validaciones en el modelo: precio mayor a 0, stock entre 0 y 100, año de publicación entre 1900 y el año actual.
- Relaciones entre tablas protegidas (`on_delete=PROTECT`): no se puede borrar una editorial o un género que tenga libros asociados.
- API REST de autenticación (`POST /api/login/`) con Django REST Framework que devuelve un token.

## Tecnologías

| Capa | Herramientas |
| --- | --- |
| Backend | Python, Django, Django REST Framework |
| Base de datos | MySQL / MariaDB (PyMySQL) |
| Frontend | HTML, Bootstrap 5, JavaScript |

## Cómo ejecutarlo

Requisitos: Python 3.12 o superior y un servidor MySQL o MariaDB local.

```bash
git clone https://github.com/connymontero/sistema_biblioteca.git
cd sistema_biblioteca
python -m venv venv
source venv/bin/activate        # En Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Crea la base de datos `bd_biblioteca` en MySQL (usuario y contraseña se configuran en `config/settings.py`), y luego:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Abre http://127.0.0.1:8000/ e inicia sesión con el usuario que creaste.

## Estructura

```
config/            Configuración del proyecto, plantillas base y archivos estáticos
biblioteca_app/    Modelos, formularios, vistas, URLs y plantillas de cada panel
```

## Lo que aprendí

- Modelar datos relacionales con claves foráneas y validadores en Django.
- Organizar plantillas reutilizables (encabezado, pie, modales) con herencia de plantillas.
- Exponer un endpoint REST con autenticación por token.

## Equipo

Proyecto desarrollado en equipo por:

- Constanza Montero · [GitHub](https://github.com/connymontero) · [LinkedIn](https://www.linkedin.com/in/constanza-alejandra-montero-flores-5157942ba)
- Luis Contreras
