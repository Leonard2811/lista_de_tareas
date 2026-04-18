# Lista de Tareas - Django App

Una aplicación web simple para gestionar una lista de tareas, construida con Django.

## 📋 Descripción

Esta aplicación permite crear, visualizar y gestionar tareas personales. Incluye un modelo básico de tarea con título, descripción y fechas de creación y actualización.

## 🚀 Características

- ✅ Lista de tareas con título y descripción
- 📅 Fechas de creación y actualización automáticas
- 🎨 Interfaz web simple y responsiva
- 🔧 Fácil de extender con nuevas funcionalidades

## 🛠️ Tecnologías Utilizadas

- **Backend**: Django 6.0.3
- **Base de Datos**: SQLite3
- **Frontend**: HTML5, CSS (estilos básicos)
- **Python**: 3.13.7

## 📦 Instalación

### Prerrequisitos

- Python 3.8 o superior
- Git (opcional, para clonar el repositorio)

### Pasos de Instalación

1. **Clona el repositorio** (si aplica):
   ```bash
   git clone <url-del-repositorio>
   cd tasks_list
   ```

2. **Crea un entorno virtual**:
   ```bash
   python -m venv .venv
   ```

3. **Activa el entorno virtual**:
   - En Windows:
     ```bash
     .venv\Scripts\activate
     ```
   - En macOS/Linux:
     ```bash
     source .venv/bin/activate
     ```

4. **Instala las dependencias**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Ejecuta las migraciones**:
   ```bash
   python manage.py migrate
   ```

6. **Crea un superusuario** (opcional, para acceder al admin):
   ```bash
   python manage.py createsuperuser
   ```

## ▶️ Uso

### Ejecutar el servidor de desarrollo

```bash
python manage.py runserver
```

Accede a la aplicación en: `http://127.0.0.1:8000/`

### Acceder al panel de administración

Si creaste un superusuario, ve a: `http://127.0.0.1:8000/admin/`

## 📁 Estructura del Proyecto

```
tasks_list/
├── base_project/          # Configuración principal de Django
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py        # Configuración de la aplicación
│   ├── urls.py            # URLs principales
│   └── wsgi.py
├── tasks/                 # App de tareas
│   ├── __init__.py
│   ├── admin.py           # Registro en admin
│   ├── apps.py
│   ├── models.py          # Modelo Task
│   ├── tests.py           # Tests (vacío por ahora)
│   ├── urls.py            # URLs de la app
│   └── views.py           # Vista TaskListView
├── templates/
│   └── tasks/
│       ├── _base.html     # Plantilla base
│       └── tasks_list.html # Plantilla de lista de tareas
├── db.sqlite3             # Base de datos SQLite
├── manage.py              # Script de gestión de Django
├── requirements.txt       # Dependencias Python
└── README.md              # Este archivo
```

## 🔧 Configuración

### Variables de Entorno

La aplicación usa configuración básica de Django. Para producción, considera:

- Cambiar `DEBUG = False`
- Configurar `ALLOWED_HOSTS`
- Usar una base de datos más robusta (PostgreSQL, MySQL)
- Configurar variables de entorno para secrets

### Modelo Task

```python
class Task(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

## 🧪 Tests

Para ejecutar los tests:

```bash
python manage.py test
```

*Nota: Actualmente no hay tests implementados.*

## 🤝 Contribución

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 📞 Contacto

Si tienes preguntas o sugerencias, por favor abre un issue en el repositorio.

---

*Desarrollado con ❤️ usando Django*</content>
<parameter name="filePath">c:\Users\Leonardo\Desktop\tasks_list\README.md