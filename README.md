# SmartHome · Asistente doméstico IoT local

Casa inteligente en maqueta con un ESP32, sensores reales, base de datos SQLite, interfaz web privada y un asistente con IA local (Ollama) que consulta datos reales y ejecuta acciones reales sobre las luces. Se usa escribiendo o hablando desde la interfaz web y desde Telegram.

**Integrantes:** Otoniel Moreno Capistran, Hector Garza García y Hector Eduardo Cavazos.

Este documento explica cómo instalar y ejecutar el proyecto en Windows, de principio a fin. El detalle de arquitectura, resultados, pruebas y optimizaciones está en el informe en PDF.

## 1. Qué necesitas

| Elemento | Detalle |
|---|---|
| Computadora | Windows 10 u 11, con Python 3.11 y unos 8 GB de espacio libre para los modelos |
| Microcontrolador | ESP32 DevKit con DHT11, HC-SR04 y tres luces (una por cuarto) |
| Red | Un hotspot de celular o un wifi que permita tráfico entre dispositivos. La red del plantel no sirve |
| Software | VS Code con la extensión PlatformIO, Ollama, Git opcional |
| Internet | Solo para la primera instalación y para Telegram. La voz y el asistente corren en local |

## 2. Conexiones del ESP32

| Componente | Pin ESP32 |
|---|---|
| DHT11 (datos) | GPIO4 |
| HC-SR04 TRIG | GPIO5 |
| HC-SR04 ECHO | GPIO17 |
| Luz Cuarto 1 | GPIO18 |
| Luz Cuarto 2 | GPIO19 |
| Luz Cuarto 3 | GPIO21 |

El HC-SR04 se alimenta con 5 V y su ECHO pasa por un divisor de voltaje antes de entrar al ESP32. Los pines se cambian en `include/config.h`. El proyecto no usa servomotores.

## 3. Firmware del ESP32

1. Abre la carpeta del proyecto en VS Code con PlatformIO.
2. Crea el archivo `include/secrets.h` con estas cuatro líneas, usando tus datos:

```cpp
#pragma once

#define WIFI_SSID "nombre-de-tu-red"
#define WIFI_PASSWORD "contraseña-de-tu-red"
#define BACKEND_URL "http://IP-DE-TU-PC:5000/api/ingest"
#define DEVICE_TOKEN "un-token-largo-y-propio"
```

   `IP-DE-TU-PC` es la dirección IPv4 del adaptador Wi-Fi de la computadora (se ve con `ipconfig`). El token debe ser el mismo que pondrás en el backend.
3. Conecta el ESP32 por USB, compila y sube con `pio run -t upload`.
4. Abre el monitor serial con `pio device monitor` (115200). Al arrancar imprime `IP: x.x.x.x`. Esa es la IP del ESP32 y va en `DEVICE_URL` del backend.
5. Si la IP de la computadora cambia (los hotspots reparten otra cada vez), hay que corregir `BACKEND_URL` y volver a subir el código.

En el monitor, `push 200` indica que el ESP32 manda datos al backend sin problema, y `push -1` indica que no logra conectarse con la computadora (ver sección 10).

## 4. Backend

Desde la carpeta del proyecto:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Si PowerShell bloquea el script de activación, corre antes `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned`. Sabrás que el entorno quedó activo cuando aparezca `(.venv)` al inicio de la línea. Cada vez que abras una terminal nueva hay que activarlo otra vez, y siempre se arranca desde ese entorno.

Crea el archivo `backend/.env` con este contenido, cambiando los valores propios:

```dotenv
APP_PASSWORD=contraseña-de-la-interfaz
SECRET_KEY=cadena-larga-y-aleatoria
DEVICE_TOKEN=el-mismo-token-de-secrets.h
DEVICE_URL=http://IP-DEL-ESP32
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=qwen2.5:3b
OLLAMA_KEEP_ALIVE=30m
LATENCY_PROFILE=optimized
DB_PATH=smarthome.db
HOST=0.0.0.0
PORT=5000
TELEGRAM_TOKEN=
TELEGRAM_ALLOWED_IDS=
STT_MODEL=base
TTS_ENGINE=auto
VOICE_SAMPLE=voices/voz_integrante.wav
COQUI_TOS_AGREED=1
```

`DEVICE_URL` lleva la IP que imprime el ESP32. El archivo `.env` no se sube al repositorio porque contiene contraseñas y tokens.

## 5. Ollama (asistente con IA local)

```powershell
ollama pull qwen2.5:3b
ollama serve
```

El modelo se cambia con `OLLAMA_MODEL`. Debe soportar herramientas (llama3.1, llama3.2 o qwen2.5). Si Ollama ya corre como servicio en Windows, `ollama serve` no hace falta. Al arrancar, el backend precarga el modelo en memoria.

## 6. Voz

### Reconocimiento (voz a texto)

Lo hace faster-whisper, que ya viene en `requirements.txt`. La primera vez descarga el modelo `base` (unos 140 MB) y después funciona sin internet. Si el mensaje del backend dice que falta faster-whisper aunque esté instalado, casi siempre se arrancó con otro Python: activa el `.venv` y vuelve a correr `python app.py`. Si la descarga se queda detenida, escribe `$env:HF_HUB_DISABLE_XET = "1"` en la misma terminal y arranca de nuevo.

### Síntesis (texto a voz)

El motor se elige con `TTS_ENGINE`:

- `xtts`: clona la voz de un integrante con Coqui XTTS v2. Necesita la muestra `backend/voices/voz_integrante.wav` (de 10 a 30 segundos de voz limpia, un solo hablante).
- `sapi`: voz en español de Windows. Hay que tener instalado el paquete de voz en español (por ejemplo Sabina o Raúl); si no, suena con acento extranjero porque Windows usa su voz por defecto.
- `auto` (por defecto): usa `xtts` si están la librería y la muestra, y si no `sapi`.

Para activar `xtts`, con el `.venv` activo:

```powershell
pip install coqui-tts six
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cpu
pip install "coqui-tts[codec]"
pip install "transformers>=4.57,<5"
winget install Gyan.FFmpeg.Shared
```

Notas importantes, aprendidas durante la instalación:

- Se usa `coqui-tts` y no `TTS`, porque `TTS` obliga a instalar el compilador de C++ de Microsoft.
- Se instala `torch` para procesador (CPU). Con una tarjeta AMD no hay aceleración en Windows.
- `transformers` debe quedar en la serie 4. La versión 5 produce el error `'NoneType' object has no attribute 'get_seq_length'`.
- FFmpeg es un programa de Windows, no un paquete de Python, y la voz clonada lo necesita para leer la muestra. Después de instalarlo hay que cerrar y abrir VS Code.
- Si Seguridad de Windows bloquea las DLL de FFmpeg (aviso "Part of this app has been blocked"), la lectura de la muestra falla con `Could not load libtorchcodec`. En este proyecto se resolvió desactivando Smart App Control. Es una decisión de seguridad del equipo y no se puede volver a activar sin reinstalar Windows, así que como alternativa se puede usar `TTS_ENGINE=sapi`.
- La primera carga descarga cerca de 2 GB y la terminal parece detenida, pero no lo está. Antes de arrancar escribe `$env:COQUI_TOS_AGREED = "1"` si no lo pusiste en el `.env`.

La voz de un integrante solo se usa con su consentimiento por escrito (`docs/consentimiento_voz.md`). La muestra no se sube al repositorio.

## 7. Telegram

1. En Telegram habla con @BotFather, crea un bot con `/newbot` y copia el token.
2. Pon el token en `TELEGRAM_TOKEN` del `.env` y reinicia el backend.
3. Escríbele cualquier mensaje al bot: responde con tu ID de Telegram.
4. Pon ese ID en `TELEGRAM_ALLOWED_IDS` (varios separados por coma, sin espacios) y reinicia.

Solo los IDs de la lista pueden usar el asistente. El resto recibe un rechazo y el intento queda en `actions_log`. El bot acepta texto y notas de voz, funciona por sondeo y no necesita abrir puertos, solo internet en la computadora. Solo debe haber una copia del backend corriendo, porque Telegram no deja que dos programas lean los mensajes del mismo bot.

## 8. Ejecutar el sistema

Orden recomendado:

1. Enciende el hotspot y conecta la computadora a él.
2. Enciende el ESP32 y revisa en el monitor serial que imprima su IP.
3. Abre una terminal en VS Code, entra a `backend`, activa el `.venv` y arranca:

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
python app.py
```

4. Abre `http://localhost:5000` e inicia sesión con `APP_PASSWORD`. El micrófono del navegador solo funciona en `localhost` o con HTTPS.
5. Desde otro dispositivo de la misma red se entra con `http://IP-DE-TU-PC:5000`.

Si el indicador de arriba dice **ESP32 en línea**, el ESP32 está mandando datos al backend. Si dice **ESP32 desconectado**, pasaron más de 15 segundos sin recibir datos.

Para apagar todo, presiona Ctrl+C en la terminal del backend.

## 9. Probar que funciona

Preguntas para el asistente, escritas o habladas: "¿qué temperatura hay?", "¿hay alguien en la puerta?", "¿cuántas personas han entrado?", "prende el cuarto 2", "¿qué luces están prendidas?", "apaga todas las luces" y "abre la cerradura" (esta última debe ser rechazada).

Para probar el backend sin hardware existe `tools/simulador_esp32.py`, pensado solo para desarrollo. Para medir la latencia con el backend y Ollama corriendo:

```powershell
python tools/benchmark_latencia.py --runs 3
```

El script ejecuta 11 consultas en el perfil `baseline` (antes) y en el perfil `optimized` (después) y guarda `docs/latencia_resultados.md` y `docs/latencia_resultados.csv`.

## 10. Problemas frecuentes

| Síntoma | Causa y solución |
|---|---|
| `No module named 'flask'` | Se arrancó con otro Python. Activa el `.venv` dentro de `backend` y vuelve a correr |
| `STT no disponible: falta instalar faster-whisper` | Mismo caso: Python equivocado. También puede ser una DLL que no carga; prueba `python -c "from faster_whisper import WhisperModel"` |
| La descarga de un modelo se queda detenida | Escribe `$env:HF_HUB_DISABLE_XET = "1"` y arranca de nuevo |
| La voz tiene acento extranjero | Está usando la voz de Windows en inglés. Instala el paquete de voz en español o usa `xtts` |
| `Could not load libtorchcodec` | Falta FFmpeg, o Windows bloquea sus DLL. Ver sección 6 |
| `ESP32 desconectado` y `no hay conexión con el ESP32` | `DEVICE_URL` tiene una IP vieja, o la computadora y el ESP32 no están en la misma red. Verifica con `ping` a la IP del ESP32 |
| En el monitor serial sale `push -1` | El ESP32 no llega a la computadora. Revisa que `BACKEND_URL` tenga la IP actual y que el backend esté corriendo |
| `push -1` aunque todo parece bien | El firewall bloquea el puerto 5000. En PowerShell como administrador: `New-NetFirewallRule -DisplayName "SmartHome 5000" -Direction Inbound -Protocol TCP -LocalPort 5000 -Action Allow -Profile Any`. Si hay un antivirus con firewall propio, permite también ahí el puerto 5000 |
| `temp=nan` o `dist=-1.0` | El DHT11 o el HC-SR04 no están leyendo: revisa el cableado y la alimentación |
| El bot de Telegram contesta "Tu ID de Telegram es..." | `TELEGRAM_ALLOWED_IDS` está vacío. Agrega tu ID y reinicia |
| `Failed to resolve api.telegram.org` | La computadora perdió internet un momento (común en hotspots). El bot reintenta solo |

## 11. Estructura del proyecto

```
platformio.ini               proyecto PlatformIO del ESP32
include/config.h             pines y parámetros del firmware
include/secrets.h            WiFi, URL del backend y token (no se sube al repositorio)
src/main.cpp                 firmware
backend/app.py               servidor Flask, interfaz y API
backend/assistant.py         conexión con Ollama y perfiles de latencia
backend/intents.py           ruta directa para órdenes frecuentes
backend/tools.py             herramientas que ejecuta el asistente
backend/devices.py           comunicación con el ESP32
backend/voice.py             reconocimiento de voz y síntesis de voz
backend/telegram_bot.py      bot de Telegram
backend/db.py                base de datos
tools/benchmark_latencia.py  mide la latencia antes y después de optimizar
tools/simulador_esp32.py     simulador para pruebas sin hardware
docs/                        consentimiento de voz y resultados de latencia
```

## 12. Seguridad

- `backend/.env` e `include/secrets.h` contienen contraseñas y tokens: no se suben al repositorio ni se comparten en capturas.
- Si un token del bot de Telegram se expone, se revoca con `/revoke` en @BotFather y se pone el nuevo en el `.env`.
- Las acciones del asistente están limitadas a seis herramientas. Cualquier otra se rechaza y queda registrada con `allowed = 0`.
