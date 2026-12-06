# Enigma
//Robot soccer 4 motores con ESP32 y Bluepad32 (mando PS4 y drivers DRV8871). Control PWM, rampa anti-pico y freno.
/*
 * =====================================================================================
 * PROYECTO: Control de Robot Soccer con Mando PS4 (Bluepad32)
 * CONFIGURACIÓN: 4 Motores | Drivers DRV8871 (Placa HC2B)
 * CONTROLES: L2 = Izquierda | R2 = Derecha | Cuadrado = Atrás | Círculo = Adelante
 * LED: Fijo al iniciar -> Parpadea y acelera con la velocidad al conectar
 * =====================================================================================
 */

#include <Bluepad32.h>

ControllerPtr myControllers[BP32_MAX_CONTROLLERS];

// Pines GPIO de los motores (Drivers DRV8871)
const int pinM1_IN1 = 26; // Motores Izquierdos - IN1
const int pinM1_IN2 = 25; // Motores Izquierdos - IN2
const int pinM2_IN1 = 32; // Motores Derechos - IN1
const int pinM2_IN2 = 33; // Motores Derechos - IN2

// Pin del LED indicador (GPIO 2 LED integrado)
const int pinLed = 2;

// Parámetros PWM (Core ESP32 v2.x)
const int frecuencia = 5000;
const int resolucion = 8;
const int ch0 = 0;
const int ch1 = 1;
const int ch2 = 2;
const int ch3 = 3;

// Tiempos en milisegundos (ms)
const unsigned long intervaloRampaMs = 10;   // Paso de rampa anti-pico
const unsigned long duracionFrenoMs = 45;    // Pulso de freno automático
const unsigned long parpadeoLentoMs = 250; // Parpadeo al conectar con velocidad baja
const unsigned long parpadeoRapidoMs = 45; // Parpadeo muy rápido a máxima velocidad (255)

unsigned long tiempoUltimoParpadeo = 0;
unsigned long tiempoUltimaRampa = 0;
unsigned long tiempoInicioFreno = 0;
bool estadoLed = false;
bool mandoConectado = false;
bool aplicandoFreno = false;

int velocidadActualIzq = 0; // Con signo: positivo = adelante, negativo = atrás
int velocidadActualDer = 0; // Con signo: positivo = adelante, negativo = atrás
int ultimoSentidoIzq = 0;   // -1 atrás, 0 detenido, 1 adelante
int ultimoSentidoDer = 0;   // -1 atrás, 0 detenido, 1 adelante

void escribirCanal(int chA, int chB, int velConSigno) {
  int mag = constrain(abs(velConSigno), 0, 255);
  if (mag < 12) {
    ledcWrite(chA, 0);
    ledcWrite(chB, 0);
  } else if (velConSigno > 0) {
    ledcWrite(chA, mag);
    ledcWrite(chB, 0);
  } else {
    ledcWrite(chA, 0);
    ledcWrite(chB, mag);
  }
}

void activarFrenoAutomatico() {
  // En DRV8871, IN1=HIGH e IN2=HIGH (255, 255) aplica freno dinámico
  ledcWrite(ch0, 255);
  ledcWrite(ch1, 255);
  ledcWrite(ch2, 255);
  ledcWrite(ch3, 255);
  aplicandoFreno = true;
  tiempoInicioFreno = millis();
  velocidadActualIzq = 0;
  velocidadActualDer = 0;
}

void liberarMotores() {
  ledcWrite(ch0, 0);
  ledcWrite(ch1, 0);
  ledcWrite(ch2, 0);
  ledcWrite(ch3, 0);
  aplicandoFreno = false;
  velocidadActualIzq = 0;
  velocidadActualDer = 0;
}

void actualizarLED(unsigned long ahoraMs) {
  if (!mandoConectado) {
    // Encendido fijo mientras espera o no está conectado el mando
    digitalWrite(pinLed, HIGH);
    estadoLed = true;
    return;
  }

  // Cuando está conectado, parpadea más rápido conforme sube la velocidad (0 a 255)
  int velMaxima = max(abs(velocidadActualIzq), abs(velocidadActualDer));
  unsigned long intervaloActualMs = map(
    constrain(velMaxima, 0, 255),
    0, 255,
    parpadeoLentoMs, parpadeoRapidoMs
  );

  if (ahoraMs - tiempoUltimoParpadeo >= intervaloActualMs) {
    tiempoUltimoParpadeo = ahoraMs;
    estadoLed = !estadoLed;
    digitalWrite(pinLed, estadoLed ? HIGH : LOW);
  }
}

void setup() {
  Serial.begin(115200);

  pinMode(pinLed, OUTPUT);
  digitalWrite(pinLed, HIGH); // Encendido fijo al iniciar

  ledcSetup(ch0, frecuencia, resolucion);
  ledcSetup(ch1, frecuencia, resolucion);
  ledcSetup(ch2, frecuencia, resolucion);
  ledcSetup(ch3, frecuencia, resolucion);

  ledcAttachPin(pinM1_IN1, ch0);
  ledcAttachPin(pinM1_IN2, ch1);
  ledcAttachPin(pinM2_IN1, ch2);
  ledcAttachPin(pinM2_IN2, ch3);

  liberarMotores();

  BP32.setup(&onConnectedController, &onDisconnectedController);
  BP32.forgetBluetoothKeys();

  Serial.println("ESP32 con Bluepad32 listo (ms).");
}

void loop() {
  unsigned long ahoraMs = millis();

  BP32.update();
  processControllers(ahoraMs);

  // Al terminar el pulso de freno automático, pasa a reposo para evitar sobrecalentamiento
  if (aplicandoFreno && (ahoraMs - tiempoInicioFreno >= duracionFrenoMs)) {
    liberarMotores();
  }

  actualizarLED(ahoraMs);

  delay(5);
}

void onConnectedController(ControllerPtr ctl) {
  myControllers[0] = ctl;
  mandoConectado = true;
  tiempoUltimoParpadeo = millis();
  ctl->setColorLED(0, 255, 0);
  Serial.println("¡Mando PS4 conectado!");
}

void onDisconnectedController(ControllerPtr ctl) {
  myControllers[0] = nullptr;
  mandoConectado = false;
  activarFrenoAutomatico();
  Serial.println("Mando PS4 desconectado.");
}

void aplicarObjetivoMotores(int targetIzq, int targetDer, unsigned long ahoraMs) {
  targetIzq = constrain(targetIzq, -255, 255);
  targetDer = constrain(targetDer, -255, 255);

  int sentidoIzq = (targetIzq > 15) ? 1 : ((targetIzq < -15) ? -1 : 0);
  int sentidoDer = (targetDer > 15) ? 1 : ((targetDer < -15) ? -1 : 0);

  // Freno automático al soltar movimiento o invertir dirección bruscamente
  bool cambioBruscoIzq = (ultimoSentidoIzq != 0 && sentidoIzq != ultimoSentidoIzq);
  bool cambioBruscoDer = (ultimoSentidoDer != 0 && sentidoDer != ultimoSentidoDer);

  if (cambioBruscoIzq || cambioBruscoDer) {
    activarFrenoAutomatico();
    ultimoSentidoIzq = sentidoIzq;
    ultimoSentidoDer = sentidoDer;
    return;
  }

  ultimoSentidoIzq = sentidoIzq;
  ultimoSentidoDer = sentidoDer;

  if (sentidoIzq == 0 && sentidoDer == 0) {
    if (!aplicandoFreno) {
      liberarMotores();
    }
    return;
  }

  if (aplicandoFreno) {
    aplicandoFreno = false;
  }

  if (ahoraMs - tiempoUltimaRampa >= intervaloRampaMs) {
    tiempoUltimaRampa = ahoraMs;
    // Rampa rápida (0.55) hacia máxima potencia (255) para reducir picos sin perder reacción
    velocidadActualIzq = velocidadActualIzq + (targetIzq - velocidadActualIzq) * 0.55;
    velocidadActualDer = velocidadActualDer + (targetDer - velocidadActualDer) * 0.55;
  }

  escribirCanal(ch0, ch1, velocidadActualIzq);
  escribirCanal(ch2, ch3, velocidadActualDer);
}

void processControllers(unsigned long ahoraMs) {
  auto ctl = myControllers[0];

  if (ctl && ctl->isConnected()) {
    uint16_t botones = ctl->buttons();

    // Botones PS4 en Bluepad32: Círculo = 0x0002 (Adelante), Cuadrado = 0x0004 (Atrás)
    bool atrasCuadrado  = (botones & 0x0004) != 0;
    bool adelanteCirculo = (botones & 0x0002) != 0;

    // Gatillos PS4: L2 = brake() [Izquierda], R2 = throttle() [Derecha]
    int gatilloL2 = ctl->brake();    // 0 a 1023
    int gatilloR2 = ctl->throttle(); // 0 a 1023

    int targetIzq = 0;
    int targetDer = 0;

    // Prioridad 1: Adelante (Círculo) y Atrás (Cuadrado) a máxima potencia (255)
    if (adelanteCirculo && !atrasCuadrado) {
      targetIzq = 255;
      targetDer = 255;
    } else if (atrasCuadrado && !adelanteCirculo) {
      targetIzq = -255;
      targetDer = -255;
    }
    // Prioridad 2: Izquierda (L2) y Derecha (R2) proporcionales hasta 255
    else if (gatilloL2 > 25) {
      int velIzq = map(gatilloL2, 25, 1023, 150, 255);
      targetIzq = -velIzq;
      targetDer = velIzq;
    } else if (gatilloR2 > 25) {
      int velDer = map(gatilloR2, 25, 1023, 150, 255);
      targetIzq = velDer;
      targetDer = -velDer;
    }

    aplicarObjetivoMotores(targetIzq, targetDer, ahoraMs);
  } else {
    aplicarObjetivoMotores(0, 0, ahoraMs);
  }
}
