# 1. Contexto del Trabajo

## 1.1 Problemática

La gestión de contratos de arriendo y compraventa de inmuebles en Colombia sigue dependiendo, en buena parte, de trámites presenciales y en papel: imprimir el contrato, firmarlo a mano, escanearlo o llevarlo físicamente a la inmobiliaria o a una notaría, y repetir ese proceso con cada una de las partes involucradas. Esto genera demoras, dificulta el seguimiento del estado real del acuerdo (¿ya firmaron todos?, ¿quién falta?) y deja evidencia dispersa y fácil de perder o alterar.

Para una inmobiliaria que administra muchos inmuebles, el problema se multiplica: debe mantener actualizado su catálogo, atender consultas de posibles clientes, preparar cada contrato y coordinar la disponibilidad de varias personas para firmar (en un arriendo, además de la inmobiliaria y el arrendatario, pueden firmar uno o más codeudores), todo con herramientas separadas y mucho trabajo manual.

El contrato en sí no necesita imprimirse: se revisa y se firma completo dentro del navegador. Lo único que puede involucrar papel, de forma opcional, es la firma de la propia persona cuando elige subir la foto de una firma que ya tenía hecha de antes. Las otras dos modalidades (escrita con el teclado y dibujada a mano en el navegador) no requieren papel en ningún momento.

## 1.2 A quién está dirigido

- **La inmobiliaria**, que opera y administra la plataforma: gestiona el catálogo de inmuebles, crea los contratos y envía los enlaces de firma. Además es parte del contrato: firma como vendedora en una compraventa y como arrendadora en un arriendo.
- **Compradores, arrendatarios y codeudores**, que reciben por correo el contrato en PDF para su revisión previa y un enlace privado para firmarlo desde el navegador, sin necesidad de imprimirlo.
- **Personas interesadas en un inmueble**, que consultan el catálogo y el asistente virtual para encontrar propiedades.

## 1.3 Qué se va a realizar

Se desarrolló **Habitat Capital**, una plataforma web operada por la inmobiliaria que integra tres componentes:

1. **Catálogo de inmuebles** con filtros, y gestión de propiedades y de sus contratos por parte de la inmobiliaria.
2. **Módulo de firmas electrónicas**, que permite firmar contratos de compraventa y de arriendo directamente desde el navegador, sin necesidad de imprimirlos. Cada firmante firma con su propio enlace y en cualquier orden. El acuerdo se plasma en un PDF único que incluye el contrato completo, las firmas de cada parte y una evidencia técnica (fecha, hora, IP y huella SHA-256 encadenada) con base en la Ley 527 de 1999.
3. **Chatbot inmobiliario** para atender consultas sobre inmuebles.

El acceso a la plataforma se hace con una cuenta de Google (OAuth 2.0), y las notificaciones a los firmantes se envían por correo electrónico mediante Brevo.

Se trata de una **firma electrónica simple**, no de una firma digital certificada: la evidencia almacenada está preparada para migrar a un certificado digital si se requiere un mayor valor probatorio.

## 1.4 Funcionalidades relevantes

**Acceso**
- Inicio de sesión de la inmobiliaria mediante cuenta de Google (OAuth 2.0), sin necesidad de crear ni recordar una contraseña propia de la plataforma.

**Gestión de inmuebles (inmobiliaria)**
- Agregar inmuebles al catálogo con tipo (casa o apartamento), nombre, descripción, estado, ciudad, sector, dirección, barrio, linderos, habitaciones, baños, área en m², valor y, si está arrendado, vencimiento y día de pago.
- Catálogo con filtros que se aplican al instante y se combinan entre sí: habitaciones y baños (mínimo), área en m² (mínimo y máximo), rango de precio y estado.
- Subida de fotos de los inmuebles, validadas y redimensionadas automáticamente.
- Detalle del inmueble con su contrato vigente (tipo, fecha de firma y firmantes), el historial de contratos, y las opciones de ver el contrato, descargar el PDF y renovar el contrato.

**Firma electrónica de contratos**
- Contratos de compraventa y de arriendo, creados por la inmobiliaria a partir de un inmueble.
- Firmantes según el tipo de contrato: en una compraventa, la inmobiliaria (vendedora) y el comprador; en un arriendo, la inmobiliaria (arrendadora), el arrendatario y uno o más codeudores solidarios.
- Correo electrónico a cada firmante (enviado con Brevo) que indica su rol y el inmueble, adjunta el contrato completo en PDF para revisión previa e incluye un botón con el enlace privado para firmar.
- Identidad vinculada al contrato: al abrir el enlace, el nombre, la cédula y el correo del firmante ya aparecen precargados.
- Tres métodos de firma: escrita con el teclado (convertida a letra manuscrita, con tres fuentes a elegir: Caveat, Dancing Script y Great Vibes), dibujada a mano con el mouse, el touchpad o el dedo, y subida por foto o escaneo.
- Aceptación obligatoria de condiciones antes de firmar.
- Firma en cualquier orden: cada firmante puede firmar apenas recibe su enlace, y el contrato permanece en firma hasta que firman todos.
- Evidencia técnica por firma (fecha, hora, IP, navegador y huella SHA-256 encadenada) y verificación de integridad del acuerdo.
- Generación del PDF final en el servidor, con anexo de evidencia, que se guarda al cerrarse el acuerdo; el sistema no admite más firmas una vez cerrado.
- Al cerrarse el acuerdo, envío automático de un segundo correo (con Brevo) a los firmantes que avisa que el contrato fue firmado por todas las partes, adjunta el PDF definitivo y ofrece un botón para verificar la integridad criptográfica del contrato.

**Asistente virtual**
- Chatbot disponible en toda la plataforma, que entiende modismos y expresiones de dinero colombianas ("palos", "2 y medio", "800 mil").
- Consulta el catálogo de inmuebles y muestra tarjetas de propiedades con acceso directo a WhatsApp para agendar visitas o hablar con un asesor.