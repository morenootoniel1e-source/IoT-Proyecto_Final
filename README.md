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
