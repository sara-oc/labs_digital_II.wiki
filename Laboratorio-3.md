# Laboratorio: Sistema de Adquisición de Señal con ESP32

## Descripción

Este laboratorio consiste en el diseño e implementación de un sistema de adquisición de señal analógica en tiempo real utilizando un microcontrolador ESP32. El sistema permite capturar la señal de un sensor de temperatura LM35, digitalizarla mediante el ADC interno y aplicar diferentes técnicas de filtrado digital para mejorar la calidad de la señal.

Los datos adquiridos se visualizan en tiempo real a través del teriminal de Thonny y se almacena en un archivo `.txt` en la memoria interna del ESP32 para análisis posterior.

---

## Objetivos

* Implementar un sistema de adquisición de datos en tiempo real.
* Configurar el ADC del ESP32 a 12 bits.
* Controlar la frecuencia de muestreo mediante Timer hardware.
* Aplicar filtros digitales:

  * Promedio móvil
  * Mediana
  * Exponencial (IIR)
* Almacenar los datos en memoria interna.

---

## Componentes Utilizados

* ESP32
* Sensor de temperatura LM35
* LED indicador
* Resistencia (220Ω – 330Ω)
* Protoboard y cables

---

## Conexión del Circuito

### 🔹 LM35

* VCC → 3.3V
* GND → GND
* OUT → GPIO 34

### 🔹 LED

* GPIO 2 → Resistencia → LED → GND

---

## Conceptos Clave

### Frecuencia de muestreo (Fs)

Número de muestras tomadas por segundo.

### Periodo de muestreo (Ts)

Ts = 1/Fs

### Timer Hardware

Permite ejecutar la adquisición de datos a intervalos precisos sin depender de retardos por software.

### Filtrado Digital

Se implementan filtros en cascada para mejorar la calidad de la señal:

* Promedio móvil → reduce ruido
* Mediana → elimina picos
* Exponencial → suaviza la señal

---

## Funcionamiento del Sistema

1. El usuario configura:

   * Frecuencia de muestreo
   * Cantidad y tipo de filtros

2. Se inicia una cuenta regresiva.

3. El Timer hardware:

   * Toma muestras del ADC periódicamente

4. En el bucle principal:

   * Se procesan los datos
   * Se aplican filtros en cascada
   * Se imprimen resultados
   * Se almacenan en archivo `.txt`

---

## 💾 Almacenamiento de Datos

Los datos se guardan en la memoria interna del ESP32 en un archivo:

```
datos.txt
```

Formato:

```
cruda,filtrada
25.34,24.80
25.50,25.10
```

---

## ⚠️ Problemas Encontrados

* Ruido en la señal del ADC
* Lecturas inestables del LM35
* Limitaciones del Timer en MicroPython

---

## Soluciones Implementadas

* Uso de filtros digitales
* Implementación de Timer hardware
* Uso de variables bandera para sincronización
* Separación de adquisición y procesamiento

---

## Resultados

Se logró:

* Estabilizar la señal del sensor
* Implementar filtrado configurable
* Controlar la frecuencia de muestreo
* Almacenar datos correctamente


