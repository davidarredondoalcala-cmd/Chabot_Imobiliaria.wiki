```mermaid
flowchart TD
    A["Login con Google (OAuth 2.0)"] --> B["Catálogo de inmuebles con filtros"]
    B --> C["Seleccionar inmueble"]
    C --> D["Crear contrato: compraventa o arriendo"]
    D --> E["Registrar al firmante: nombre, cédula y correo"]
    E --> F["El sistema genera un enlace privado de firma"]
    F --> G["Correo con Brevo: contrato en PDF adjunto y botón para firmar"]
    G --> H["El comprador abre su enlace"]
    H --> I["Datos del firmante precargados"]
    I --> J["Seleccionar método de firma"]
    J --> K["Escribir con el teclado"]
    J --> L["Dibujar a pulso"]
    J --> M["Subir foto de la firma"]
    K --> N["Vista previa de la firma"]
    L --> N
    M --> N
    N --> O{"¿Acepta las condiciones y confirma?"}
    O -->|No| J
    O -->|Sí| P["Firma registrada con evidencia: fecha, hora, IP y huella SHA-256"]
    P --> Q["PDF final generado y guardado, contrato cerrado"]
    Q --> R["Correo de cierre con el PDF firmado"]
    R --> S["Verificar integridad del contrato"]
```