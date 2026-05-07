# Laboratorio 4 - BOO game!

## Descripción del Proyecto

BOO! es un videojuego arcade desarrollado en MicroPython para una ESP32 utilizando una pantalla OLED SSD1306 I2C de 128x64 píxeles, tres pulsadores y un buzzer pasivo. El jugador controla un fantasma que debe esquivar diferentes obstáculos mientras el juego aumenta progresivamente su dificultad.

El proyecto fue diseñado con el objetivo de aplicar conceptos de:

* Programación embebida
* Manejo de periféricos en ESP32
* Comunicación I2C
* Generación de sonido por PWM
* Diseño de videojuegos básicos
* Manejo de estados y lógica de juego

---

## Hardware Utilizado

* ESP32
* Pantalla OLED SSD1306 128x64 I2C
* 3 pulsadores
* Buzzer pasivo
* Protoboard y resistencias

---

## Modos de Juego

### Clásico

El juego inicia a velocidad moderada y la dificultad aumenta progresivamente con el tiempo.

### Contrarreloj

El jugador dispone de 30 segundos para obtener la mayor puntuación posible antes de que el tiempo termine.

### Hardcore

El juego inicia a alta velocidad y la dificultad aumenta mucho más rápido que en el modo clásico.

---

## Mecánica del Juego

El jugador controla un fantasma que:

* Se mueve verticalmente usando los botones
* Permanece fijo horizontalmente
* Tiene un efecto de flotación para simular vuelo

Los obstáculos se desplazan desde la derecha hacia el jugador y pueden ser:

* Murciélagos animados
* Lápidas de diferentes tamaños y formas

Cada obstáculo esquivado aumenta el puntaje del jugador.

---

## Interfaz Visual

La pantalla OLED amarillo/azul fue dividida en dos secciones:

### Zona Superior amarilla (HUD)

Muestra:

Puntaje
Tiempo restante o transcurrido

### Zona Inferior azul (Juego)

Contiene:

El fantasma
Obstáculos
Suelo del escenario

Se añadió una línea divisoria para separar visualmente ambas áreas.

---

## Sistema de Audio

El buzzer utiliza PWM para generar:

* Música de fondo
* Sonidos de colisión
* Retroalimentación sonora del menú

La música se reproduce dinámicamente durante la partida y se pausa correctamente al entrar al menú de pausa.

---

## Sistema de Pausa

El juego incluye un menú de pausa controlado con el botón Enter:

* Continuar
* Salir al menú principal

El estado del juego se conserva al continuar la partida.

---

## Conclusión

Este proyecto permitió integrar múltiples periféricos de la ESP32 en una aplicación interactiva y dinámica, combinando electrónica, programación y diseño de videojuegos en un sistema embebido de bajo costo. El resultado final es un juego completamente funcional con gráficos, sonido, menús y diferentes modos de dificultad ejecutándose en tiempo real sobre hardware limitado.