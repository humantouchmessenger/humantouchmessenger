# HumanTouch: Visión del Proyecto

## 1. Introducción
**HumanTouch** es una plataforma de automatización de mensajería inteligente diseñada para cerrar la brecha entre la conveniencia de la automatización y la autenticidad de la interacción humana. A diferencia de los bots tradicionales o las herramientas de marketing masivo, HumanTouch se centra en relaciones personales y mensajes "uno a uno" que parecen, se sienten y se comportan como si fueran escritos manualmente por el usuario.

## 2. El Problema
La automatización actual de mensajes sufre de dos problemas principales que destruyen la percepción de autenticidad:
1.  **Patrones Temporales Rígidos:** Un mensaje de "Buenos días" que llega exactamente a las 08:00 AM todos los días es claramente un bot.
2.  **Repetición de Contenido:** El mismo texto ("Hola, espero que estés bien") enviado repetidamente pierde su significado emocional y revela la automatización.

## 3. Nuestra Solución
HumanTouch introduce dos conceptos clave para resolver esto:

### A. Ventanas de Tiempo Estocásticas (Humanización Temporal)
En lugar de programar un mensaje a una hora fija ($T$), el usuario define una **Ventana de Humanización** ($T_{inicio}$, $T_{fin}$).
El sistema elige un momento pseudo-aleatorio ($t$) dentro de esa ventana cada día:
$$t \in [T_{inicio}, T_{fin}]$$
Esto asegura que el mensaje llegue un día a las 08:03 AM y al siguiente a las 08:15 AM, imitando la variabilidad natural de la rutina humana.

### B. Mutación de Contenido vía IA (Humanización Semántica)
El usuario define un "Mensaje Base" o una "Intención". El motor de IA (integrado vía LLM) utiliza este mensaje base para generar variaciones sutiles diarias, manteniendo el núcleo del mensaje pero cambiando la forma.

*   **Mensaje Base:** "Buenos días mamá, ¿cómo amaneciste?"
*   **Día 1 (IA):** "Hola ma, buenos días. ¿Qué tal descansaste?"
*   **Día 2 (IA):** "¡Buen día madre! Espero que tengas una linda mañana."
*   **Día 3 (IA):** "Buenos días, ¿todo bien por allá?"

## 4. Canales Soportados
La arquitectura está diseñada para ser agnóstica al canal, soportando actualmente:
*   Email
*   Telegram
*   WhatsApp

## 5. Objetivos
1.  **Comercial:** Crear una herramienta SaaS rentable para profesionales (networking) y usuarios personales que desean mantener relaciones sin la carga cognitiva diaria.
2.  **Académico (Tesis):** Demostrar cómo los algoritmos de variación estocástica y NLG (Natural Language Generation) mejoran la percepción de "presencia humana" en comunicaciones digitales.
