
##  1. Flujo de Trabajo del Stack Aprovisionado

* **Prometheus (Métricas):** Recolecta variables cuantitativas de rendimiento mediante telemetría. Mide de forma constante la salud del hardware y del entorno virtualizado, permitiendo realizar análisis de tendencias y proyecciones de consumo de recursos.
* **Loki (Logs):** Indexa metadatos estructurados de los archivos de registro en lugar del texto plano. Esto permite realizar búsquedas de trazas de errores de forma ultrarrápida y correlacionar una caída de stock en la tienda de ropa con un evento específico del sistema.
* **Grafana Alloy (Recolector):** Agente central que unifica el flujo de datos. Monitorea las salidas de diagnóstico de las aplicaciones de inventario en tiempo real, aplicando filtros eficientes para transferir únicamente los logs procesables hacia Loki.
* **Grafana (Visualización):** Tablero de control unificado que transforma los datos crudos en gráficos interpretables para el equipo técnico, actuando además como el cerebro que despacha las alertas críticas del sistema.

---

##  2. Guía de Validación del Entorno

### Inicialización del Laboratorio
Para validar nuestro trabajo de Infraestructura como Código, ejecute la secuencia en la consola de comandos:
```bash
# Construir imágenes y lanzar contenedores aislados
docker compose up -d --build

# Verificar el estado operativo de la arquitectura distribuida
docker compose ps
```

### Endpoints del Stack de Monitoreo
 **Módulo de Venta y Simulación:** [http://localhost:8080](http://localhost:8080)
 **Consola de Visualización Grafana:** [http://localhost:3000](http://localhost:3000) (admin / admin)
 **Base de Datos Prometheus:** [http://localhost:9090](http://localhost:9090)

---

##  3. Cuestionario Evaluativo (Respuestas de Sustentación)

### 1. ¿Por qué necesitamos Loki además de Prometheus si ya tenemos `/metrics`?
**Respuesta:** Porque las métricas nos notifican el síntoma del problema, pero los logs nos entregan la causa raíz del mismo. Si el endpoint `/metrics` de Prometheus detecta que la tasa de errores de la base de datos subió a un 40%, sabemos instantáneamente que la aplicación está fallando. Sin embargo, Prometheus no registra el mensaje de error textual. **Loki es indispensable** porque captura las líneas de registro exactas (como un fallo de credenciales o un bloqueo de tablas al intentar descontar el stock de una prenda de vestir), permitiendo que el equipo de desarrollo resuelva el bug de raíz.

### 2. ¿Qué ventaja aporta que las fuentes de datos de Grafana estén aprovisionadas como código y no creadas a mano?
**Respuesta:** La ventaja clave es la **inmutabilidad y la eliminación del factor del error humano**. Cuando un administrador configura conexiones apuntando IPs y credenciales de forma manual en una interfaz gráfica, esa configuración queda atrapada en ese servidor específico (creando silos de configuración). Al aprovisionar los *Data Sources* como código mediante archivos YAML integrados en el despliegue, garantizamos que el entorno de monitoreo se comporte exactamente igual en cualquier máquina local, servidor de pruebas o infraestructura en la nube, permitiendo auditar cualquier modificación mediante el historial de Git.

### 3. El panel "CPU contenedor" y el panel "CPU host" pueden mostrar valores muy distintos. ¿Por qué? ¿Cuál usarías para alertar sobre una aplicación concreta?
**Respuesta:** Muestran discrepancias porque sus horizontes de medición son diferentes. El panel de la CPU del Host consolida la carga total del procesador físico de la computadora, promediando todas las tareas del sistema operativo y los procesos concurrentes. En cambio, la CPU del Contenedor rastrea estrictamente la porción de tiempo de cómputo que Docker le concede a ese microservicio aislado. **Para alertar sobre una aplicación de inventario concreta, utilizaría siempre el CPU del Contenedor.** Si el backend colapsa por una fuga de memoria o un ciclo infinito, el CPU del contenedor marcará de inmediato un estado crítico del 100%, mientras que el Host general podría seguir marcando un nivel saludable si la máquina tiene recursos de sobra, enmascarando una caída del negocio.

### 4. ¿Qué diferencia hay entre el `evaluation interval` y el `pending period` de una alarma?
**Respuesta:** Hacen referencia a momentos diferentes dentro de la lógica del ciclo de una alerta:
 **Evaluation interval (Intervalo de evaluación):** Es el temporizador de muestreo. Determina cada cuánto tiempo el motor de Grafana va a ejecutar la consulta para chequear si los datos rebasan el umbral (por ejemplo, interrogar al sistema cada 10 segundos).
 **Pending period (Periodo de espera):** Es la ventana de amortiguación temporal para validar la gravedad de la alerta. Una métrica puede superar el 50% por un pico normal y breve de carga de 2 segundos al procesar una venta pesada de inventario. Si la regla exige un periodo pendiente de 30 segundos, Grafana mantendrá la alerta en espera y solo la disparará al estado crítico (**Firing**) si el problema persiste de manera continua durante todo ese tiempo, reduciendo drásticamente el ruido operativo por falsas alarmas.
