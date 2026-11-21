```mermaid
flowchart TD
    A["Login con Google (OAuth 2.0)"] --> B["Catálogo de inmuebles con filtros"]
    B --> C["Seleccionar inmueble"]
    C --> D["Detalle del inmueble con el historial de sus contratos"]
    D --> E["Crear contrato"]
    E --> F{"¿Tipo de contrato?"}
    F -->|Compraventa| G["Firmantes: Habitat Capital como vendedor y el comprador"]
    F -->|Arriendo| H["Firmantes: Habitat Capital como arrendador, el arrendatario y uno o más codeudores"]
    G --> I["Registrar nombre, cédula y correo de cada firmante"]
    H --> I
    I --> J["El sistema genera un enlace privado de firma por firmante"]
    J --> K["Correo con Brevo a cada firmante: contrato en PDF adjunto y botón para firmar"]
    K --> L["El firmante abre su enlace, en cualquier orden"]
    L --> M["Datos del firmante precargados"]
    M --> N["Seleccionar método de firma"]
    N --> O["Escribir con el teclado"]
    N --> P["Dibujar a pulso"]
    N --> Q["Subir foto de la firma"]
    O --> R["Vista previa de la firma"]
    P --> R
    Q --> R
    R --> S{"¿Acepta las condiciones y confirma?"}
    S -->|No, quiere cambiarla| N
    S -->|Sí| T["Firma registrada con evidencia: fecha, hora, IP y huella SHA-256"]
    T --> U{"¿Firmaron todos los firmantes?"}
    U -->|No| V["El contrato sigue en firma hasta que firmen los demás"]
    V --> L
    U -->|Sí| W["PDF final generado y guardado, contrato cerrado"]
    W --> X["Correo de cierre con el PDF firmado a todos los firmantes"]
    X --> Y["Verificar integridad del contrato"]
```