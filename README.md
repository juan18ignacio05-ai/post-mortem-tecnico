# Análisis Post-Mortem y Resolución de Incidentes en Entornos Remotos

## 1. Contexto
En el marco del desarrollo de una arquitectura de software distribuida para un sistema de integración de datos, el equipo trabaja bajo una metodología ágil (Scrum) en un esquema 100% remoto. El entorno de producción requiere un flujo constante de actualización de datos a través de pipelines automatizados, donde la disponibilidad y la precisión son críticas para la toma de decisiones operativas.

## 2. Descripción del Problema
Durante el despliegue de una actualización en el módulo de procesamiento de datos, se detectó una anomalía crítica: el sistema comenzó a generar registros inconsistentes en la base de datos de destino debido a una falta de validación de límites en las cargas masivas.

* **Impacto:** Bloqueo temporal en la generación de reportes y riesgo de corrupción en los datos históricos.
* **Gravedad:** Alta.
* **Tiempo de resolución requerido:** < 4 horas para evitar impacto en producción.

---

## 3. Cronología y Análisis Post-Mortem

### Cronología del Incidente
| Hora / Momento | Acción / Evento |
| :--- | :--- |
| **09:00 ART** | Se despliega la versión a entorno de producción. |
| **09:25 ART** | Las alertas automáticas notifican fallos en la persistencia de datos. |
| **09:40 ART** | Se aísla el problema mediante logs del servidor y se detiene el pipeline. |
| **10:30 ART** | Se identifica el fallo en la lógica de conversión y se genera el hotfix. |
| **11:15 ART** | Pruebas de integración aprobadas y fusión del Pull Request corregido. |
| **11:45 ART** | Sistema restablecido y validado al 100%. |

### Causa Raíz (Root Cause Analysis)
Falta de pruebas de estrés para casos borde (*edge cases*) en los datos de entrada antes del despliegue, sumado a una validación insuficiente en los esquemas de transferencia.

### Acciones Tomadas
1. **Mitigación inmediata:** Reversión (*rollback*) temporal a la versión estable previa para detener la propagación de datos erróneos.
2. **Corrección de fondo:** Refactorización del módulo de validación agregando controles explícitos para evitar valores nulos o inconsistentes.
3. **Automatización:** Implementación de pruebas unitarias obligatorias en el CI/CD pipeline.

---

## 4. Lecciones Aprendidas y Mejores Prácticas

En entornos de trabajo remoto y ágil, la visibilidad y la automatización son la única garantía de estabilidad:

* **Filtros de CI/CD strictly:** Ningún código debe llegar a producción sin pasar por un conjunto de pruebas que simulen escenarios reales de carga y datos atípicos.
* **Documentación asíncrona:** Centralizar la resolución de incidentes en una plantilla estándar facilita que cualquier miembro del equipo remoto pueda actuar sin depender de reuniones síncronas de emergencia.
* **Monitoreo proactivo:** La rápida detección del fallo fue posible gracias a alertas automatizadas bien configuradas.

---

## 5. Evidencia de Control de Versiones

El desarrollo, corrección y documentación de este incidente se gestionaron mediante control de versiones Git de forma pública y transparente:

* **Repositorio público:** https://github.com/juan18ignacio05-ai/post-mortem-tecnico
* **Commit de creación / historial:** https://github.com/juan18ignacio05-ai/post-mortem-tecnico/commits/main

---

## 6. Reflexión sobre Feedback Radicalmente Sincero

Aplicar **feedback radicalmente sincero** (*Radical Candor*) durante este proceso significó abordar los errores de forma directa pero constructiva, separando el desempeño del código de la persona. 

Durante el post-mortem:
* **Desafiar directamente:** Señalé sin rodeos la falta de pruebas en la integración original y la falla en los controles del CI/CD, sin matizar el impacto técnico que esto tuvo.
* **Cuidar personalmente:** La conversación se enfocó en cómo el proceso falló y en brindarle al equipo las herramientas necesarias para evitar que vuelva a suceder, manteniendo un clima de confianza, aprendizaje y apoyo mutuo.

Esta dinámica permitió resolver la crisis sin buscar culpables, acelerando la implementación de la solución y fortaleciendo los estándares de calidad del equipo remoto.
