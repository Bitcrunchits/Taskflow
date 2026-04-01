# Guía Scrum y Jira para TaskFlow (Paso a Paso)

Este documento explica, desde cero, cómo dividir el macro-proyecto en "pedazos pequeños" manejables para un equipo de 5 personas que recién empiezan a utilizar prácticas ágiles (Scrum) y herramientas profesionales (Jira).

---

## 1. Diccionario Rápido de Scrum/Jira
Para no perdernos, Jira usa términos en inglés. Así es como se estructuran las cosas, desde lo más grande a lo más pequeño:

1.  **Epic (Épica):** Un grupo enorme de trabajo, demasiado grande para hacerse en un solo tirón (Ej: "Módulo de Tareas Base", "Módulo de Inteligencia de Negocio").
2.  **User Story (Historia de Usuario):** Una funcionalidad vista desde los ojos del usuario. Empieza siempre con *"Como [Rol], Quiero [Acción] Para [Beneficio]"*. (Ej: *"Como miembro del equipo, quiero dejar comentarios en tareas para hablar con mis compañeros"*).
3.  **Task / Sub-Task (Tarea Técnica):** Las acciones específicas que hará un desarrollador para que la "User Story" se vuelva realidad. (Ej: *"Crear esquema Mongoose"*, *"Crear controlador de la API"*, *"Maquetar botón de comentarios en React"*).
4.  **Sprint:** Es un "bloque de tiempo" fijo, normalmente de 2 semanas, donde el equipo se encierra a trabajar SOLO en las historias y tareas que decidieron meter en el **Sprint Backlog**.

---

## 2. Product Backlog (La Canasta Completa)
Todo lo que TaskFlow va a tener tiene que estar en el "Product Backlog" de Jira. 

### Épica A: Estructura Inicial e Infraestructura (Sólida)
- **Historia 1:** Como Desarrollador, quiero poder levantar mi base de datos con un clic.
   - *Task Backend:* Escribir `docker-compose.yaml` (Postgres, Mongo, MySQL).
   - *Task Backend:* Iniciar servidor NestJS y Swagger (Docs).
   - *Task Frontend:* Iniciar plantilla Vite/React.

### Épica B: Autenticación y Proyectos (CRUD Postgres)
- **Historia 2:** Como un Usuario, quiero poder iniciar sesión en el sistema.
   - *Task Backend:* Modelo Postgres de User y lógica en JWT.
   - *Task Frontend:* Pantalla de Login, enrutador protegido.
- **Historia 3:** Como Administrador, quiero crear proyectos.
   - *Task Backend:* ABM de Proyectos (Endpoints `GET` y `POST`).
   - *Task Frontend:* Formulario de Nuevo Proyecto y Listado.

### Épica C: Tablero de Tareas y Dependencias (Postgres)
- **Historia 4:** Como Miembro, quiero crear y mover tareas.
   - *Task Frontend:* Componente Kanban / Lista de Tareas.
   - *Task Backend:* Endpoints asociando tareas a Usuarios y Proyecto.
- **Historia 5:** Como Administrador, quiero establecer si una tarea bloquea a otra (Dependencias).
   - *Task Backend:* Tabla puente `task_dependencies`, lógica de error si se borra en uso.

### Épica D: Trazabilidad y Comentarios (El Mongo)
- **Historia 6:** Como Usuario, quiero agregar comentarios a tickets y marcajes de Tiempo (Play/Stop).
   - *Task Backend:* Modelo `Comments` y `TimeLog` en Mongoose. Endpoint `POST /tasks/:id/comments`.
   - *Task Frontend:* UI de Modal con muro de charla inter-ticket y botón de cronómetro.

### Épica E: Analíticas en Tiempo Real (CQRS MySQL)
- **Historia 7:** Como Gerente, quiero ver qué usuario laburó más horas y qué tareas cerró.
   - *Task Backend:* Desarrollar Event Listeners con `@nestjs/event-emitter` que empujen el dato a MySQL. Tablas Dashboard.
   - *Task Frontend:* UI de Dashboard con Gráficos Rápidos.

---

## 3. ¿Cómo dividen el trabajo (Team de 5 personas)?
Al inicio del **Sprint 1 (Duración: 2 semanas)**, van a hacer la "Sprint Planning Meeting". En Jira arrastran historias desde el Product Backlog hacia el Sprint Backlog.

**Asignaciones Recomendadas para empezar a "gatear":**
*   **Persona 1 (El "Capataz / DevOps"):** Se dedica el Sprint 1 a que el `docker-compose` funcione en la PC de todos. Nadie más toca infraestructura.
*   **Personas 2 y 3 (Backend):** La Persona 2 arranca con la autenticación (JWT/Postgres). La Persona 3 arranca publicando la documentación en Swagger vacía (rutas) de lo que va a ser Proyectos, y se ponen con los modelos TypORM/Prisma de una.
*   **Personas 4 y 5 (Frontend):** Preparan la estructura de Carpetas en React, eligen paleta de colores corporativos e instalan componentes base (Modal, Inputs, Grillas de Kanban vacías).

### La Regla de Oro del Junior
1. Las tareas en Jira **NO PUEDEN** ser eternas. Si una tarea dice *"Hacer el backend de tareas"*, ese ticket está mal redactado. Una tarea debe demorar máximo 1 a 2 días.
2. Cada mañana hagan la **"Daily" de 15 minutos.** ¿Qué hice ayer? ¿Qué voy a hacer hoy? ¿Me traba algo? (Ej: "Ayer me llevaban 4 horas entender el Token, hoy saco el endpoint POST Login. No hay trabas.")
