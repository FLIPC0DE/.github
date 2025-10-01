# PRODUCT BACKLOG
## Plataforma de Cursos Python Universitaria

---

## INFORMACIÓN DEL PROYECTO

**Equipo de Desarrollo:** 4 desarrolladores  
**Fecha de Inicio:** 30 de septiembre, 2025  
**Fecha de Finalización:** 27 de diciembre, 2025  
**Duración Total:** 12 semanas (89 días)  
**Metodología:** Scrum con sprints de 2 semanas  
**Arquitectura:** Por capas (Frontend → Backend → Capa de Datos → Base de Datos)

---

## STACK TECNOLÓGICO

### Frontend
- **React (18.3.1)** - Librería para construir interfaces de usuario interactivas
- **Tailwind CSS (3.4.17)** - Framework de estilos para diseño responsivo y moderno
- **Pyodide (0.28.3)** - Ejecutar Python directamente en el navegador sin servidor
- **Monaco Editor (4.6.0)** - Editor de código profesional (mismo de VS Code)

### Backend
- **Node.js (20.19.5 LTS) + Express (5.X)** - Servidor y creación de API REST
- **Socket.io (4.X)** - Comunicación en tiempo real para el playground
- **JWT (jsonwebtoken)** - Tokens seguros para autenticación y autorización
- **Multer (2.0.1)** - Manejo de carga de archivos
- **OAuth (0.12.2)** - 

### Base de Datos
- **PostgreSQL (15)** - Base de datos relacional robusta
- **Prisma** - ORM moderno para Node.js que facilita las consultas

### Servicios Externos
- **Cloudinary** - Almacenamiento en la nube de imágenes y videos (evita guardarlos en BD)
- **YouTube API** - Integración de videos externos para tópicos
- **Nodemailer** - Envío de correos (notificaciones, recuperación de contraseña)

### DevOps y Herramientas
- **Git + GitHub** - Control de versiones del código
- **GitHub Projects** - Tablero Kanban para gestión de tareas
- **Docker** - Contenerización para ambientes de desarrollo consistentes
- **GitHub Actions** - CI/CD para pruebas y deployment automático
- **Jest (30.0) + React Testing Library** - Testing unitario y de integración
- **Eslint (7.32.0)** -


---

## ÉPICAS Y USER STORIES

### ÉPICA 1: Gestión de Usuarios y Autenticación
**Duración estimada:** 1.5 semanas  
**Prioridad:** Alta

| ID | User Story | Estimación | Prioridad |
|----|------------|------------|-----------|
| US-001 | Como usuario nuevo, quiero registrarme en la plataforma indicando si soy estudiante o docente para acceder al sistema | 8h | Alta |
| US-002 | Como usuario registrado, quiero iniciar sesión con email y contraseña para acceder a mi cuenta | 4h | Alta |
| US-003 | Como usuario, quiero cerrar sesión de forma segura para proteger mi cuenta | 2h | Alta |
| US-004 | Como usuario, quiero recuperar mi contraseña mediante correo electrónico en caso de olvidarla | 6h | Media |
| US-005 | Como sistema, debo asignar roles (estudiante, docente editor, docente administrador) según las acciones del usuario | 8h | Alta |
| US-006 | Como usuario, quiero ver y editar mi perfil con información personal y académica | 6h | Media |
| US-007 | Como sistema, debo validar permisos de acceso según el rol del usuario en cada sección | 8h | Alta |

**Total Épica 1:** 42 horas (1.05 semanas con 4 desarrolladores)

---

### ÉPICA 2: Gestión de Cursos
**Duración estimada:** 2 semanas  
**Prioridad:** Alta

| ID | User Story | Estimación | Prioridad |
|----|------------|------------|-----------|
| US-008 | Como docente, quiero crear un nuevo curso especificando nombre, descripción y fechas para convertirme en administrador del curso | 12h | Alta |
| US-009 | Como docente administrador, quiero editar la información básica del curso en cualquier momento | 6h | Media |
| US-010 | Como docente administrador, quiero configurar fechas de inicio y fin del curso para delimitar el período académico | 4h | Alta |
| US-011 | Como docente administrador, quiero invitar a otros docentes mediante email para que sean editores del curso | 8h | Alta |
| US-012 | Como docente editor, quiero aceptar invitaciones de cursos para colaborar en la creación de contenido | 6h | Media |
| US-013 | Como docente, quiero copiar un curso existente para una nueva gestión y modificar solo lo necesario | 16h | Alta |
| US-014 | Como estudiante, quiero ver la lista de cursos disponibles para inscribirme | 6h | Alta |
| US-015 | Como estudiante, quiero inscribirme a un curso activo para acceder a su contenido | 8h | Alta |
| US-016 | Como estudiante, quiero ver mis cursos inscritos en un dashboard personalizado | 8h | Media |
| US-017 | Como docente, quiero ver todos mis cursos (creados y colaborados) organizados en un dashboard | 8h | Media |
| US-018 | Como docente administrador, quiero eliminar o archivar un curso cuando ya no sea necesario | 4h | Baja |

**Total Épica 2:** 86 horas (2.15 semanas con 4 desarrolladores)

---

### ÉPICA 3: Estructura de Contenidos y Tópicos
**Duración estimada:** 3 semanas  
**Prioridad:** Alta

| ID | User Story | Estimación | Prioridad |
|----|------------|------------|-----------|
| US-019 | Como docente editor/admin, quiero crear contenidos (módulos) dentro del curso para organizar los tópicos | 8h | Alta |
| US-020 | Como docente, quiero crear tópicos de tipo "Texto e Imagen" para explicar conceptos con apoyo visual | 8h | Alta |
| US-021 | Como docente, quiero crear tópicos de tipo "Texto y Video" para incluir explicaciones multimedia | 8h | Alta |
| US-022 | Como docente, quiero crear tópicos de tipo "Texto y Slides" para presentaciones estructuradas | 10h | Alta |
| US-023 | Como docente, quiero crear tópicos de tipo "Texto y Audio" para explicaciones en formato podcast | 8h | Media |
| US-024 | Como docente, quiero crear tópicos combinados (Slides + Audio, Slides + Video, Video + Imagen) | 12h | Media |
| US-025 | Como docente, quiero configurar fechas de inicio y fin para cada tópico para controlar la disponibilidad | 6h | Alta |
| US-026 | Como docente, quiero establecer prerrequisitos entre tópicos para sugerir un orden de aprendizaje | 12h | Media |
| US-027 | Como docente, quiero reordenar tópicos mediante arrastrar y soltar para cambiar la secuencia | 8h | Media |
| US-028 | Como docente, quiero eliminar o archivar tópicos obsoletos | 4h | Baja |
| US-029 | Como sistema, debo integrar Cloudinary para subir y almacenar imágenes sin guardarlas en la BD | 12h | Alta |
| US-030 | Como sistema, debo integrar Cloudinary para subir y almacenar videos sin guardarlas en la BD | 12h | Alta |
| US-031 | Como sistema, debo permitir integrar videos de YouTube mediante URL | 6h | Media |
| US-032 | Como estudiante, quiero visualizar tópicos disponibles respetando fechas y prerrequisitos | 8h | Alta |
| US-033 | Como estudiante, quiero marcar tópicos como completados para llevar mi progreso | 6h | Alta |

**Total Épica 3:** 128 horas (3.2 semanas con 4 desarrolladores)

---

### ÉPICA 4: Playground Interactivo de Python
**Duración estimada:** 2.5 semanas  
**Prioridad:** Crítica

| ID | User Story | Estimación | Prioridad |
|----|------------|------------|-----------|
| US-034 | Como sistema, debo integrar Pyodide para ejecutar código Python en el navegador sin servidor | 16h | Crítica |
| US-035 | Como estudiante, quiero un editor de código Python con resaltado de sintaxis en el playground | 12h | Alta |
| US-036 | Como estudiante, quiero ejecutar mi código Python y ver la salida en tiempo real | 12h | Crítica |
| US-037 | Como estudiante, quiero ver errores de sintaxis y ejecución de forma clara cuando mi código falle | 8h | Alta |
| US-038 | Como docente, quiero crear tópicos de tipo "Texto y Playground" con ejercicios de código | 10h | Alta |
| US-039 | Como docente, quiero crear tópicos de tipo "Video y Playground" para tutoriales interactivos | 10h | Alta |
| US-040 | Como docente, quiero crear tópicos de tipo "Imagen y Playground" para diagramas con código | 8h | Media |
| US-041 | Como docente, quiero crear tópicos de tipo "Slides y Playground" para presentaciones interactivas | 10h | Media |
| US-042 | Como docente, quiero crear tópicos de tipo "Audio y Playground" para explicaciones con práctica | 8h | Media |
| US-043 | Como estudiante, quiero que mi código se guarde automáticamente mientras trabajo | 8h | Alta |
| US-044 | Como docente, quiero precargar código de ejemplo en el playground para guiar al estudiante | 6h | Media |
| US-045 | Como estudiante, quiero reiniciar el playground a su estado inicial cuando lo necesite | 3h | Baja |

**Total Épica 4:** 111 horas (2.78 semanas con 4 desarrolladores)

---

### ÉPICA 5: Sistema de Checkpoints
**Duración estimada:** 2.5 semanas  
**Prioridad:** Alta

| ID | User Story | Estimación | Prioridad |
|----|------------|------------|-----------|
| US-046 | Como docente, quiero crear checkpoints de tipo "Diagnóstico" para evaluar conocimientos sin calificación | 12h | Alta |
| US-047 | Como docente, quiero crear checkpoints de tipo "Evaluativo" con calificación para medir el rendimiento | 12h | Alta |
| US-048 | Como docente, quiero configurar fechas de inicio y fin para realizar los checkpoints | 4h | Alta |
| US-049 | Como docente, quiero agregar preguntas vacías donde el estudiante responda libremente | 8h | Alta |
| US-050 | Como docente, quiero agregar preguntas con contenido guiado con pasos específicos a seguir | 10h | Alta |
| US-051 | Como docente, quiero agregar preguntas con playground para que resuelvan problemas con código | 12h | Alta |
| US-052 | Como docente, quiero definir respuestas esperadas para cada pregunta del checkpoint | 8h | Alta |
| US-053 | Como docente, quiero seleccionar qué tópicos incluir como prerrequisitos del checkpoint | 6h | Media |
| US-054 | Como sistema, debo implementar el sistema de semáforo (verde/amarillo/rojo) para diagnósticos | 10h | Alta |
| US-055 | Como sistema, debo calificar automáticamente checkpoints evaluativos comparando con respuestas esperadas | 16h | Alta |
| US-056 | Como estudiante, quiero ver feedback visual inmediato al completar un checkpoint | 8h | Media |
| US-057 | Como estudiante, quiero ver mi resultado en checkpoints evaluativos con la calificación obtenida | 6h | Alta |
| US-058 | Como docente, quiero ver resultados agregados de checkpoints de todos mis estudiantes | 10h | Media |

**Total Épica 5:** 122 horas (3.05 semanas con 4 desarrolladores)

---

### ÉPICA 6: Sistema de Recolección de Datos (Analytics)
**Duración estimada:** 2 semanas  
**Prioridad:** Media

| ID | User Story | Estimación | Prioridad |
|----|------------|------------|-----------|
| US-059 | Como sistema, debo registrar el tiempo que cada estudiante permanece en cada tópico | 12h | Alta |
| US-060 | Como sistema, debo contar cuántas veces el estudiante falla en ejercicios y checkpoints | 8h | Alta |
| US-061 | Como sistema, debo registrar en qué específicamente falló el estudiante (tipo de error) | 10h | Alta |
| US-062 | Como sistema, debo detectar si el código fue pegado o escrito analizando eventos del teclado | 20h | Media |
| US-063 | Como sistema, debo almacenar eventos de teclado (keydown, keyup, intervalos) para análisis | 12h | Media |
| US-064 | Como sistema, debo registrar timestamps de cada interacción del estudiante | 6h | Media |
| US-065 | Como docente, quiero ver un dashboard con métricas de tiempo por tópico de mis estudiantes | 12h | Media |
| US-066 | Como docente, quiero ver estadísticas de intentos fallidos por estudiante | 10h | Media |
| US-067 | Como docente, quiero identificar tópicos con más dificultad según errores comunes | 12h | Baja |
| US-068 | Como docente, quiero exportar datos de analytics en formato CSV para análisis externo | 8h | Baja |

**Total Épica 6:** 110 horas (2.75 semanas con 4 desarrolladores)

---

### ÉPICA 7: Experiencia del Estudiante
**Duración estimada:** 1.5 semanas  
**Prioridad:** Alta

| ID | User Story | Estimación | Prioridad |
|----|------------|------------|-----------|
| US-069 | Como estudiante, quiero ver mi progreso del curso en un mapa visual estilo Duolingo | 16h | Alta |
| US-070 | Como estudiante, quiero navegar libremente entre tópicos disponibles sin restricciones obligatorias | 6h | Alta |
| US-071 | Como estudiante, quiero ver indicadores visuales de tópicos completados, en progreso y bloqueados | 8h | Alta |
| US-072 | Como estudiante, quiero recibir notificaciones de fechas límite de tópicos y checkpoints | 10h | Media |
| US-073 | Como estudiante, quiero ver mi historial completo de actividad en el curso | 10h | Media |
| US-074 | Como estudiante, quiero recibir feedback visual inmediato al completar checkpoints (semáforo/calificación) | 8h | Alta |
| US-075 | Como estudiante, quiero ver mis estadísticas personales (tiempo invertido, tópicos completados, etc.) | 10h | Baja |
| US-076 | Como estudiante, quiero una interfaz responsive que funcione en móvil, tablet y desktop | 12h | Alta |

**Total Épica 7:** 80 horas (2 semanas con 4 desarrolladores)

---

### ÉPICA 8: Infraestructura y Deployment
**Duración estimada:** 1 semana  
**Prioridad:** Alta

| ID | User Story | Estimación | Prioridad |
|----|------------|------------|-----------|
| US-077 | Como equipo, necesitamos configurar Docker para desarrollo local consistente | 8h | Alta |
| US-078 | Como equipo, necesitamos configurar PostgreSQL con Prisma y migraciones | 10h | Alta |
| US-079 | Como equipo, necesitamos configurar variables de entorno para diferentes ambientes | 4h | Alta |
| US-080 | Como equipo, necesitamos implementar CI/CD con GitHub Actions para testing automático | 12h | Media |
| US-081 | Como equipo, necesitamos configurar el deployment en producción (Vercel/Heroku/Railway) | 10h | Alta |
| US-082 | Como equipo, necesitamos documentar el proceso de instalación y configuración | 6h | Media |
| US-083 | Como equipo, necesitamos configurar backups automáticos de la base de datos | 6h | Media |
| US-084 | Como equipo, necesitamos implementar logging y monitoreo de errores | 8h | Baja |

**Total Épica 8:** 64 horas (1.6 semanas con 4 desarrolladores)

---

## RESUMEN EJECUTIVO

### Métricas Generales
- **Total de Épicas:** 8
- **Total de User Stories:** 84
- **Total de Horas Estimadas:** 743 horas
- **Duración con 4 desarrolladores:** aproximadamente 12 semanas (ajustado a deadline)
- **Horas por desarrollador:** aproximadamente 185 horas
- **Horas semanales por desarrollador:** aproximadamente 15.4 horas

### Distribución por Prioridad
- **Crítica:** 2 historias (28h)
- **Alta:** 48 historias (438h)
- **Media:** 28 historias (237h)
- **Baja:** 6 historias (40h)

### Cronograma por Épicas
| Épica | Duración | Semanas |
|-------|----------|---------|
| 1. Usuarios y Autenticación | 42h | 1-2 |
| 2. Gestión de Cursos | 86h | 2-4 |
| 3. Contenidos y Tópicos | 128h | 4-7 |
| 4. Playground Python | 111h | 7-10 |
| 5. Checkpoints | 122h | 8-11 |
| 6. Analytics | 110h | 10-12 |
| 7. Experiencia Estudiante | 80h | 11-12 |
| 8. Infraestructura | 64h | 1-12 (transversal) |

**Nota:** Algunas épicas se trabajan en paralelo por diferentes miembros del equipo.

---

## DEFINICIÓN DE HECHO (Definition of Done)

Para considerar una User Story como completada, debe cumplir:

- Código implementado y funcional
- Tests unitarios escritos y pasando
- Code review aprobado por al menos un compañero
- Documentación técnica actualizada
- Sin bugs conocidos de severidad alta
- Integrado en la rama principal (main)
- Probado en ambiente de desarrollo
- Cumple con los criterios de aceptación definidos
- Toda la documentacion y los estandares de codificacion, estaran en español
- Los commits tambien seran en español
- La organizacion de ramas sera por nombres, cada uno tendra una, y debera pushear sus cambios a develop, y al finalizar el sprint se pusheara de develop a main

---

## HITOS IMPORTANTES

| Fecha | Hito |
|-------|------|
| 30 Sep 2025 | Inicio del proyecto |
| 14 Oct 2025 | Sprint 1 - Autenticación y setup completado |
| 28 Oct 2025 | Sprint 2 - Gestión de cursos funcional |
| 11 Nov 2025 | Sprint 3 - Contenidos y tópicos básicos |
| 25 Nov 2025 | Sprint 4 - Playground operativo |
| 09 Dic 2025 | Sprint 5 - Checkpoints implementados |
| 23 Dic 2025 | Sprint 6 - Analytics y experiencia final |
| 27 Dic 2025 | **Entrega final y deployment** |

---

## RIESGOS Y MITIGACIONES

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| Pyodide no soporta algunas librerías Python | Media | Alto | Investigar limitaciones desde sprint 1, considerar alternativas |
| Detección de código pegado vs escrito es compleja | Alta | Medio | Empezar con métricas básicas, iterar en sprints posteriores |
| Cloudinary límites de almacenamiento | Baja | Alto | Monitorear uso, considerar plan pagado si es necesario |
| Retrasos en alguna épica crítica | Media | Alto | Buffer de tiempo, sprints flexibles, priorizar MVP |

---

**Documento creado:** 30 de septiembre, 2025  
**Última actualización:** 30 de septiembre, 2025 (Julio hizo cambios)  
**Equipo:** 4 desarrolladores  
**Metodología:** Scrum - Sprints de 2 semanas
