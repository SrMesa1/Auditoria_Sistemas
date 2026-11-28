

**Acceso remoto de contratistas a la red OT/SCADA de Ecopetrol S.A.: informe de auditoría y plan de acción**

Shelcy Rondón Muñoz   
Samuel Moreno Mesa  
Tecnología en Desarrollo de Software   
Institución Universitaria Pascual Bravo  
Auditoría de Sistemas  
Juan Guillermo Duque  
17 de noviembre de 2026

# **Acceso remoto de contratistas a la red OT/SCADA de Ecopetrol S.A.: informe de auditoría y plan de acción**

# **Identificación**

El presente informe corresponde al taller final de la asignatura ET0114 Auditoría de Sistemas. Da continuidad al caso, a la matriz de riesgos y al plan de auditoría elaborados por el equipo durante el semestre (Rondón Muñoz y Moreno Mesa, 2026a, 2026b, 2026c).  
**Tabla 1**  
*Datos de identificación del trabajo*

| Campo | Contenido |
| ----- | ----- |
| Asignatura | ET0114 · Auditoría de Sistemas |
| Integrantes | Shelcy Rondón Muñoz y Samuel Moreno Mesa |
| Organización o caso | Ecopetrol S.A. (sector energético e hidrocarburos, Colombia) |
| Proceso auditado | Gestión de accesos remotos de contratistas de mantenimiento a la red de control industrial (OT/SCADA) |
| Riesgo | R-01 de la matriz de riesgos vigente (nivel 20 \= probabilidad 4 × impacto 5\) |
| Marcos de referencia | COBIT → NIST CSF / ISO 27001 → ITIL (mismo orden de los entregables anteriores) |
| Fecha | 17 de noviembre de 2026 |
| Tipo de ejercicio | Simulado (criterios, datos y resultados ficticios) |
| Entregables anteriores (repositorio) | Document (3).md (caso y marcos), matriz-riesgos-ecopetrol.md (fila R-01) y plan-auditoria-ecopetrol.md |

# **Resumen ejecutivo**

El riesgo auditado es el R-01: un atacante externo podría entrar a la red de control industrial de una refinería a través de la conexión remota (VPN) de un contratista de mantenimiento y detener la operación. Su nivel es 20 (probabilidad 4 × impacto 5), el más alto de la matriz.  
Se ejecutaron dos de los tres procedimientos del plan de auditoría sobre un conjunto de datos simulados del periodo comprendido entre el 1 de mayo y el 31 de octubre de 2026\. La prueba 1 revisó el 100 % de las 12 conexiones remotas simuladas de contratistas para verificar si cada una exigió un segundo factor de autenticación. La prueba 2 comparó las 10 cuentas simuladas de contratista con acceso remoto contra la fecha de fin de su contrato. El tercer procedimiento, referido a la segmentación de red mediante DMZ, no se ejecutó y queda como planificación.  
Como resultado principal, se identificaron dos hallazgos en los datos simulados. En el hallazgo H-01, 2 de las 12 conexiones (16,7 % de la muestra simulada) se autenticaron solo con contraseña; ambas provienen de la cuenta CTR-07 y usaron el perfil VPN-LEGADO. En el hallazgo H-02, la cuenta CTR-10 seguía con acceso remoto activo a la fecha de corte, 31 días después del vencimiento de su contrato.  
Se propone retirar o forzar la autenticación multifactor en el perfil VPN-LEGADO, revisar las cuentas que lo usan, desactivar la cuenta CTR-10 y automatizar la baja de accesos a partir de la fecha de fin del contrato. Estos resultados corresponden solo a los datos simulados: no permiten afirmar que Ecopetrol tenga conexiones sin autenticación multifactor ni cuentas vencidas activas, ni que algún tercero haya aprovechado esas debilidades.

# **Objetivo y alcance**

## **Objetivo**

Determinar si las conexiones remotas de contratistas de mantenimiento hacia la red de control industrial (OT/SCADA) cuentan con autenticación multifactor y si el acceso remoto se mantiene activo solo durante la vigencia del contrato, conforme a la política simulada de acceso remoto, durante el periodo definido.

## **Alcance**

La Tabla 2 delimita el proceso, los componentes, el periodo y la población revisados.  
**Tabla 2**  
*Alcance de la auditoría*

| Elemento | Definición |
| ----- | ----- |
| Proceso | Autorización, autenticación y baja de accesos remotos de contratistas de mantenimiento a la red OT |
| Sistema o componente | Plataforma de VPN de terceros y su registro de autenticación; listado de cuentas de contratista; listado de contratos de mantenimiento (todos simulados) |
| Periodo | 1 de mayo al 31 de octubre de 2026 (seis meses). Fecha de corte: 31 de octubre de 2026 |
| Población, prueba 1 | 12 conexiones remotas de contratistas registradas en el log simulado del periodo |
| Población, prueba 2 | 10 cuentas de contratista con acceso remoto habilitado en algún momento del periodo |
| Áreas responsables (supuestas) | Ciberseguridad / TI industrial; Contratación / Supervisión de contratos |
| Inclusiones | Conexiones remotas de contratistas a la red OT; cuentas de contratista con acceso remoto; fechas de fin de contrato |
| Exclusiones | Accesos remotos de empleados internos; conexiones físicas en sitio; evaluación de la segmentación de red; riesgos R-02 a R-05 |

Las conclusiones se limitan a los accesos remotos de terceros y a los dos controles probados. No permiten afirmar nada sobre la seguridad general de la red OT ni sobre la existencia o el funcionamiento de la segmentación.

## **Cambios frente al plan de auditoría**

**Tabla 3**  
*Cambios respecto al plan de auditoría anterior*

| Elemento del plan | Cambio | Motivo |
| ----- | ----- | ----- |
| Muestra de 25 conexiones (o 100 % si la población es menor) | Se revisó el 100 % de una población simulada de 12 conexiones | Se aplicó la propia regla del plan (población menor a 25\) sobre un conjunto pequeño de datos ficticios |
| Población de la prueba de vigencia: cuentas activas a la fecha de corte | Se amplió a todas las cuentas con acceso remoto en el periodo | Permite verificar también si las bajas ya realizadas fueron oportunas |
| Criterios “por confirmar” | Se reemplazaron por una política ficticia (PS-01) | No se tuvo acceso a la política real |
| Procedimiento 3 (segmentación DMZ) | No ejecutado | Excede el alcance del ejercicio simulado; queda como seguimiento S-01 |
| Entrevistas con Ciberseguridad y Contratación | No realizadas | Sin acceso a la organización |

# **Criterios y metodología**

## **Criterios**

La Tabla 4 presenta los criterios utilizados. La política PS-01 no es un documento de Ecopetrol: fue creada por el equipo para este ejercicio. El Marco de Ciberseguridad del NIST se usa solo como referencia conceptual, sin atribuirle plazos, porcentajes ni controles que no establece (National Institute of Standards and Technology \[NIST\], 2024).  
**Tabla 4**  
*Criterios de evaluación*

| ID | Criterio (condición esperada) | Fuente |
| ----- | ----- | ----- |
| C-1 | Toda conexión remota de un contratista hacia la red OT debe autenticarse con contraseña y un segundo factor (OTP o notificación push), sin excepciones por perfil de VPN | Política simulada PS-01, numeral 4.2 (ficticia). Referencia conceptual: NIST CSF 2.0, categoría PR.AA (NIST, 2024\) |
| C-2 | El acceso remoto de un contratista debe desactivarse a más tardar el día de vencimiento de su contrato | Política simulada PS-01, numeral 5.1 (ficticia) |

## **Metodología**

La Tabla 5 resume los procedimientos aplicados. Los identificadores de cuentas están seudonimizados (CTR-01 a CTR-10) y no se usan nombres de personas ni de empresas contratistas. Los papeles de trabajo completos, que permiten repetir cada prueba, se encuentran en los Anexos A y B.  
**Tabla 5**  
*Procedimientos de prueba*

| Prueba | Procedimiento | Población y selección | Evidencia (simulada) | Condición de excepción |
| ----- | ----- | ----- | ----- | ----- |
| P1 – MFA | Obtener el log de autenticación de la VPN de terceros; filtrar las conexiones de contratistas; revisar el método de autenticación y el resultado del segundo factor; marcar las conexiones sin MFA exitoso | 12 conexiones (100 %); sin muestreo | Log de autenticación simulado (Anexo A) | Conexión exitosa con “solo contraseña” o sin registro de MFA |
| P2 – Vigencia | Obtener el listado de cuentas y el de contratos; cruzar cuenta y contrato; comparar la fecha de desactivación (o la de corte) con la de fin del contrato | 10 cuentas (100 %); sin muestreo | Listados de cuentas y contratos simulados (Anexo B) | Desactivación posterior al fin del contrato, o cuenta activa al corte con contrato vencido |

# **Resultados y hallazgos**

## **Resultados de las pruebas**

**Tabla 6**  
*Resultados de las pruebas*

| Prueba | Casos revisados | Conformes | Excepciones | Resultado |
| ----- | ----- | ----- | ----- | ----- |
| P1 – MFA | 12 | 10 | 2 (C-04, C-08) | Con excepciones |
| P2 – Vigencia | 10 | 9 | 1 (CTR-10) | Con excepciones |

*Nota.* Resultados obtenidos sobre datos simulados.

## **Hallazgo H-01: conexiones remotas sin segundo factor de autenticación**

**Tabla 7**  
*Hallazgo H-01*

| Componente | Contenido |
| ----- | ----- |
| Criterio | Toda conexión remota de un contratista a la red OT debe autenticarse con contraseña y segundo factor, sin excepciones por perfil de VPN (política simulada PS-01, numeral 4.2, ficticia). |
| Condición | En el log simulado (Anexo A), 2 de las 12 conexiones revisadas (C-04 del 21/06/2026 y C-08 del 17/08/2026) se autenticaron con “solo contraseña” y sin registro de MFA. Ambas corresponden a la cuenta CTR-07 y usaron el perfil VPN-LEGADO. Las otras 10 usaron el perfil VPN-OT-TERCEROS y registraron MFA exitoso. |
| Causa | Pendiente de confirmar. Las excepciones coinciden con el perfil VPN-LEGADO, pero la prueba no establece por qué ese perfil no exige MFA. Se requiere revisar su configuración y entrevistar al administrador de la plataforma. |
| Efecto o riesgo | Posible, no observado: si la contraseña de CTR-07 fuera robada o adivinada, un atacante podría ingresar sin segundo factor, que es el escenario de R-01. La prueba no demuestra que alguien no autorizado haya usado la cuenta. |
| Recomendación | Deshabilitar el perfil VPN-LEGADO o forzar MFA en él; identificar las cuentas asignadas; revisar la actividad de CTR-07 en esas fechas; y alertar automáticamente cualquier conexión de tercero sin MFA. |

## **Hallazgo H-02: cuenta activa después del vencimiento del contrato**

**Tabla 8**  
*Hallazgo H-02*

| Componente | Contenido |
| ----- | ----- |
| Criterio | El acceso remoto de un contratista debe desactivarse a más tardar el día de vencimiento del contrato (política simulada PS-01, numeral 5.1, ficticia). |
| Condición | En los listados simulados (Anexo B), la cuenta CTR-10, asociada al contrato CM-2026-019 que terminó el 30/09/2026, seguía activa al 31/10/2026, es decir, 31 días después. Las otras 9 cuentas cumplen: 8 tienen contrato vigente y 1 (CTR-03) se desactivó el mismo día del vencimiento. |
| Causa | Pendiente de confirmar. La prueba no permite saber si Contratación no notificó a TI, si TI no actuó o si hubo una prórroga no registrada. |
| Efecto o riesgo | Posible, no observado: la cuenta queda disponible para un acceso no autorizado. En el log simulado no aparecen conexiones de CTR-10 después del 30/09/2026, lo cual no prueba que no se haya usado por otra vía. |
| Recomendación | Desactivar CTR-10 tras confirmar que no hay prórroga; vincular la fecha de fin del contrato con la baja automática; y conciliar mensualmente cuentas activas contra contratos vigentes. |

## **Relación de los hallazgos con el riesgo R-01**

El hallazgo H-01 afecta directamente la vulnerabilidad declarada en R-01 (ausencia de autenticación multifactor en la VPN de contratistas). El hallazgo H-02 amplía la superficie de ataque del mismo escenario, porque una cuenta sin titular activo es menos vigilada; además, se relaciona con el riesgo R-02 de la matriz (excontratistas con cuentas activas), aunque este no hacía parte del alcance.

# **Conclusión y limitaciones**

## **Conclusión**

Con base exclusivamente en los datos simulados, el control de autenticación multifactor no operó en 2 de las 12 conexiones revisadas, y las excepciones se concentran en un perfil de VPN (VPN-LEGADO). El control de baja de acceso al vencimiento del contrato no operó en 1 de las 10 cuentas revisadas. En las conexiones del perfil VPN-OT-TERCEROS (10 de 10\) y en las cuentas restantes (9 de 10\) no se identificaron excepciones. En consecuencia, en el escenario simulado el riesgo R-01 sigue presente y los controles propuestos en la matriz estarían implementados de forma parcial.

## **Alcance de la conclusión**

La evidencia no permite afirmar nada sobre la situación real de Ecopetrol, porque los datos y la política son ficticios. Tampoco permite afirmar que algún atacante, contratista o excontratista haya accedido a la red OT, ni generalizar porcentajes como “el 16,7 % de las conexiones no usa MFA” a una población real. Finalmente, no permite concluir nada sobre la segmentación de red, cuyo procedimiento no se ejecutó, ni sobre los accesos de empleados internos, que quedaron excluidos.

## **Limitaciones**

**Tabla 9**  
*Limitaciones de la auditoría*

| Limitación | Efecto en la conclusión | Cómo se resolvería en una auditoría real |
| ----- | ----- | ----- |
| No hubo acceso a la política real de acceso remoto | Los criterios C-1 y C-2 son ficticios | Solicitar la política vigente; si no existe, sería una excepción de diseño |
| Datos simulados y población pequeña | Los resultados solo ilustran el método | Extraer el log real de VPN/MFA y los listados de identidades y contratos |
| No se ejecutó la prueba de segmentación | Parte del control propuesto para R-01 queda sin evaluar | Revisar diagrama de red y reglas de firewall de al menos una refinería, con referencia al modelo Purdue (Stouffer et al., 2023\) |
| No se realizaron entrevistas | Las causas de H-01 y H-02 quedan pendientes | Entrevistar al administrador de la VPN y a Contratación, y corroborar con la configuración y la trazabilidad de notificaciones |
| Integridad del log no verificada | Un log incompleto podría ocultar conexiones | Conciliar el log con los registros del firewall o del concentrador VPN |

# **Plan de acción**

Los responsables y plazos de la Tabla 10 son propuestos por el equipo; no fueron acordados con la organización y ninguna acción está aprobada ni implementada.  
**Tabla 10**  
*Plan de acción propuesto*

| Hallazgo | Acción propuesta | Responsable propuesto | Prioridad y justificación | Plazo propuesto | Evidencia de cierre |
| ----- | ----- | ----- | ----- | ----- | ----- |
| H-01 | Deshabilitar el perfil VPN-LEGADO o exigir MFA; migrar sus cuentas; revisar la actividad de CTR-07 | Administrador de la plataforma de acceso remoto, con el Líder de Ciberseguridad OT | Alta: vulnerabilidad del riesgo más alto (R-01) sobre infraestructura crítica | 15 días, sujeto a acuerdo | Configuración corregida; cuentas migradas; repetición de P1 con 0 excepciones |
| H-01 | Alerta automática en el SIEM/SOC para conexiones de terceros sin MFA | Líder del SOC / Ciberseguridad OT | Alta: detecta la recurrencia aunque se cree otro perfil sin MFA | 30 días, sujeto a acuerdo | Regla documentada y prueba controlada de disparo |
| H-02 | Confirmar prórroga del contrato CM-2026-019; si no existe, desactivar CTR-10 y revisar su actividad | Responsable de gestión de identidades (IAM) | Alta: acceso a infraestructura crítica sin contrato | 5 días hábiles, sujeto a acuerdo | Registro de desactivación con fecha; reporte de actividad |
| H-02 | Baja automática con la fecha de fin del contrato y conciliación mensual de cuentas contra contratos | IAM con Supervisión de contratos | Media-alta: corrige la causa probable y reduce la dependencia manual | 60 días, sujeto a acuerdo | Procedimiento aprobado; dos conciliaciones mensuales; repetición de P2 sin excepciones |
| S-01 | Seguimiento (no es hallazgo): ejecutar el procedimiento 3 del plan: segmentación TI/OT y reglas de firewall de la DMZ | Equipo de auditoría con Ciberseguridad OT | Media: no es hallazgo, pero completa la evaluación del control de R-01 | Próximo ciclo de auditoría | Papel de trabajo de la prueba con su resultado |

# **Referencias**

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). https\://doi.org/10.6028/NIST.CSWP.29  
Rondón Muñoz, S. y Moreno Mesa, S. (2026a). *Contexto de la organización y elección de marcos de referencia: Ecopetrol S.A.* \[Trabajo académico no publicado\]. Asignatura ET0114 Auditoría de Sistemas.  
Rondón Muñoz, S. y Moreno Mesa, S. (2026b). *Matriz inicial de riesgo: Ecopetrol S.A.* \[Trabajo académico no publicado\]. Asignatura ET0114 Auditoría de Sistemas.  
Rondón Muñoz, S. y Moreno Mesa, S. (2026c). *Plan de auditoría: acceso remoto de terceros a la red OT/SCADA* \[Trabajo académico no publicado\]. Asignatura ET0114 Auditoría de Sistemas.  
Stouffer, K., Pease, M., Tang, C., Zimmerman, T., Pillitteri, V., Lightman, S., Hahn, A., Saravia, S., Sherule, A. y Thompson, M. (2023). *Guide to operational technology (OT) security* (NIST SP 800-82r3). National Institute of Standards and Technology. https\://doi.org/10.6028/NIST.SP.800-82r3

# **Anexo A**

**Papel de trabajo P1: autenticación multifactor (simulado)**  
**Tabla A1**  
*Ficha del papel de trabajo P1*

| Campo | Contenido |
| ----- | ----- |
| Objetivo | Comprobar si cada conexión remota de contratista a la red OT se autenticó con segundo factor |
| Criterio y fuente | C-1, política simulada PS-01, numeral 4.2 (ficticia) |
| Población y muestra | 12 conexiones de cuentas de contratista, 01/05/2026 a 31/10/2026; se revisó el 100 % |
| Procedimiento | Filtrar el log por cuentas CTR-\*; revisar método de autenticación y resultado de MFA; marcar excepción si no hay MFA exitoso |
| Evidencia | Log de autenticación de VPN de terceros (simulado, construido por el equipo) |
| Resultado | 12 revisadas, 10 conformes, 2 excepciones (C-04, C-08) |
| Limitaciones | Datos ficticios; integridad del log no verificada; no se revisó la actividad posterior a la conexión |

**Tabla A2**  
*Log de autenticación simulado*

| ID | Fecha | Cuenta | Perfil VPN | Método de autenticación | Resultado MFA | Resultado de la prueba |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| C-01 | 06/05/2026 | CTR-01 | VPN-OT-TERCEROS | Contraseña \+ OTP | Exitoso | Conforme |
| C-02 | 19/05/2026 | CTR-02 | VPN-OT-TERCEROS | Contraseña \+ push | Exitoso | Conforme |
| C-03 | 03/06/2026 | CTR-03 | VPN-OT-TERCEROS | Contraseña \+ OTP | Exitoso | Conforme |
| C-04 | 21/06/2026 | CTR-07 | VPN-LEGADO | Solo contraseña | Sin registro | Excepción |
| C-05 | 08/07/2026 | CTR-04 | VPN-OT-TERCEROS | Contraseña \+ push | Exitoso | Conforme |
| C-06 | 22/07/2026 | CTR-05 | VPN-OT-TERCEROS | Contraseña \+ OTP | Exitoso | Conforme |
| C-07 | 04/08/2026 | CTR-01 | VPN-OT-TERCEROS | Contraseña \+ OTP | Exitoso | Conforme |
| C-08 | 17/08/2026 | CTR-07 | VPN-LEGADO | Solo contraseña | Sin registro | Excepción |
| C-09 | 02/09/2026 | CTR-06 | VPN-OT-TERCEROS | Contraseña \+ push | Exitoso | Conforme |
| C-10 | 15/09/2026 | CTR-08 | VPN-OT-TERCEROS | Contraseña \+ OTP | Exitoso | Conforme |
| C-11 | 06/10/2026 | CTR-09 | VPN-OT-TERCEROS | Contraseña \+ push | Exitoso | Conforme |
| C-12 | 27/10/2026 | CTR-02 | VPN-OT-TERCEROS | Contraseña \+ OTP | Exitoso | Conforme |

*Nota.* Datos ficticios construidos por el equipo; las cuentas están seudonimizadas.

# **Anexo B**

**Papel de trabajo P2: vigencia del acceso frente al contrato (simulado)**  
**Tabla B1**  
*Ficha del papel de trabajo P2*

| Campo | Contenido |
| ----- | ----- |
| Objetivo | Comprobar que el acceso remoto de cada contratista se desactivó a más tardar el día de fin de su contrato |
| Criterio y fuente | C-2, política simulada PS-01, numeral 5.1 (ficticia) |
| Población y muestra | 10 cuentas de contratista con acceso remoto habilitado entre el 01/05/2026 y el 31/10/2026; se revisó el 100 %. Fecha de corte: 31/10/2026 |
| Procedimiento | Cruzar cada cuenta con su contrato; comparar la fecha de desactivación (o de corte, si sigue activa) con la de fin del contrato |
| Evidencia | Listado de cuentas de la plataforma VPN y listado de contratos de mantenimiento (simulados) |
| Resultado | 10 revisadas, 9 conformes, 1 excepción (CTR-10) |
| Limitaciones | Datos ficticios; no se verificaron prórrogas no registradas; no se revisaron cuentas fuera de la plataforma VPN |

**Tabla B2**  
*Cruce simulado de cuentas y contratos*

| Cuenta | Contrato | Fin del contrato | Estado al corte | Fecha de desactivación | Días después del fin | Resultado de la prueba |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| CTR-01 | CM-2026-004 | 31/12/2026 | Activa | — | — | Conforme (contrato vigente) |
| CTR-02 | CM-2026-007 | 30/06/2027 | Activa | — | — | Conforme (contrato vigente) |
| CTR-03 | CM-2026-002 | 31/07/2026 | Inactiva | 31/07/2026 | 0 | Conforme (baja a tiempo) |
| CTR-04 | CM-2026-011 | 31/03/2027 | Activa | — | — | Conforme (contrato vigente) |
| CTR-05 | CM-2026-011 | 31/03/2027 | Activa | — | — | Conforme (contrato vigente) |
| CTR-06 | CM-2026-013 | 15/12/2026 | Activa | — | — | Conforme (contrato vigente) |
| CTR-07 | CM-2026-015 | 28/02/2027 | Activa | — | — | Conforme (contrato vigente)ᵃ |
| CTR-08 | CM-2026-016 | 31/01/2027 | Activa | — | — | Conforme (contrato vigente) |
| CTR-09 | CM-2026-018 | 30/11/2026 | Activa | — | — | Conforme (contrato vigente) |
| CTR-10 | CM-2026-019 | 30/09/2026 | Activa | — | 31 (al corte) | Excepción |

*Nota.* Datos ficticios construidos por el equipo. En el log del Anexo A no aparecen conexiones de CTR-10 en el periodo, ni conexiones de CTR-03 después del 31/07/2026. ᵃ CTR-07 cumple el criterio de vigencia, pero es la cuenta asociada a las excepciones del hallazgo H-01.  
Enlace de la carpeta de drive con las exposiciones:  
https\://drive.google.com/drive/folders/1fC9FCPHesxG7h38oiunzDCSXZEDzIrC-?usp=sharing