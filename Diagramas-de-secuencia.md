## **1. HU001: Evaluación de Riesgo**
Al momento de intentar hacer una solicitud de préstamo, se gatilla un proceso evaluativo en el *background*, en donde se le asigna un puntaje al cliente considerando sus antecedentes financieros. Dependiendo si ese puntaje logra sobrepasar el umbral de aprobación, correspondientes a las políticas riesgo, es que la evaluación arroja un resultado de aprobado o rechazado.

<img width="1500" height="500" alt="Diagrama en blanco" src="https://github.com/user-attachments/assets/67fa967e-d731-41d4-a096-25ca5b84285d" />

## **2. HU002: Solicitud de Préstamo**
Una vez satisfecho con la simulación de crédito realizada, el cliente puede formalizar sus intenciones a través de una solicitud de préstamo, que es en base a la simulación realizada. Si la evaluación de riesgo es aprobada, se despliega un contrato que debe ser firmado por el cliente, luego se notifica al cliente y al banco sobre la solicitud de préstamo exitosa. De lo contrario, se notifica al cliente que su solicitud fue rechazada.

<img width="1700" height="800" alt="Diagrama en blanco" src="https://github.com/user-attachments/assets/2e1c74ce-b8b2-4be3-a61e-33342ebff3c0" />

## **3. HU003: Registro de Pago**
Una vez el préstamo está vigente, el cliente puede empezar a pagar las cuotas correspondientes a la deuda generada por el préstamo. Dicho pago puede ser rechazado o aprobado. Si es aprobado entonces se envía el comprobante al cliente.

<img width="1700" height="700" alt="Diagrama en blanco" src="https://github.com/user-attachments/assets/11a80ff0-7e02-4909-ab07-a2dbe8d73a40" />

## **4. HU:004 Desembolso del Préstamo**
Cuando el banco asociado al cliente recibe la notificación de la solicitud de préstamo, su sistema crea la orden de desembolso y prepara el monto para hacer la transferencia. La transferencia puede ser aceptada, en cuyo caso el préstamo se hace vigente y se notifica al cliente, o rechazada.

<img width="1700" height="600" alt="Diagrama en blanco" src="https://github.com/user-attachments/assets/824d0fd7-3ad2-4e0b-b18b-79e316d8b6ec" />

## **5. HU:005 Solicitud de Préstamo**