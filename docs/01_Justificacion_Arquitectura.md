# TaskFlow - Justificación Arquitectónica de Persistencia Políglota

## 1. Introducción
El objetivo de este documento es justificar, de manera formal e ingenieril, la adopción de un modelo de persistencia múltiple (Políglota) compuesto por tres motores de bases de datos diferentes (PostgreSQL, MongoDB y MySQL). Esta decisión no parte de la arbitrariedad, sino de aplicar de manera rigurosa principios de **Arquitectura Limpia (Clean Architecture)** y **Segregación de Responsabilidades en Comandos y Consultas (CQRS)**.

## 2. Abstracción y Desacoplamiento (Clean Architecture)
Para asegurar que el sistema sea testeable y escalable, el corazón del sistema (Dominio / Casos de Uso) será agnóstico a la tecnología de base de datos.
Usando **NestJS**, implementaremos el patrón **Repositorio** (Puertos y Adaptadores). Los servicios del negocio interactuarán con interfaces genéricas en lugar de hacerlo directamente con ORMs (como TypeORM o Mongoose), permitiendo aislar completamente las peculiaridades de cada uno de los tres motores elegidos.

## 3. Asignación de Responsabilidades por Motor

### 3.1. PostgreSQL: Núcleo Transaccional (OLTP)
Las operaciones "Core" de nuestro dominio exigen una fortísima **Integridad Referencial y Cumplimiento de propiedades ACID**:
*   *Gestión de Usuarios, Roles, Proyectos y Tareas.*
*   *Gestión de Dependencias (grafos de tareas).*
En tareas donde una dependencia estricta bloquea la eliminación o modificación de otros registros, las llaves foráneas y *constraints* en cascada de PostgreSQL son la herramienta idónea e insustituible para evitar estados corruptos en la aplicación.

### 3.2. MongoDB: Auditoría y Alta Concurrencia (Tipología de Eventos)
Nuestra aplicación incluye un módulo de **Time-Tracking** (eventos de Inicio y Parada de tiempo por desarrollador) y un módulo de Comentarios.
*   Utilizar PostgreSQL para registrar el ciclo de vida de cada *Play* y *Stop* de un desarrollador causaría bloqueos concurrentes graves (Row/Table locks) e inflaría innecesariamente la base de datos central.
*   **MongoDB**, al ser documental y flexible, nos provee la capacidad masiva de inserciones *append-only* ultra rápidas. Guardar "estructuras sin forma a priori" en altísimos volúmenes permite asimilar una trazabilidad exhaustiva con excelente rendimiento (Event Sourcing parcial).

### 3.3. MySQL: Almacén Analítico (OLAP) y Event-Driven Architecture
Contamos con tableros métricos y dashboards gerenciales críticos para la visualización del producto.
*   Interrogar masivamente a la base operativa PostgreSQL con consultas de reporte complejas (cláusulas `GROUP BY`, agregaciones semanales) degradaría severamente el tiempo de respuesta para los usuarios que operan día a día con el sistema.
*   Implementaremos **MySQL** como una capa de lectura analítica segregada (inspiración en **CQRS**).
*   El puente será **Arquitectura Orientada a Eventos (EDA)**: Mediante `event-emitters`, cada transacción finalizada exitosamente en Postgres o Mongo emitirá eventos asíncronos en segundo plano que consolidarán y compactarán datos de resumen (desnormalizados) dentro de MySQL, dejando la inteligencia de visualización lista e instantánea.

## 4. Conclusión
La conjunción de estas tres herramientas permite orquestar un MVP de altísimo rigor técnico: integridad relacional intacta en el origen (PostgreSQL), rendimiento abrumador en registros masivos y flexibles de auditoría (MongoDB) y disponibilidad analítica de alta velocidad desvinculada del tráfico transaccional (MySQL). Todos los servicios se desplegarán mediante recintos orquestados en contenedores (`Docker Compose`) para estandarizar el entono del equipo de desarrollo de principio a fin.
