# 🧵 Hilos Virtuales en Java

## 1. ¿Qué son y cuál es su propósito?
- Hilos más ligeros, eficientes y fáciles de crear.
- Permiten ejecutar miles de tareas concurrentes sin agotar recursos.
- Facilitan programación secuencial con alta concurrencia.

---

## 2. Conceptos Fundamentales

### ➤ Carrier Threads vs Virtual Threads
- **Carrier**: hilo clásico atado al sistema operativo.
- **Virtual**: se monta/desmonta dinámicamente sobre carrier; no bloquea recursos cuando se suspende.

### ➤ Bloqueo y Escalabilidad
- Escalan bien en I/O bloqueante.
- Mal rendimiento si se “fijan” con `synchronized` o código nativo (pinning).

### ➤ Cambios/Extensiones en Java
- Nuevas APIs: `Thread.ofVirtual()`, `Executors.newVirtualThreadPerTaskExecutor()`.
- Mejoras en concurrencia: `Scoped Values`, `LockSupport` actualizado para virtual threads.

### ➤ Concurrencia Estructurada
- Modelo que organiza subtareas como una unidad.
- `StructuredTaskScope` gestiona subtareas concurrentes limpiamente y con cancelación controlada.

---

## 3. 🧩 Ventajas y Desventajas

| **Ventajas**                                      | **Desventajas**                                     |
|--------------------------------------------------|----------------------------------------------------|
| Escalabilidad masiva                             | No mejora tareas CPU-intensivas                    |
| Código simple, secuencial                        | Puede fijarse (pinning) con synchronized           |
| Compatible con código existente                  | ThreadLocal puede ser costoso                      |
| Menor uso de memoria                             | Herramientas aún en adaptación                     |
| Eficientes en operaciones I/O                    |                                                    |

---

## 4. Escenarios ideales
- Servidores Web, APIs REST.
- Tareas concurrentes con I/O (base de datos, red).
- Procesos background con baja carga de CPU.

⚠️ **Evitar en procesamiento matemático o gráfico intensivo (alta CPU).**

---

## 5. 🧪 Comparación con otros lenguajes

| **Lenguaje** | **Mecanismo Similar** | **Resumen**                                        |
|--------------|------------------------|---------------------------------------------------|
| **Kotlin**   | Corutinas              | Concurrencia ligera con `suspend`, `Flow`.        |
| **Go**       | Goroutines             | Ejecutan muchas tareas con pocos threads reales. |
| **Python**   | `async/await`          | Concurrencia con event loop, no multihilo real.  |
| **Java**     | Hilos virtuales        | Integración nativa; no requiere nuevas sintaxis. |

---

## 6. Opinión personal sobre el futuro
- Gran paso para modernizar la concurrencia en Java.
- Ideal para servidores modernos y aplicaciones concurrentes.
- Probablemente se convierta en la forma estándar de manejar concurrencia dentro del lenguaje de Java.
