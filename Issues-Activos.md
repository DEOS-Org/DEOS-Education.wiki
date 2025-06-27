# Issues Activos

## #22: 📊 Sistema de Reportes PDF - Exportación y Generación
**Creado:** 2025-06-27T14:17:17+00:00

## Descripción
Implementar sistema completo de generación y exportación de reportes:

### 📄 Tipos de Reportes:
- ❌ Reporte de asistencia por estudiante
- ❌ Reporte de asistencia por curso
- ❌ Reporte mensual/semanal
- ❌ Reporte de ausencias
- ❌ Reportes personalizados por fecha

### 🔧 Backend:
- ❌ Servicio de generación PDF
- ❌ Endpoints de descarga de reportes
- ❌ Queries optimizadas para reportes
- ❌ Sistema de caché para reportes frecuentes

### 🎨 Frontend:
- ❌ Interfaz de selección de reportes
- ❌ Filtros avanzados (fecha, curso, estudiante)
- ❌ Preview de reportes
- ❌ Botones de descarga

### 📋 Tareas específicas:
1. Configurar librería PDF (PDFKit o similar)
2. Crear templates de reportes
3. Implementar endpoints de generación
4. Desarrollar interfaz de usuario
5. Sistema de descarga directa

### ⚡ Prioridad: Media
### ⏱️ Estimación: 3-4 horas

---

## #21: ⚙️ Configuraciones Críticas - .env, SSL y Seguridad
**Creado:** 2025-06-27T14:17:01+00:00

## Descripción
Configurar elementos críticos faltantes para que el sistema funcione correctamente:

### 🔧 Archivos de Configuración:
- ❌ Archivo .env para backend
- ❌ .gitignore principal y por módulos
- ❌ Configuración SSL/HTTPS
- ❌ Variables de entorno para SMTP
- ❌ Configuración MQTT segura

### 🛡️ Seguridad:
- ❌ Rate limiting
- ❌ Validación de inputs
- ❌ Sanitización XSS
- ❌ Configuración CORS
- ❌ Headers de seguridad

### 📋 Tareas específicas:
1. Crear archivo .env con todas las variables necesarias
2. Configurar .gitignore apropiados
3. Implementar SSL/HTTPS en Caddy
4. Configurar rate limiting
5. Implementar validaciones de seguridad

### ⚡ Prioridad: CRÍTICA
### ⏱️ Estimación: 1-2 horas

---

## #20: 📋 Portal Preceptor - Implementar funcionalidad completa
**Creado:** 2025-06-27T14:16:48+00:00

## Descripción
Implementar el portal completo del preceptor para gestión de asistencia:

### 🎨 Frontend:
- ❌ Dashboard de preceptor
- ❌ Vista de cursos asignados
- ❌ Gestión de asistencia manual
- ❌ Lista de estudiantes por curso
- ❌ Reportes de asistencia
- ❌ Alertas de ausencias

### 🔧 Backend:
- ❌ Endpoints específicos para preceptor
- ❌ API de gestión de asistencia manual
- ❌ Servicios de cursos asignados
- ❌ Sistema de alertas automáticas

### 📋 Tareas específicas:
1. Crear dashboard de preceptor
2. Implementar gestión de asistencia manual
3. Vista de estudiantes por curso
4. Sistema de reportes
5. Alertas automáticas

### ⚡ Prioridad: Alta
### ⏱️ Estimación: 2-3 horas

---

## #19: 👨‍👩‍👧‍👦 Portal Padre - Implementar funcionalidad completa
**Creado:** 2025-06-27T14:16:34+00:00

## Descripción
Implementar el portal completo para padres con seguimiento de sus hijos:

### 🎨 Frontend:
- ❌ Dashboard de padre
- ❌ Lista de hijos
- ❌ Seguimiento de asistencia por hijo
- ❌ Notificaciones de ausencias
- ❌ Comunicación con la escuela
- ❌ Reportes familiares

### 🔧 Backend:
- ❌ Endpoints específicos para padre
- ❌ API de seguimiento familiar
- ❌ Sistema de notificaciones para padres
- ❌ Relaciones padre-hijo en base de datos

### 📋 Tareas específicas:
1. Crear dashboard de padre
2. Implementar lista y selección de hijos
3. Desarrollar seguimiento de asistencia
4. Sistema de notificaciones
5. Reportes familiares

### ⚡ Prioridad: Alta  
### ⏱️ Estimación: 2-3 horas

---

## #18: 🎓 Portal Estudiante - Implementar funcionalidad completa
**Creado:** 2025-06-27T14:16:22+00:00

## Descripción
Implementar el portal completo del estudiante con todas las funcionalidades:

### 🎨 Frontend:
- ❌ Dashboard del estudiante
- ❌ Vista de asistencia personal
- ❌ Horarios personales
- ❌ Perfil del estudiante
- ❌ Calendario académico
- ❌ Vista de materias inscritas

### 🔧 Backend:
- ❌ Endpoints específicos para estudiante  
- ❌ API de asistencia personal
- ❌ Servicios de datos académicos del estudiante
- ❌ Middleware de permisos para estudiante

### 📋 Tareas específicas:
1. Crear dashboard del estudiante
2. Implementar vista de asistencia personal
3. Desarrollar calendario/horarios
4. Crear perfil del estudiante
5. Conectar con APIs backend

### ⚡ Prioridad: Alta
### ⏱️ Estimación: 2-3 horas

---

## #17: 🎯 Portal Profesor - Implementar funcionalidad completa
**Creado:** 2025-06-27T14:16:10+00:00

## Descripción
Implementar el portal completo del profesor con todas las funcionalidades faltantes:

### 🎨 Frontend:
- ✅ Dashboard básico (ya existe estructura)
- ❌ Vista de materias asignadas
- ❌ Gestión de asistencia por materia  
- ❌ Reportes de asistencia por profesor
- ❌ Vista de estudiantes por materia
- ❌ Configuración de horarios

### 🔧 Backend:
- ❌ Endpoints específicos para profesor
- ❌ Servicios de consulta de materias asignadas
- ❌ API de reportes por profesor
- ❌ Middleware de permisos para profesor

### 📋 Tareas específicas:
1. Completar dashboard del profesor
2. Implementar vista de materias
3. Crear componente de lista de estudiantes
4. Desarrollar reportes de asistencia
5. Conectar frontend con APIs backend

### ⚡ Prioridad: Alta
### ⏱️ Estimación: 2-3 horas

---

