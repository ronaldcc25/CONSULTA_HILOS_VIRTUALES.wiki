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

# SOLUCION DEL PROBLEMA URLs

## 📄 Main.java

```java
package com.virtualthreads;

import java.io.IOException;

public class Main {
    public static void main(String[] args) {
        try {
            UrlLinkProcessor.processUrls("urls.txt", "resultados.csv");
        } catch (IOException | InterruptedException e) {
            System.err.println("Error: " + e.getMessage());
        }
    }
}
```

## 📄 UrlLinkProcessor.java

```java
package com.virtualthreads;

import java.io.*;
import java.net.*;
import java.nio.file.*;
import java.util.*;
import java.util.concurrent.*;
import java.util.regex.*;
import java.util.stream.Collectors;

public class UrlLinkProcessor {

    public static void processUrls(String inputPath, String outputPath) throws IOException, InterruptedException {
        List<String> urls = Files.readAllLines(Paths.get(inputPath))
                                 .stream().map(String::trim).filter(s -> !s.isEmpty()).collect(Collectors.toList());
        List<String[]> results = Collections.synchronizedList(new ArrayList<>());

        ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

        for (String url : urls) {
            Runnable task = () -> {
                try {
                    String html = fetchHtml(url);
                    int count = countInternalLinks(html, url);
                    results.add(new String[]{url, String.valueOf(count)});
                } catch (Exception e) {
                    results.add(new String[]{url, "ERROR: " + e.getMessage()});
                }
            };
            executor.submit(task);
        }

        executor.shutdown();
        executor.awaitTermination(1, TimeUnit.MINUTES);

        try (BufferedWriter writer = Files.newBufferedWriter(Paths.get(outputPath))) {
            writer.write("URL,Cantidad_URLs_Internas\n");
            for (String[] row : results) {
                writer.write(String.join(",", row) + "\n");
            }
        }

        System.out.println("Resultados almacenados en '" + outputPath + "'");
    }

    private static String fetchHtml(String urlString) throws IOException {
        StringBuilder content = new StringBuilder();
        URL url = new URL(urlString);
        HttpURLConnection conn = (HttpURLConnection) url.openConnection();
        conn.setConnectTimeout(5000);
        conn.setReadTimeout(5000);
        try (BufferedReader reader = new BufferedReader(new InputStreamReader(conn.getInputStream()))) {
            String line;
            while ((line = reader.readLine()) != null) {
                content.append(line);
            }
        }
        return content.toString();
    }

    private static int countInternalLinks(String html, String baseUrl) throws MalformedURLException {
        URL base = new URL(baseUrl);
        String domain = base.getHost();
        Pattern pattern = Pattern.compile("href=[\"']([^\"'#]+)[\"']", Pattern.CASE_INSENSITIVE);
        Matcher matcher = pattern.matcher(html);
        int count = 0;
        while (matcher.find()) {
            String link = matcher.group(1);
            if (link.startsWith("/") || link.contains(domain)) {
                count++;
            }
        }
        return count;
    }
}
```