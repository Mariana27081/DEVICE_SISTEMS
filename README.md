# device_systems — API REST de Gestión de Usuarios

API REST construida con **FastAPI** para la gestión del recurso `users` dentro del sistema `device_systems`. Incluye validación de datos con Pydantic v2, parámetros de ruta y consulta, modelos de respuesta y cabeceras HTTP personalizadas.

---

## Estructura del proyecto

```
device_systems/
│── app/
│   │── main.py
│   │── schemas/
│   │   └── user_schema.py
│   └── routes/
│       └── user_routes.py
│── requirements.txt
└── README.md
```

---

## Instalación de dependencias

Clona el repositorio e instala las dependencias:

```bash
git clone https://github.com/tu-usuario/device_systems.git
cd device_systems
pip install -r requirements.txt
```

Contenido del `requirements.txt`:

```
fastapi
uvicorn
pydantic[email]
```

---

## Ejecución del servidor

```bash
uvicorn app.main:app --reload
```

La API quedará disponible en: [http://127.0.0.1:8000](http://127.0.0.1:8000)

Documentación interactiva (Swagger UI): [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

---

## Tabla de endpoints

| Método | Endpoint               | Descripción                          |
|--------|------------------------|--------------------------------------|
| GET    | `/users`               | Lista todos los usuarios             |
| GET    | `/users/{user_id}`     | Obtiene un usuario por su ID         |
| GET    | `/users?role=admin`    | Filtra usuarios por rol              |
| GET    | `/users?is_active=true`| Filtra usuarios por estado activo    |
| POST   | `/users`               | Registra un nuevo usuario            |

---

## Cabeceras HTTP personalizadas

Todos los endpoints retornan las siguientes cabeceras personalizadas:

```
X-App-Name: device_systems
X-API-Version: 1.0
```

---

## Reflexión sobre el uso de FastAPI para construir APIs REST

Desarrollar esta API con **FastAPI** me permitió entender de forma práctica cómo funciona un backend moderno. Desde el primer momento me llamó la atención la velocidad con la que se puede tener un servidor corriendo: sin configuraciones complejas, sin boilerplate innecesario, solo definir las rutas y listo.

La integración con **Pydantic v2** fue uno de los puntos más valiosos del taller. Definir esquemas con reglas de validación directamente en la clase hace que el código sea limpio y que los errores lleguen al cliente de forma clara y estructurada, sin tener que escribir validaciones manuales.

También me quedó clara la diferencia entre **Path Parameters** y **Query Parameters**: los primeros son ideales cuando se quiere identificar un recurso único (como `/users/{user_id}`), mientras que los segundos funcionan mejor para filtrar colecciones (como `?role=admin`). Saber cuándo usar cada uno mejora mucho el diseño de la API. Por último, el uso de **Response Models** me pareció una práctica fundamental para proteger los datos sensibles y controlar exactamente qué información expone cada endpoint.

---

## Video de sustentación

-