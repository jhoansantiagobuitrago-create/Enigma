# Pruebas y calibración — Enigma

Bitácora técnica de ajustes, comportamiento del firmware y observaciones de pruebas para el robot soccer de 4 motores con **ESP32**, **Bluepad32**, mando **PS4** y drivers **DRV8871** en placa **HC2B**.

## 1. Parámetros de potencia, rampa y freno
* **PWM:** Configurado a `5000 Hz` con resolución de `8 bits` (`0` a `255`) sobre los canales `ch0`–`ch3` (`GPIO 26` y `GPIO 25` para el lado izquierdo; `GPIO 32` y `GPIO 33` para el lado derecho).
* **Rampa anti-picos:** Paso cada `10 ms` con factor `0.55` (`velocidadActual + (target - velocidadActual) * 0.55`). Ayuda a suavizar el arranque de los 4 motores para evitar caídas bruscas de voltaje o reinicios del ESP32 sin perder respuesta rápida.
* **Freno dinámico y reposo:** Ante cambio brusco de sentido o desconexión del mando, se aplica freno activo (`255, 255` en ambos pines del canal del DRV8871) durante `45 ms` y luego se pasa a `0` (`liberarMotores()`) para evitar calentamiento prolongado en los drivers.
* **Umbral mínimo de canal:** Valores absolutos menores a `12` se llevan a `0` para evitar zumbidos o movimiento indeseado con señales bajas.

## 2. Controles y mapeo del mando PS4
* **Prioridad de movimiento lineal:**
  * **Círculo (`0x0002`):** Avance directo a `255` en ambos lados.
  * **Cuadrado (`0x0004`):** Retroceso directo a `-255` en ambos lados.
* **Giros proporcionales con gatillos:** Si no se presiona Círculo ni Cuadrado, se leen los gatillos (`0` a `1023`):
  * **Gatillo L2 (`brake()`):** Zona muerta hasta `25` y mapeo de `150` a `255` para girar a la izquierda (lados en sentidos opuestos).
  * **Gatillo R2 (`throttle()`):** Zona muerta hasta `25` y mapeo de `150` a `255` para girar a la derecha (lados en sentidos opuestos).
* **Detección de cambio de sentido:** Evaluada con umbral de `15` (`> 15` adelante, `< -15` atrás, `0` detenido).

## 3. Indicador visual (LED en GPIO 2)
* **Sin mando o en espera:** Encendido fijo (`HIGH`).
* **Mando conectado:** Parpadeo no bloqueante con `millis()`, variando el intervalo entre `250 ms` (velocidad `0`) y `45 ms` (velocidad máxima `255`).

## 4. Registro de pruebas y observaciones
* *Fecha / sesión:* [Anota aquí la fecha de tu prueba]
* *Batería y montaje:* [Anota el voltaje de la batería LiPo y si revisaste conexiones/capacitores]
* *Comportamiento en pista:* [Anota cómo respondió el robot en aceleración, frenado, giros con L2/R2 y temperatura de los DRV8871]
* *Ajuste realizado:* [Anota si cambiaste algún valor o si quedó estable así]

## 5. Próximas mejoras
* Probar y registrar el comportamiento real bajo carga continua en cancha.
* Evaluar si conviene ajustar el rango mínimo de giro (`150`) o la duración del pulso de freno (`45 ms`) según el agarre de las llantas.
* Mantener este archivo actualizado cada vez que modifiques el código.
