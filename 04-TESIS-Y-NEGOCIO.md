# Contexto de Tesis y Modelo de Negocio

Este documento sirve doble propósito: base teórica para el proyecto académico y plan estratégico para el producto comercial.

---

## PARTE A: Contexto Académico (Tesis)

### 1. Título Tentativo
*Implementación de Algoritmos de Variación Estocástica y Generación de Lenguaje Natural (NLG) para la Humanización de Comunicaciones Automatizadas.*

### 2. Marco Teórico y Justificación
La automatización tradicional ("Cron Jobs") es determinista y predecible, lo que genera rechazo en interacciones sociales (el efecto "Valle Inquietante" en la comunicación). Este proyecto propone resolverlo mediante:

#### A. Algoritmos de Programación Estocástica (Stochastic Scheduling)
En lugar de $t = constante$, implementamos una variable aleatoria $t$ con distribución uniforme dentro de un intervalo definido por el usuario:
$$t \sim U(T_{min}, T_{max})$$
Esto simula la variabilidad cognitiva humana al realizar tareas rutinarias.

#### B. Variabilidad Semántica vía NLG (Natural Language Generation)
Utilizamos Modelos de Lenguaje (LLMs) con parámetros de **Temperature Sampling** ajustados ($0.7 - 0.9$) para introducir entropía en la generación de texto. El sistema no solo "reemplaza sinónimos", sino que reestructura sintácticamente la oración manteniendo la intención semántica original (Intention Preservation).

### 3. Hipótesis
"La introducción de variabilidad temporal y semántica en mensajes automatizados aumenta la tasa de respuesta y la percepción de autenticidad por parte del receptor en comparación con la automatización determinista estática."

### 4. Referencias Clave (Para búsqueda bibliográfica)
*   *Human-Computer Interaction (HCI) in Automated Systems.*
*   *Turing Test considerations in daily communications.*
*   *Stochastic modeling in task scheduling.*

---

## PARTE B: Modelo de Negocio (Comercial)

### 1. Propuesta de Valor
HumanTouch permite a los usuarios mantener y nutrir sus redes de contactos (networking, familia, clientes) sin invertir tiempo diario, eliminando la culpa de "olvidar escribir" y el miedo a "parecer un robot".

### 2. Segmentos de Cliente
1.  **Networkers / Ventas:** Agentes inmobiliarios, reclutadores, vendedores que necesitan mantener "calientes" a sus leads sin parecer spam.
2.  **Expatriados / Ocupados:** Personas que quieren saludar a su familia en otra zona horaria diariamente pero su rutina se lo impide.
3.  **Líderes de Comunidad:** Para enviar recordatorios o saludos a miembros de equipo de forma personalizada.

### 3. Modelo de Monetización (SaaS)
*   **Freemium:** 1 mensaje recurrente, sin IA de variación (o muy limitada).
*   **Pro (Suscripción Mensual):** 
    *   Mensajes ilimitados.
    *   **Cuota de Créditos IA:** Asignación mensual de tokens (ej. 100 variaciones/mes) para la generación de mensajes. Visualizable en el Dashboard.
    *   Ventanas de Tiempo avanzadas.
    *   IA con "Personalidades" (ej. Formal, Cariñoso, Gen Z).
*   **Enterprise:** API Access para integración con CRMs.

### 4. Roadmap de Producto
*   **Fase 1 (MVP):** App Móvil, WhatsApp Agent, Variación básica de texto.
*   **Fase 2:** Integración de voz (notas de voz sintetizadas con IA clonada).
*   **Fase 3:** Análisis de sentimiento de las respuestas para pausar la automatización si el receptor responde negativamente (Safety Brake).
