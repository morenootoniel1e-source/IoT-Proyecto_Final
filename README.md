# SmartHome · Asistente doméstico IoT local

Casa inteligente en maqueta controlada por un ESP32 con sensores reales, base de datos SQLite, interfaz web privada con login y un asistente con IA local (Ollama) que consulta datos reales y ejecuta acciones reales sobre las luces. Proyecto integrador del módulo IOT-M4, materia Teoría y Práctica de la IoT con Sistemas Embebidos, Instituto Tecnológico de Nuevo León.

## Integrantes

- Hector Eduardo Cavazos Acosta
- Otoniel Moreno Capistran
- Hector Garza Garcia

## Qué hace

- Mide temperatura y humedad con un DHT11.
- Detecta presencia en la puerta con un HC-SR04 y cuenta las entradas.
- Controla de forma independiente la luz de 3 cuartos.
- Guarda lecturas, eventos de la puerta, cambios de luces y acciones del asistente en SQLite.
- Muestra todo en una interfaz web privada con login, desde donde también se controlan las luces.
- Incluye un chatbot con IA local (Ollama) que consulta los datos reales antes de responder y ejecuta las acciones mediante herramientas controladas. Lo que no esté permitido se rechaza y queda registrado.

Nada de esto depende de servicios en la nube: el modelo corre en la misma computadora que el backend.

## Arquitectura

```mermaid
flowchart LR
    DHT[DHT11 temperatura y humedad] --> ESP[ESP32]
    HC[HC-SR04 puerta] --> ESP
    ESP --> LUCES[Luces cuartos 1, 2 y 3]
    ESP -- POST /api/ingest cada 2 s --> BE[Backend Flask]
    BE -- POST /api/light, /api/alloff --> ESP
    BE --> DB[(SQLite)]
    BE <--> LLM[Ollama local]
    WEB[Interfaz web privada] <--> BE
```

El ESP32 manda su estado al backend cada 2 segundos y también de inmediato cuando cambia la presencia o una luz. El backend guarda los datos y, cuando hay que actuar sobre las luces, llama al servidor web del ESP32 (puerto 80). Los dos extremos se autentican con un token compartido en el encabezado `X-Token`.

Flujo de una petición al chatbot: el usuario escribe en la interfaz, el backend manda el mensaje a Ollama junto con el contexto de la casa y la lista de herramientas, el modelo pide una herramienta (por ejemplo `get_temperature` o `set_light`), el backend la ejecuta contra la base de datos o contra el ESP32, devuelve el resultado al modelo y este redacta la respuesta final. Cada herramienta usada queda en `actions_log` y cada conversación en `chat_log` con sus tiempos.

## Tecnologías

| Capa | Tecnología |
|---|---|
| Hardware | ESP32 (esp32dev), DHT11, HC-SR04, LEDs con resistencia |
| Firmware | C++ con Arduino framework en PlatformIO. Librerías: DHT sensor library, Adafruit Unified Sensor, ArduinoJson |
| Backend | Python 3.11, Flask, requests, python-dotenv |
| Base de datos | SQLite |
| IA local | Ollama con llama3.2:3b |
| Interfaz | HTML y JavaScript servidos por Flask |

## Estructura del repositorio

```
platformio.ini            proyecto PlatformIO del ESP32
include/config.h          pines y parámetros del firmware
include/secrets.h         WiFi, URL del backend y token (no se sube al repositorio)
src/main.cpp              firmware
backend/app.py            rutas de Flask, login y API
backend/db.py             base de datos
backend/devices.py        comunicación con el ESP32
backend/tools.py          herramientas del asistente
backend/assistant.py      lógica del chatbot con Ollama
backend/config.py         configuración desde variables de entorno
backend/templates/        login.html e index.html
tools/simulador_esp32.py  simulador para probar el backend sin hardware
```

## Hardware

### Componentes

- ESP32 (esp32dev)
- Sensor de temperatura y humedad DHT11
- Sensor ultrasónico HC-SR04
- 3 LEDs con su resistencia, uno por cuarto
- Protoboard y cables
- Para el ECHO del HC-SR04: divisor de voltaje con resistencias de 1 kΩ y 2 kΩ

### Conexiones

| Componente | Pin ESP32 |
|---|---|
| DHT11 (datos) | GPIO4 |
| HC-SR04 TRIG | GPIO5 |
| HC-SR04 ECHO | GPIO17 |
| Luz Cuarto 1 | GPIO18 |
| Luz Cuarto 2 | GPIO19 |
| Luz Cuarto 3 | GPIO21 |

Los pines se cambian en `include/config.h`. El HC-SR04 se alimenta con 5 V y su ECHO debe pasar por el divisor de voltaje antes de entrar al ESP32, que trabaja a 3.3 V. Si un cuarto usa un módulo relevador de lógica invertida, cambia su `ROOM_ON_LEVEL_x` a `LOW`.

### Detección de entradas

Cuando el HC-SR04 mide menos de 40 cm durante 3 lecturas seguidas (una cada 100 ms) se marca presencia y se cuenta una entrada. La presencia termina tras 6 lecturas sin objeto cercano. Hay un tiempo de espera de 3 segundos entre entradas para no contar dos veces a la misma persona. Si el backend no responde, las entradas quedan pendientes en el ESP32 y se envían después. Todos estos valores están en `include/config.h`.

## Instalación

### 1. Firmware

1. Abre la carpeta del proyecto en VS Code con la extensión PlatformIO.
2. Copia `include/secrets.example.h` como `include/secrets.h` y edita el nombre y contraseña del WiFi, la IP de la computadora donde corre el backend y un token largo.
3. Compila y sube con `pio run -t upload`.
4. Abre el monitor con `pio device monitor`. Ahí aparece la IP que recibió el ESP32; esa IP va en `DEVICE_URL` del backend.

### 2. Backend

```
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python app.py
```

Edita `.env`:

| Variable | Qué es |
|---|---|
| `APP_PASSWORD` | contraseña de la interfaz |
| `SECRET_KEY` | cadena larga aleatoria para las sesiones |
| `DEVICE_TOKEN` | debe ser igual al `DEVICE_TOKEN` de `secrets.h` |
| `DEVICE_URL` | IP del ESP32, por ejemplo `http://192.168.1.50` |
| `OLLAMA_URL` | normalmente `http://localhost:11434` |
| `OLLAMA_MODEL` | modelo a usar, `llama3.2:3b` por defecto |
| `DB_PATH` | ruta de la base de datos |
| `PORT` | puerto del backend, 5000 por defecto |

La interfaz queda en `http://localhost:5000`. La base de datos se crea sola al arrancar.

### 3. Ollama

```
ollama pull llama3.2:3b
ollama serve
```

El modelo debe soportar herramientas (llama3.1, llama3.2, qwen2.5). Se cambia con `OLLAMA_MODEL` en `.env`.

### Red

El ESP32 y la computadora tienen que estar en la misma red y esa red debe permitir tráfico entre dispositivos. En redes con aislamiento de clientes, como la del plantel, no funciona; hay que usar un hotspot del celular o un router propio.

## Base de datos

SQLite en `backend/smarthome.db`.

| Tabla | Contenido |
|---|---|
| `readings` | temperatura y humedad con fecha (una lectura cada 10 s) |
| `door_events` | `presence_start`, `presence_end` y `entry` con la distancia medida |
| `lights` | estado actual de cada cuarto |
| `light_events` | cada cambio de luz y quién lo originó (web, chat o dispositivo) |
| `device_state` | último contacto del ESP32, presencia, distancia y señal WiFi |
| `actions_log` | cada herramienta usada por el asistente o la interfaz, si fue permitida y si funcionó |
| `chat_log` | mensaje, respuesta, herramientas usadas y tiempos (`llm_ms`, `total_ms`) |

## API

| Ruta | Método | Acceso | Función |
|---|---|---|---|
| `/login`, `/logout` | GET, POST | público | inicio y cierre de sesión |
| `/` | GET | sesión | interfaz |
| `/api/ingest` | POST | token del dispositivo | el ESP32 envía su estado |
| `/api/state` | GET | sesión | estado general para la interfaz |
| `/api/readings` | GET | sesión | últimas lecturas de temperatura y humedad |
| `/api/light` | POST | sesión | enciende o apaga un cuarto |
| `/api/alloff` | POST | sesión | apaga todas las luces |
| `/api/chat` | POST | sesión | mensaje al asistente |

El ESP32 expone `/api/status` (GET), `/api/light` (POST) y `/api/alloff` (POST), todos protegidos con el token.

## Herramientas del asistente

| Herramienta | Qué hace |
|---|---|
| `get_temperature` | última temperatura y humedad medidas |
| `get_door_status` | si hay alguien frente a la puerta |
| `get_entry_count` | entradas totales y del día |
| `get_lights` | estado real de las luces |
| `set_light` | enciende o apaga un cuarto (1 a 3) |
| `turn_off_all` | apaga todas las luces |

Cualquier otra herramienta o argumento inválido se rechaza y queda registrado con `allowed = 0`. Si el ESP32 está desconectado, las consultas devuelven error en lugar de datos viejos.

## Seguridad

- La interfaz y la API requieren login con contraseña.
- La comunicación entre el ESP32 y el backend usa un token compartido, comparado en tiempo constante.
- Las credenciales viven en `include/secrets.h` y `backend/.env`, que están en `.gitignore`. En el repositorio solo hay archivos de ejemplo.
- El asistente solo puede usar las 6 herramientas de la lista.

## Pruebas

Preguntas para el asistente: "¿qué temperatura hay?", "¿hay alguien en la puerta?", "¿cuántas personas han entrado?", "prende el cuarto 2", "¿qué luces están prendidas?", "apaga todo" y "abre la cerradura" (debe rechazarla).

Para revisar los tiempos del chat:

```
sqlite3 backend/smarthome.db "SELECT user_message, tools_used, llm_ms, total_ms FROM chat_log ORDER BY id DESC LIMIT 10;"
```

Para probar el backend sin hardware (solo desarrollo, no sustituye la demostración con sensores reales):

```
set DEVICE_TOKEN=dev-token
set DEVICE_URL=http://127.0.0.1:5001
python tools/simulador_esp32.py
```

## Estado de requisitos (Avance 1)

| Requisito | Estado |
|---|---|
| Diagrama de arquitectura | listo |
| Lectura de temperatura | listo |
| Detección de proximidad y conteo de entradas | listo |
| Control físico de habitaciones | las 3 implementadas |
| Persistencia en base de datos | lista |
| Interfaz privada | primera versión con login |
| Chatbot con datos y acciones reales | primera versión con Ollama, falta validar con el modelo instalado |
| Telegram o WhatsApp, voz, optimización de latencia | pendiente (Avance 2) |

## Problemas conocidos

- La red del plantel bloquea el tráfico entre dispositivos; se necesita hotspot o router propio.
- El DHT11 mide en pasos de 1 °C y su humedad tiene poca resolución.
- El chatbot responde con error si el modelo de Ollama no está descargado.

## Pendientes

- Validar el chatbot con `llama3.2:3b` y medir la latencia con `chat_log`.
- Canal de Telegram o WhatsApp.
- Reconocimiento de voz y respuesta por voz.
- Optimización de latencia con comparación antes y después.
- Pruebas largas de la maqueta completa.

## Capturas y video

Las capturas están en la carpeta `docs/` del repositorio y el video de demostración del Avance 1 está en el enlace de la entrega.
