---
type: reference
status: inbox
---

``` mermaid
sequenceDiagram
    autonumber
    actor User as Usuario
    participant FE as Frontend
    participant API as API (Controlador)
    participant Domain as Dominio (Lógica de Negocio)
    participant Bus as Bus de Eventos (En Memoria)
    participant Audit as Listener de Auditoría
    participant DB as Base de Datos

    User->>FE: Clic en "Guardar Formulario"
    
    Note over FE: Genera X-Correlation-ID<br/>(Ej: abc-123)
    
    FE->>API: HTTP POST /api/recurso<br/>Header: X-Correlation-ID: abc-123
    
    Note over API: Extrae el ID y lo guarda<br/>en el contexto de la petición
    
    API->>Domain: Ejecutar caso de uso
    
    Domain->>DB: 1. Guarda entidad principal (Ej: Usuario)
    
    Note over Domain: El Dominio anota lo que pasó,<br/>sin saber de la auditoría.
    
    Domain->>Bus: 2. Despacha evento: EntidadActualizada<br/>(Se le adjunta el ID: abc-123)
    
    Bus-->>Audit: Captura el evento de forma asíncrona
    
    Note over Audit: Transforma el evento al<br/>formato JSON de auditoría
    
    Audit->>DB: Inserta en tabla `audit_logs`<br/>Incluye CorrelationID: abc-123
    
    API-->>FE: HTTP 200 OK
    FE-->>User: Muestra mensaje de éxito "Guardado"
```
