```mermaid
flowchart TD
    A["Login con Google (OAuth 2.0)"] --> B["Catálogo de inmuebles con filtros"]
    B --> C["Seleccionar inmueble"]
    C --> D["Crear contrato: arriendo o compraventa"]
    D --> E["Registrar partes: nombre, cédula y correo"]
    E --> F["El sistema genera un enlace privado por parte"]
    F --> G["Correo con Brevo: contrato en PDF adjunto y botón para firmar"]
    G --> H["La parte abre su enlace"]
    H --> I["Datos del firmante precargados"]
    I --> J{"¿Es su turno?"}
    J -->|No| K["Mensaje: le corresponde firmar a otra parte"]
    K --> H
    J -->|Sí| L["Seleccionar método de firma"]
    L --> M["Escribir con el teclado"]
    L --> N["Dibujar a pulso"]
    L --> O["Subir foto de la firma"]
    M --> P["Vista previa de la firma"]
    N --> P
    O --> P
    P --> Q{"¿Acepta las condiciones y confirma?"}
    Q -->|No| L
    Q -->|Sí| R["Firma registrada con evidencia: fecha, hora, IP y huella SHA-256"]
    R --> S{"¿Firmaron todas las partes?"}
    S -->|No| T["El turno pasa a la siguiente parte"]
    T --> H
    S -->|Sí| U["PDF final generado y bloqueado"]
    U --> V["Correo de cierre con el PDF firmado"]
    V --> W["Verificar integridad del contrato"]
```