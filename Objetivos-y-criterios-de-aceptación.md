# Objetivos y criterios de aceptación

## Objetivo General
Diseñar e implementar un sistema 100% digital para la gestión de préstamos de consumo, escalable y que optimice los indicadores KPI's, reduzca el tiempo de aprobación (SLA) y que revolucione la experiencia de autoatención del cliente mediante canales web disponibles 24/7.


## Objetivos Específicos

### Campaña digital
- Implementar modelos de preaprobación masiva basados en modelos de scoring.
- Notificar a clientes potenciales mediante campañas digitales por canales según clientes objetivo.

### Simulación de crédito
- Desarrollar un simulador interactivo y atractivo que permita al cliente ajustar monto, plazo y cuotas.
- Mostrar las condiciones de forma clara antes de la solicitud.

### Solicitud en línea
- Capturar antecedentes del cliente mediante formularios digitales. 
- Incorporar validación automática de reglas de admisibilidad para filtrar solicitudes inválidas.

### Evaluación de riesgo
- Integrar un modelo scoring con fuentes internas y externas (DICOM, Cámara de Comercio de Santiago).
- Automatizar la decisión de aprobación o rechazo según políticas de riesgo.

### Firma de documentos
- Implementar firma digital avanzada, validada con biometría facial y Clave Única.
- Almacenar documentos firmados en la carpeta digital y enviarlos al cliente.

### Activación de préstamos
- Registrar automáticamente la operación en el sistema de la institución.
- Validar la evidecia de las etapas previas para continuar con la activación.
 
### Desembolso
- Transferir los fondos aprobados a la cuenta bancaria del cliente en línea y 24/7.

### Cobranza digital
- Incluir recordatorios de vencimientos futuros y atrasos por canales digitales (SMS, email, whatsapp), para evitar morosidad.

### Pago de cuotas
- Permitir el pago en línea mediante plataformas (Webpay, Transbank,...).
- Informar el pago al sistema core y al cliente.

### Seguridad y cumplimiento
- Proteger los datos personales del cliente mediante el cifrado y la autenticación.
- Cumplir normativas de protección de datos y estándares legales locales.

## Criterios de Éxito

### Campaña digital
- El sistema debe permitir cargar y ejecutar modelos de scoring que permitan preseleccionar clientes.
- Se deben poder enviar notificaciones via medios digitales (email, whatsapp, sms, etc) a por lo menos un 80% de los clientes preseleccionados en un plazo de 48 horas.

### Simulación de crédito
- El simulador debe cargar los resultados en un tiempo no mayor a 5 segundos
- Debe permitir ajustar en tiempo real el monto y el plazo, calculando inmediatamente el nuevo valor de las cuotas a pagar y la tasa de interés correspondiente.
- Debe validar que los datos ingresados se encuentran dentro de rangos predefinidos y mostrados al usuario (ej: monto mínimo y máximo, cantidad de cuotas, fecha del primer pago).

### Solicitud en línea
- El formulario debe ser capaz de capturar y validar datos personales (rut, email, teléfono, etc.) en tiempo real.
- Las solicitudes inválidas deben rechazarse automáticamente e informar al usuario por medio de la misma página.

### Evaluación de riesgo
- El sistema debe consultar a las fuentes en un tiempo no mayor a 10 segundos.
- El modelo de scoring debe entregar un puntaje automáticamente, y una decisión basada en este, según las políticas definidas.
- Los casos que requieran revision manual (por ejemplo, casos borde) deben ser menos del 20% del total.

### Firma de documentos
- Los documentos deben generarse de manera automática, con los datos del cliente y condiciones del contrato.
- La firma digital debe validarse mediante Clave Unica o biometría facial, en un plazo menor a 5 minutos en el caso de la biometría facial.
- Todos los documentos necesarios deben almacenarse digitalmente y ser enviados de manera automática al cliente por medio de email.
- Cada documento debe contar con un identificador único que valide su veracidad.

### Activación de préstamos
- El préstamo deberá activarse solo si se verifica toda la evidencia otorgada por el cliente en las etapas previas.
- El sistema debe registrar automáticamente la operación, sin niguna intervención manual.
- El registro debe tardar no más de un minuto después de firmados los documentos por el cliente.

### Desembolso
- Todos los préstamos aprobados deben transferirse la cuenta indicada por el cliente en un plazo menor a 10 minutos tras terminado el trámite.
- El sistema debe enviar una confirmación al cliente al momento de realizarse la transferencia de los fondos.

### Cobranza digital
- El sistema debe enviar automáticamente un mínimo de 3 recordatorios de pago (en caso de no estar ya realizado), por ejemplo, la semana anterior, el día anterior, y el día del vencimiento de la cuota.
- Debe enviarse automáticamente un aviso de atraso 1 día luego de la fecha de vencimiento.

### Pago de cuotas
- El cliente debe ser capaz de pagar por medios digitales como Webpay o Transbank
- Los pagos deben procesarse en tiempo real y el saldo pendiente debe verse actualizado inmediatamente tras realizado un pago.
- El sistema debe enviar automáticamente un comprobante de pago por medio de email.

### Seguridad y cumplimiento
- Todos los datos personales deben estar cifrados en tránsito y reposo, y en cumplimiento con las leyes aplicables.
- El sistema debe requerir autenticación via clave o biometría para acceder a información personal sensible.
- Todo acceso o modificación de datos debe quedar registrada en un log. 


