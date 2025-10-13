# Matriz de Riesgos del Proyecto de Software  

## Tabla de Riesgos

| ID  | Riesgo | Categoría | Impacto | Probabilidad | Justificación | Estrategia de Respuesta | Responsable |
|-----|---------|------------|----------|---------------|----------------|--------------------------|--------------|
| R1 | Retraso en desarrollo Backend | Técnico | Alto | Media | El backend maneja lógica central, APIs, base de datos y wallet; cualquier retraso afecta integración. | Mitigación: Revisiones diarias, pair programming y asignación de tareas paralelas. | Backend Developers |
| R2 | Retrasos en Frontend / UX/UI | Técnico | Medio | Media | Dependencia del diseño y funcionalidad para integración con Backend; retrasos afectan experiencia de usuario. | Mitigación: Reuniones semanales, prototipos iterativos y revisión continua con UX/UI Designer. | Frontend Developers y UX/UI Designer |
| R3 | Errores en pruebas QA | Técnico | Alto | Baja | Bugs o fallos en funcionalidades críticas (login NFT, wallet, cursos) pueden impactar usuarios. | Mitigación: Automatización de pruebas, pruebas unitarias y de integración, revisiones cruzadas. | QA / Tester |
| R4 | Fallos de seguridad en wallet Web3 / autenticación NFT | Técnico / Seguridad | Alto | Media | Exposición a vulnerabilidades en autenticación y manejo de NFTs; riesgo de fraude o pérdida de datos. | Mitigación: Uso de librerías confiables, auditorías de seguridad, pruebas de penetración y capacitación en Web3. | Backend Developer y QA / Tester |
| R5 | Ausencia de personal clave | Operativo | Alto | Baja | Si un desarrollador, QA o diseñador se ausenta, puede afectar cronograma. | Mitigación: Asignar backups temporales, documentación clara de tareas y plan de contingencia. | Scrum Master / PM |
| R6 | Plazo de entrega ajustado | Operativo | Medio | Media | La planificación de sprints puede ser insuficiente para cubrir integración y pruebas de seguridad. | Mitigación: Priorización de funcionalidades, revisión de avances, ajustes de alcance si es necesario. | Scrum Master / PM |
| R7 | Cambios en requerimientos | Operativo / Técnico | Medio | Media | Ajustes en OBJ–01 a OBJ–04 o nuevas funcionalidades pueden alterar cronograma y costos. | Mitigación: Definición clara de MVP, comunicación con stakeholders, revisión de alcance en cada sprint. | Analista de Negocio y Scrum Master |
| R8 | Costo superior al presupuesto | Económico | Medio | Baja | Incremento de horas de desarrollo, licencias o servicios externos podría superar estimaciones. | Mitigación: Monitoreo constante de horas y costos, priorización de tareas, revisión de licencias y servicios. | Scrum Master / PM y Analista de Negocio |
| R9 | Integración Frontend-Backend fallida | Técnico | Alto | Media | Problemas de compatibilidad entre APIs, datos y diseño UX podrían generar retrabajo. | Mitigación: Pruebas de integración continuas, documentación de APIs, revisiones semanales. | Frontend y Backend Developers |
| R10 | Baja adopción por usuarios | Estratégico / Operativo | Medio | Baja | Si la experiencia de usuario o seguridad no cumple expectativas, usuarios pueden no usar la plataforma. | Mitigación: Pruebas piloto con usuarios, ajuste de UX/UI y mejoras iterativas según feedback. | UX/UI Designer y Analista de Negocio |

---

## Leyenda de Impacto y Probabilidad

- **Impacto:** Alto / Medio / Bajo – según efecto en los objetivos del sistema y continuidad del proyecto.  
- **Probabilidad:** Alta / Media / Baja – según experiencia previa del equipo y complejidad de la tarea.  

---

## Justificación de Clasificación

- Riesgos técnicos relacionados con funcionalidades críticas (wallet/NFT, Backend, integración) se clasifican como **Impacto Alto** porque pueden afectar la seguridad y funcionamiento del sistema.  
- Riesgos operativos como ausencia de personal o cambios de alcance se consideran **Impacto Alto o Medio**, dependiendo del rol y la criticidad de la tarea.  
- Riesgos económicos se clasifican como **Impacto Medio**, debido a que el presupuesto está definido y controlable.  

---

## Estrategias de Respuesta

Se aplican de forma coherente según la naturaleza de cada riesgo:

- **Mitigación:** Reducir la probabilidad o el impacto mediante revisiones, pruebas y planificación.  
- **Evitación:** Definir claramente el MVP y alcance para evitar riesgos de cambios inesperados.  
- **Aceptación:** Riesgos de baja probabilidad o impacto mínimo se monitorizan sin acciones inmediatas, pero con seguimiento.

---

**Documento de Gestión de Riesgos – Proyecto Academy (2025)**
