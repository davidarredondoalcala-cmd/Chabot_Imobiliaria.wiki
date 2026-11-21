<html>
<body>
<!--StartFragment--><html><head></head><body><h1>3. Requerimientos No Funcionales</h1>
<p>Se listan agrupados por atributo de calidad y, dentro de cada atributo, ordenados de mayor a menor prioridad. Los valores marcados como "objetivo referencial" son metas de diseño que pueden ajustarse tras las pruebas.</p>

Requerimiento no funcional | Atributo de calidad | Prioridad
-- | -- | --
El inicio de sesión debe realizarse mediante Google OAuth 2.0, sin almacenar contraseñas propias de la plataforma. | Seguridad | Alta
Cada firmante debe firmar con un enlace privado cuyo token sea aleatorio (32 bytes), único e intransferible; el enlace solo permite firmar a la persona a la que fue enviado. | Seguridad | Alta
La información debe viajar cifrada mediante HTTPS y almacenarse en una base de datos con cifrado en reposo (MongoDB Atlas). | Seguridad | Alta
El servidor debe rechazar las firmas repetidas de un mismo firmante y cualquier intento de firmar después del cierre del acuerdo. | Seguridad / Integridad | Alta
Cada firma debe quedar asociada a su contrato con fecha y hora (UTC), IP, navegador, método de firma y una huella SHA-256 encadenada con la firma anterior. | Seguridad / Integridad | Alta
Cualquier alteración del contrato o de una firma debe ser detectable mediante la verificación de integridad, que recalcula todas las huellas. | Seguridad / Integridad | Alta
Una vez cerrado el acuerdo, el PDF final debe guardarse en el servidor y no volver a generarse; toda descarga posterior debe entregar exactamente el mismo archivo. | Seguridad / Integridad | Alta
En la firma por foto, el sistema debe validar que el archivo sea una imagen PNG o JPG real, con un tamaño máximo de 5 MB. | Seguridad | Media
El sistema debe permitir que los firmantes firmen en cualquier orden y en momentos distintos, sin estar conectados al mismo tiempo. | Disponibilidad | Alta
El PDF final debe almacenarse de forma que sobreviva a los reinicios y despliegues del servidor. | Disponibilidad / Persistencia | Media
El trazo en el área de firma manual debe mostrarse sin retraso perceptible con touch, mouse y touchpad (objetivo referencial: menos de 100 ms entre el movimiento y su aparición en pantalla). | Rendimiento / Usabilidad | Alta
El PDF final debe generarse automáticamente en el servidor en menos de 10 segundos tras la última firma (objetivo referencial). | Rendimiento | Media
El sistema debe enviar automáticamente los correos del proceso (invitación a firmar con el contrato adjunto, y aviso de cierre con el PDF firmado a todos los firmantes) en un tiempo razonable tras el evento que los origina. | Fiabilidad | Media
El flujo de firma debe poder completarse en una sola página, en español, por personas sin conocimientos técnicos. | Usabilidad | Alta
La interfaz de firma debe ser utilizable desde celular, tableta y computador. | Usabilidad / Compatibilidad | Media
La firma debe incrustarse en el PDF como imagen PNG de tamaño uniforme y fondo transparente, para que se vea igual en cualquier dispositivo y visor de PDF. | Compatibilidad / Portabilidad | Media
El PDF final debe incluir un anexo con la evidencia técnica de cada firmante y la huella del contrato. | Trazabilidad / Auditabilidad | Media
El módulo debe soportar distintos tipos de contrato (compraventa y arriendo) y un número variable de firmantes (por ejemplo, varios codeudores), de forma que agregar un tipo nuevo o más firmantes no requiera cambios estructurales. | Mantenibilidad / Escalabilidad | Media
El sistema debe escalar a un mayor número de contratos en firma simultáneamente sin degradar el tiempo de respuesta (objetivo referencial: 50 contratos simultáneos con respuestas de menos de 2 segundos). | Escalabilidad | Baja

</body></html><!--EndFragment-->
</body>
</html>