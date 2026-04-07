# Laboratorio 2 - Maderita Power

## Descripción

En este laboratorio se desarrolló un sistema de control para un **brazo robótico tipo retroexcavadora**, utilizando entradas analógicas y digitales para controlar su movimiento.

---

## Objetivo

Implementar el control de múltiples servomotores mediante:

- Señales PWM
- Lectura de potenciómetros
- Uso de botones e interrupciones

---

## Componentes del sistema

### Actuadores
- 3 servomotores:
  - Base (rotación)
  - Articulación 1
  - Articulación 2

### Entradas

- 2 botones → Control de la base (izquierda/derecha)
- 2 potenciómetros → Control de las articulaciones
- 2 botones de interrupción:
  - 🔄 **Reset:** Regresa el brazo a su posición inicial
  - ▶️ **Secuencia:** Ejecuta una rutina automática de movimiento

---

## Funcionamiento

- Los **potenciómetros** generan valores analógicos que se convierten en ángulos para los servos.
- Los **botones de la base** permiten rotar el brazo manualmente.
- Las **interrupciones** permiten ejecutar acciones prioritarias:
  - Resetear la posición
  - Ejecutar una secuencia predefinida

---

## Secuencia automática

La secuencia consiste en una serie de movimientos programados que simulan una acción típica de una retroexcavadora

