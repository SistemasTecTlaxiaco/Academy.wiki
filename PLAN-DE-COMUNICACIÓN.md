# 🛰️ Plan de Comunicación del Proyecto **Academy**

**Equipo:** Kevin, Uriel, Evelyn y Ariadna  
**Repositorio:** [https://github.com/SistemasTecTlaxiaco/Academy/wiki](https://github.com/SistemasTecTlaxiaco/Academy/wiki)  
**Fecha:** Noviembre de 2025  

---

## 1. 🎯 Propósito Educativo  

El presente documento forma parte de la **Actividad 2: “Los Canales de la Constelación”**, cuyo propósito es que los estudiantes establezcan **canales de comunicación formales, colaborativos y profesionales** dentro de un proyecto tecnológico.  

El objetivo principal es **fortalecer la coordinación interna, la documentación y la transparencia** durante el desarrollo del proyecto **Academy**, simulando el funcionamiento de una empresa tecnológica real.  

---

## 2. 🧭 Introducción  

El proyecto **Academy** es una **plataforma educativa Web 3**, orientada a descentralizar la gestión de cursos, evaluaciones y archivos académicos mediante tecnologías web modernas.  

Este **plan de comunicación y seguimiento** establece las **normas, herramientas, responsabilidades y métricas** que guiarán la interacción entre los miembros del equipo y con el profesor, asegurando **eficiencia, trazabilidad y claridad** en todas las fases del desarrollo.  

---

## 3. 🚀 Fase 1: Diseño de la Señal de Progreso  

Esta fase establece el **sistema de monitoreo y visualización del avance del proyecto**, que permitirá detectar bloqueos, asignar responsabilidades y reportar resultados semanales.

---

### 3.1 📋 Formato de Informe de Progreso Semanal  

El **informe de progreso** será el documento principal para comunicar el estado del proyecto cada semana.  
Este formato se publicará en el repositorio (en `/docs/progreso-semanal.md` o en la wiki del proyecto) y se actualizará colectivamente todos los viernes.  

#### 🧾 **Plantilla del Informe de Progreso:**

| **Campo** | **Descripción / Instrucción** | **Ejemplo** |
|------------|-------------------------------|--------------|
| **Semana** | Número o fecha de la semana reportada. | Semana 3 (10–17 de noviembre) |
| **Responsable del reporte** | Integrante encargado de consolidar el informe. | Kevin |
| **Objetivo de la semana** | Breve descripción de la meta general. | Integrar base de datos con interfaz de usuario. |
| **Tareas completadas** | Actividades terminadas con éxito, indicando responsable. | ✅ Implementado registro de usuarios (Uriel) |
| **Tareas en curso** | Actividades actualmente en desarrollo. | 🕓 Diseño de vista de cursos (Evelyn) |
| **Tareas pendientes** | Acciones planificadas para la siguiente semana. | ⏭️ Pruebas de autenticación con Firebase |
| **Bloqueos o riesgos** | Problemas o imprevistos técnicos detectados. | ⚠️ Error en conexión API – se revisará en reunión técnica. |
| **Soluciones propuestas** | Acciones para mitigar los riesgos. | Revisar configuración SSL y actualizar dependencias. |
| **Comentarios adicionales** | Reflexiones o aprendizajes del equipo. | Mejoró la coordinación entre backend y frontend. |

📍 **Ubicación del archivo:**  
- `/docs/reportes-semanales/` en el repositorio  
- Copia resumen en la **Wiki → Bitácora de Vuelo**

---

### 3.2 📊 Tablero de Control del Progreso (Dashboard)  

Además del reporte escrito, el equipo contará con un **tablero visual de seguimiento (Kanban)** en **GitHub Projects**, con las siguientes columnas:  

| **Columna** | **Significado** | **Ejemplo de tarjetas** |
|--------------|----------------|--------------------------|
| **To Do (Por hacer)** | Actividades planificadas o pendientes de asignar. | Crear estructura HTML del panel de cursos. |
| **In Progress (En progreso)** | Tareas actualmente desarrolladas. | Conexión con base de datos Firebase. |
| **Done (Completadas)** | Funcionalidades terminadas y aprobadas. | Diseño responsive del Login. |

💡 **Integración recomendada:**  
- Usar *Issues* vinculados al tablero.  
- Etiquetas de prioridad: `Alta`, `Media`, `Baja`.  
- Áreas de trabajo: `Frontend`, `Backend`, `Documentación`.  

---

### 3.3 🚦 Código de los Semáforos  

El sistema de **colores tipo semáforo** facilitará la lectura rápida del estado del proyecto.  

| **Color** | **Significado** | **Criterios Técnicos** | **Acciones Recomendadas** |
|------------|----------------|------------------------|----------------------------|
| 🟢 **Verde** | Avance completo o sin incidencias. | Tareas finalizadas según los criterios de aceptación. | Documentar y cerrar *Issue*. |
| 🟡 **Amarillo** | Avance parcial o con observaciones. | Retrasos menores o tareas en revisión. | Ajustar cronograma, solicitar revisión. |
| 🔴 **Rojo** | Riesgo técnico o bloqueo grave. | Fallas críticas o falta de recursos. | Reportar en reunión técnica y asignar plan de contingencia. |

**Ejemplo de aplicación:**  
> Semana 4 → Backend presenta error de validación de tokens → Estado: 🔴  
> Acción: Asignar a Uriel revisión de autenticación; soporte por Kevin.  
> Resultado esperado: Cambio a 🟡 para la semana siguiente.

---

### 3.4 👥 Roles en la Supervisión del Progreso  

| **Rol** | **Responsabilidades de comunicación** | **Frecuencia** |
|----------|--------------------------------------|----------------|
| **Líder de comunicación (Kevin)** | Consolidar reportes semanales, verificar actualizaciones y compartir resumen al profesor. | Semanal |
| **Líder técnico (Uriel)** | Supervisar tareas de backend, revisar *pull requests* y detectar bloqueos técnicos. | Cada 3 días |
| **Líder de diseño (Evelyn)** | Validar avances visuales, coherencia del diseño y pruebas de interfaz. | Semanal |
| **Documentadora (Ariadna)** | Mantener la wiki actualizada y registrar decisiones y reuniones. | Semanal |

---

### 3.5 📈 Métricas de Seguimiento  

| **Indicador** | **Definición** | **Meta Semanal** |
|----------------|----------------|------------------|
| **Tareas completadas (%)** | Porcentaje de *issues* cerrados respecto al total. | ≥ 80% |
| **Reportes semanales entregados** | Número de informes generados puntualmente. | 1 por semana |
| **Respuestas a mensajes** | Tiempo promedio de respuesta en canales oficiales. | ≤ 24 h |
| **Bloqueos técnicos solucionados** | Cantidad de incidencias resueltas frente a las detectadas. | ≥ 90% |
| **Reuniones realizadas** | Cumplimiento de reuniones planificadas. | 100% |

---

### 3.6 🆘 Canal de Escalamiento de Problemas  

Cuando un problema exceda las capacidades técnicas del equipo, se seguirá este protocolo:

1. **Identificación del problema** en el tablero (estado 🔴).  
2. **Discusión interna** en el canal de Discord o reunión técnica.  
3. **Registro del incidente** como *Issue* marcado “Critical”.  
4. **Notificación al profesor** con evidencia (errores, logs, capturas).  
5. **Seguimiento semanal** hasta la resolución.  

---

## 4. ⚙️ Fase 2: Selección de la Tripulación y sus Herramientas  

| **Herramienta** | **Uso principal** | **Justificación** |
|------------------|------------------|--------------------|
| **GitHub (Issues / Pull Requests)** | Control de versiones, seguimiento y revisión de código. | Centraliza colaboración, trazabilidad y documentación técnica. |
| **Discord / WhatsApp** | Comunicación rápida y soporte inmediato. | Facilita interacción ágil y constante entre miembros. |
| **Google Meet / Zoom** | Reuniones de avance, revisión y demostraciones. | Herramientas confiables para sesiones en tiempo real. |
| **Google Drive / Notion** | Redacción colaborativa y almacenamiento de informes. | Permite edición simultánea y estructura organizada de archivos. |

> “Usaremos GitHub como centro de control y Drive como soporte documental, mientras Discord nos mantiene en contacto constante y Meet facilita la comunicación directa con el profesor.”

---

## 5. 📘 Fase 3: Entrega del Entregable  

El documento **COMMUNICATION_PLAN.md** constituye la **bitácora oficial de comunicación** del proyecto.  
Contiene el formato de seguimiento semanal, las políticas de comunicación y la justificación de herramientas.  
Se almacenará en el repositorio y se actualizará conforme el proyecto avance.  

---

## 6. 📅 Frecuencia y Tipos de Reuniones  

| **Tipo de reunión** | **Objetivo principal** | **Frecuencia** | **Participantes** | **Duración estimada** | **Medio** |
|----------------------|------------------------|----------------|-------------------|------------------------|------------|
| **Planificación** | Definir tareas, roles y objetivos de la semana. | Semanal (viernes) | Todo el equipo | 30 min | Meet / Discord |
| **Técnica** | Revisar avances del desarrollo. | Cada 3 días | Integrantes técnicos | 20 min | Discord |
| **Seguimiento general** | Resolver bloqueos y definir entregables. | Semanal | Todo el equipo | 30 min | GitHub / Meet |
| **Revisión final** | Validar funcionalidad, coherencia visual y documentación. | Al cierre de cada fase | Todo el equipo | 40 min | Meet |

---

## 7. 📜 Normas de Comunicación  

- **Respuestas rápidas:** máximo 24 horas hábiles.  
- **Compromiso:** cada integrante debe reportar avances y bloqueos.  
- **Transparencia:** commits descriptivos y organizados por ramas.  
- **Respeto y profesionalismo:** mantener comunicación asertiva.  
- **Registro de decisiones:** todo acuerdo debe documentarse en GitHub o en la wiki.  

📌 **Ejemplo de buen commit:**  
`feat(frontend): agregado diseño responsive para formulario de registro`

---

## 8. 🧩 Conclusión  

El **Plan de Comunicación del Proyecto Academy** garantiza una colaboración efectiva y profesional entre los integrantes del equipo.  
A través del uso coordinado de herramientas digitales, reportes visuales y roles definidos, se asegura la **transparencia, responsabilidad y cohesión** dentro del desarrollo del proyecto.  

Este plan simula la comunicación entre un equipo de desarrollo y su cliente, fomentando competencias de **gestión ágil, liderazgo compartido y comunicación técnica efectiva**.  

---

**Documento elaborado por:**  
**Equipo Academy – Kevin, Uriel, Evelyn y Ariadna**
