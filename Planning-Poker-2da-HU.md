Para esta estimación, se usó la escala de Fibonacci **(1, 2, 3, 5, 8)** para determinar los story points de cada Historia de Usuario. El puntaje obtenido está relacionado con la importancia de que la funcionalidad descrita en cada HU esté implementada y 100% funcional.
- **1**: Tarea sin urgencia por completar para lograr un MVP.
- **2**: Tarea de baja urgencia por completar para lograr un MVP.
- **3**: Tarea con urgencia moderada por completar para lograr un MVP.
- **5**: Tarea de alta urgencia por completar para lograr un MVP.
- **8**: Tarea de máxima urgencia por completar para lograr un MVP.

---

# HU009: Subida de Documentos
_Story Points: 2_

<img width="1000" height="800" alt="Captura de pantalla 2026-05-02 234623" src="https://github.com/user-attachments/assets/c0f566e6-793d-4032-ac64-b681b496d3a6" />
<br>
Esta funcionalidad obtuvo esta puntuación por la baja complejidad de su implementación, lo que disminuye bastante la urgencia de desarrollarla. Sumado a ello, el proyecto es funcional sin su presencia (a costa del requisito de completa automatización), por lo que es una HU que nos podemos permitir aplazar en su desarrollo.

---

# HU010: Verificación de Autenticidad de Documentos
_Story Points: 1_

<img width="1200" height="750" alt="Captura de pantalla 2026-05-02 234807" src="https://github.com/user-attachments/assets/90eb9049-632d-47ea-b260-1b85e3c1e21d" />
<br>
Esta HU comprende un requisito que consideramos que debería ser la última en ser desarrollada, pues necesitamos que el sistema soporte la subida de documentos y extracción de datos con respecto a las funcionalidades relacionadas a los documentos. Es decir, la verificación de autenticidad es básicamente un filtro que se le aplica al proceso como tal, por lo que antes de trabajar en esta HU, todas las demás deberían estar completadas.

---

# HU011: Modificación de Crédito Sugerido
_Story Points: 8_

<img width="1226" height="829" alt="Captura de pantalla 2026-05-02 234917" src="https://github.com/user-attachments/assets/214a4815-0b62-4beb-b49f-5c33ce62ef10" />
<br>
Uno de los objetvos más importantes del proyecto es mejorar la experiencia de usuario, por lo que desarrollar un sistema de simulaciones de crédito sugerido (uno de los principales _features_ del producto) que sea 100% ajustable por el usuario a su gusto es, de las HU que definimos, la que más apunta a cumplir con dicho objetivo.

--- 

# HU012: Extracción de Datos
_Story Points: 5_
<img width="1272" height="788" alt="Captura de pantalla 2026-05-02 234955" src="https://github.com/user-attachments/assets/375a941c-bd75-4dfa-80da-3262daa2d04d" />
<br>
A diferencia de la HU009, esta HU comprende una complejidad bastante mayor en su implementación, por lo que es más urgente que la empecemos a desarrollar con tiempo. Además de ello, esta HU tiene también un rol importante en la HU011, una vez el ingreso de datos financieros del usuario esté automatizado, por lo que necesitamos dar un foco importante a esta funcionalidad para asegurarnos que esté trabajando con el menor margen de error posible, y así, que la calidad del Crédito Sugerido no se vea negativamente impactado.

---

# Resultado

En base a los _Story Points_ obtenidos por cada Historia de Usuario y la justificación de los mismos, la siguiente HU a trabajar corresponde a _**HU011: Modificación de Crédito Sugerido**_