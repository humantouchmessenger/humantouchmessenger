# Arquitectura Técnica - HumanTouch

## 1. Visión General de la Arquitectura
HumanTouch utiliza una arquitectura de **Microservicios Orientada a Eventos**. Esto permite escalar los agentes de mensajería (WhatsApp, Telegram) independientemente del núcleo de lógica de negocio.

### Stack Tecnológico
*   **Backend:** .NET 8 (C#)
*   **Frontend Web:** React (Vite) + Tailwind CSS
*   **Frontend Móvil:** React Native (Expo)
*   **Base de Datos:** PostgreSQL (Principal), Redis (Caché/Distributed locks para el dispatcher)
*   **Mensajería/Eventos:** RabbitMQ (Para desacoplar el Dispatcher de los Agentes)
*   **IA:** Integración con proveedores LLM (OpenAI/Anthropic/Local) vía `HT.Services.AIGeneration`
*   **Contenedores:** Docker & Docker Compose

## 2. Diagrama de Flujo de Datos
El siguiente diagrama muestra el ciclo de vida de un mensaje programado:

```mermaid
sequenceDiagram
    participant User as Usuario (App/Web)
    participant API as API Gateway
    participant Sched as Scheduling Service
    participant Subs as Subscription Service
    participant Dispatch as Dispatch Engine
    participant AI as AI Generation Service
    participant Bus as Message Bus (RabbitMQ)
    participant Agent as Agent (WA/Telegram)

    User->>API: 1. Crear Mensaje (Msg Base + Ventana Hora)
    API->>Sched: 2. Guardar Itinerario
    Note over Sched: Calcula próxima ejecución aleatoria<br/>dentro de la ventana [T_inicio, T_fin]
    
    Sched->>Dispatch: 3. Trigger Event (Solo IDs)
    
    Note over Dispatch: El evento es "delgado",<br/>necesita hidratar datos.
    
    Dispatch->>Sched: 4. GetMessageDetails(MsgId)
    Sched-->>Dispatch: Retorna: "Hola mamá" + Config IA
    
    Dispatch->>Subs: 5. CheckAIQuota(UserId)
    Subs-->>Dispatch: Quota OK
    
    Dispatch->>AI: 6. Solicitar Variación del Mensaje
    AI-->>Dispatch: 7. Retorna Mensaje Variado ("Buen día madre")
    
    Dispatch->>Bus: 8. Publicar Evento: SendMessageCommand
    
    par Parallel Processing
        Bus->>Agent: 9. Consumir Evento
    end
    
    Agent->>Agent: 10. Adaptar a protocolo (ej. WhatsApp API)
    Agent->>User: 11. Confirmación de Envío
```

## 3. Descripción de Servicios

### Core Services
*   **HT.Services.ApiGateway:** Puerta de entrada (YARP o Ocelot). Maneja autenticación (JWT) y ruteo.
*   **HT.Services.Identity:** Gestión de usuarios y roles.
*   **HT.Services.Scheduling:** El "reloj" del sistema. No envía mensajes, solo dispara eventos de "Es hora". Maneja la lógica de la ventana de tiempo aleatoria.
*   **HT.Dispatch.Engine:** El cerebro orquestador. Recibe la señal del Scheduler, llama a la IA para mutar el contenido, y decide a qué cola de RabbitMQ enviar el trabajo.
*   **HT.Services.AIGeneration:** Abstracción sobre la API de LLM. Maneja prompts de sistema para mantener la personalidad del usuario.

### Agents (Los "Brazos")
Son workers ligeros que escuchan colas específicas.
*   **HT.Agents.WhatsApp:** Conecta con proveedores como Twilio o Meta Business API.
*   **HT.Agents.Telegram:** Usa la API de Bot de Telegram.
*   **HT.Agents.Email:** Usa SMTP o servicios como SendGrid.

### Common
*   **HT.Common.Contracts:** DTOs, Enums y Definiciones de Eventos compartidos. Crítico para mantener la coherencia entre microservicios.

## 4. Base de Datos (Estructura Clave)
*   `Users`: Perfiles.
*   `Schedules`: Configuración recurrente (ej. "Todos los días entre 8-9am").
*   `MessageLogs`: Historial de lo que realmente se envió (el texto mutado) para auditoría.
