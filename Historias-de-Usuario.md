# 2. Historias de Usuario

## 2.1 Autenticación

*Como* **inmobiliaria***, quiero* **iniciar sesión con mi cuenta de Google***, para* **entrar rápido y de forma segura, sin crear ni recordar otra contraseña***.*

**Criterios de aceptación:**

- El login se realiza mediante Google OAuth 2.0.

- El sistema toma el nombre y el correo verificados por Google para asociarlos a la sesión.

- No se almacena ninguna contraseña propia de la plataforma.

## 2.2 Inmuebles y contratos

*Como* **inmobiliaria***, quiero* **ver en el detalle de cada inmueble su contrato vigente y el historial de contratos***, para* **saber en qué estado está cada propiedad sin buscar en otro lado***.*

**Criterios de aceptación:**

- El detalle muestra el contrato vigente con su tipo, la fecha de firma y los firmantes.

- El detalle muestra el historial de contratos anteriores del inmueble.

- Desde el contrato vigente se puede ver el contrato, descargar su PDF y renovar el contrato.

- Para un inmueble arrendado se muestran el valor mensual, el vencimiento del contrato y el día de pago.

## 2.3 Creación y envío del contrato

*Como* **inmobiliaria***, quiero* **crear un contrato de compraventa o de arriendo sobre un inmueble y registrar a los firmantes***, para* **enviarlo a firma sin tener que imprimirlo***.*

**Criterios de aceptación:**

- El contrato se crea siempre sobre un inmueble del catálogo, como compraventa o como arriendo.

- En una compraventa firman la inmobiliaria (vendedora) y el comprador.

- En un arriendo firman la inmobiliaria (arrendadora), el arrendatario y uno o más codeudores solidarios; el formulario permite agregar otro codeudor.

- De cada firmante se registran el nombre, la cédula (de 6 a 10 dígitos) y el correo, y esos datos quedan vinculados al contrato.

- Los datos del contrato se guardan como una copia que no cambia; si se alteran después, el sistema lo detecta.

- El sistema genera un enlace privado de firma distinto para cada firmante.

*Como* **firmante (comprador, arrendatario o codeudor)***, quiero* **recibir un correo con el contrato adjunto y un enlace para firmarlo***, para* **revisarlo con calma antes de firmar***.*

**Criterios de aceptación:**

- El correo se envía automáticamente con Brevo a cada firmante.

- El correo indica el rol de la persona (por ejemplo, Comprador), el tipo de contrato y el inmueble.

- El contrato completo va adjunto como archivo PDF para revisión previa.

- El correo incluye un botón con el enlace privado de firma y, como alternativa, el enlace en texto para copiarlo.

## 2.4 Firma

*Como* **firmante***, quiero* **que mis datos (nombre, cédula y correo) aparezcan ya cargados al abrir mi enlace***, para* **firmar con mi identidad vinculada al contrato sin volver a escribirla***.*

**Criterios de aceptación:**

- Al abrir el enlace se muestran el nombre, la cédula y el correo del firmante, marcados como "datos precargados".

- El nombre que aparecerá en la firma puede ajustarse antes de firmar.

- Un enlace solo permite firmar a la persona a la que fue enviado.

*Como* **firmante***, quiero* **poder firmar apenas reciba mi enlace, sin esperar a que firmen los demás***, para* **no depender de la disponibilidad de otras personas***.*

**Criterios de aceptación:**

- Los firmantes pueden firmar en cualquier orden.

- Cada firmante puede firmar en un momento distinto, sin estar conectado al mismo tiempo que los demás.

- Una persona no puede firmar dos veces el mismo contrato.

- Mientras falten firmas, el contrato permanece en estado "en firma".

*Como* **firmante***, quiero* **escribir mi nombre y que el sistema lo convierta en una firma manuscrita***, para* **firmar rápido desde el celular sin dibujar nada***.*

**Criterios de aceptación:**

- El campo permite ingresar el nombre completo o el texto que la persona quiera usar como firma.

- El texto se muestra en una tipografía manuscrita y la vista previa se actualiza mientras se escribe.

- El usuario puede elegir entre tres estilos de letra: Caveat, Dancing Script y Great Vibes.

- El resultado se guarda como imagen PNG con fondo transparente, lista para insertarse en el PDF.

*Como* **firmante***, quiero* **dibujar mi firma con el mouse, el dedo o el touchpad***, para* **firmar de forma similar a como lo haría en papel***.*

**Criterios de aceptación:**

- El área de dibujo permite limpiar todo o deshacer el último trazo antes de confirmar.

- El trazo se ve fluido, gracias al suavizado de línea.

- Funciona correctamente en pantallas táctiles, con mouse y con touchpad.

- Si no hay ningún trazo, no se permite firmar.

- Al confirmar, la firma se exporta como imagen PNG con fondo transparente.

*Como* **firmante***, quiero* **subir una foto o un escaneo de mi firma***, para* **usar la firma que ya tengo en vez de crear una nueva***.*

**Criterios de aceptación:**

- El sistema acepta solo imágenes PNG o JPG y rechaza otros formatos.

- El tamaño máximo del archivo es de 5 MB.

- El sistema quita o aclara el fondo de la imagen, y el usuario puede ajustar la tolerancia con un control deslizante.

- Se muestra una vista previa de cómo quedará la firma, con la opción de reemplazar la imagen.

*Como* **firmante***, quiero* **ver una vista previa de mi firma antes de confirmarla***, para* **estar seguro de que quedará como espero antes de que sea definitiva***.*

**Criterios de aceptación:**

- Se muestra la firma tal como quedará en el contrato.

- La firma no se registra en el sistema hasta que el usuario confirma.

*Como* **firmante***, quiero* **que el sistema me obligue a aceptar las condiciones antes de firmar***, para* **no firmar "a ciegas" un acuerdo que no leí***.*

**Criterios de aceptación:**

- El botón de firmar permanece deshabilitado hasta que la persona marca la casilla de aceptación de condiciones.

- Si se intenta firmar sin aceptar las condiciones, el sistema rechaza la firma.

- La aceptación queda registrada como la declaración de voluntad del firmante.

## 2.5 Cierre, PDF y verificación

*Como* **inmobiliaria o firmante***, quiero* **que el contrato quede cerrado cuando todos los firmantes hayan firmado***, para* **tener la certeza de que nadie puede modificarlo después***.*

**Criterios de aceptación:**

- Al registrarse la última firma, el sistema genera el PDF final en el servidor.

- El PDF incluye el contrato completo, las firmas de cada firmante y un anexo con la evidencia técnica.

- Una vez cerrado, el sistema rechaza cualquier intento de firmar.

- El PDF cerrado se guarda y las descargas posteriores entregan siempre el mismo archivo.

*Como* **firmante***, quiero* **recibir por correo el PDF final firmado***, para* **tener un respaldo del acuerdo sin tener que entrar a la plataforma***.*

**Criterios de aceptación:**

- El correo se envía automáticamente con Brevo a todos los firmantes apenas el contrato queda cerrado.

- El correo avisa que el contrato fue firmado por todas las partes.

- El PDF definitivo va adjunto.

- El correo incluye un botón para verificar la integridad criptográfica del contrato.

*Como* **inmobiliaria o firmante***, quiero* **verificar que el contrato y las firmas no han sido alterados***, para* **contar con evidencia confiable de su validez***.*

**Criterios de aceptación:**

- Por cada firma se registran la fecha y hora, la IP, el navegador, el método de firma y una huella SHA-256 encadenada con la anterior.

- La verificación recalcula todas las huellas y responde si el acuerdo está íntegro o no.

- Si el contrato o cualquier firma fue alterado, la verificación lo indica.

- La evidencia respalda el acuerdo como firma electrónica simple conforme a la Ley 527 de 1999.

*Como* **inmobiliaria o firmante***, quiero* **ver en qué estado está el proceso de firma***, para* **saber si falta que alguien firme o si ya puedo dar el negocio por cerrado***.*

**Criterios de aceptación:**

- El contrato muestra su estado: en firma o firmado.

- El estado cambia automáticamente según las firmas registradas, sin intervención manual.