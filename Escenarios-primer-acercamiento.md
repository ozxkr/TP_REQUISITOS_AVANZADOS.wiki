### **ESCENARIO 1: ASIGNAR TURNO A [PACIENTE](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#termino-paciente)**  
**Objetivo:** Gestionar la reserva de turnos de manera eficiente.  
**Contexto:**  
- **Ubicación Geográfica:** Consultorio (físico/digital).  
- **Ubicación Temporal:**  
  - *Precondición:*  
    - El [paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#paciente) contactó al consultorio (WhatsApp/redes/presencial).  
    - La [administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#administradora) verificó la especialidad requerida.  

**Recursos:**  
- [Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#agenda-física).  
- Datos del [paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#paciente) (nombre, edad, motivo).  
- Disponibilidad de [profesionales](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional).  

**Actores:** [Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#administradora).  

**Episodios:**  
1. La [administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#administradora) examina la [agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#agenda-física) para la especialidad solicitada.  
2. Asigna fecha y hora según disponibilidad del [profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional) y prioridad (urgencia/[sobre-turno](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#estados)).  
3. Si el [paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#paciente) acepta, registra el turno y solicita el pago de la **[seña](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#seña)** (25%).  
   - *Restricción:* No puede asignar más de **2 [sobre-turnos](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#estados)** por día.  

**Excepciones:**  
- *Misma prioridad y horario:* La [administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#administradora) decide el orden (ej: por orden de llegada) o consulta con el [profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional).  
- *Pago no confirmado:* Turno queda en "pendiente" hasta verificación.  

---

### **ESCENARIO 2: REASIGNAR TURNO POR AUSENCIA DEL [PROFESIONAL](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional)**  
**Objetivo:** Reorganizar la agenda ante imprevistos.  
**Contexto:**  
- **Precondición:**  
  - El [profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional) informa que no asistirá en su día asignado.  

**Recursos:**  
- [Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#agenda-física).  
- Lista de [pacientes](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#paciente) afectados (con datos de contacto).  
- Política de devolución de [señas](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#seña).  

**Actores:** [Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#administradora).  

**Episodios:**  
1. La [administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#administradora) identifica los turnos asignados al [profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional) ausente.  
2. Contacta a los [pacientes](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#paciente) para ofrecer:  
   - Reprogramación (siguiente fecha disponible del [profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional)).  
   - Devolución de [seña](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#seña) (si el [paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#paciente) rechaza alternativas).  
3. Actualiza la [agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#agenda-física) y notifica al [profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional) sobre cambios.  
   - *Restricción:* Máximo **3 reprogramaciones** por [paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#paciente) antes de devolver [seña](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#seña).  

**Excepciones:**  
- *[Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#paciente) no responde:* Se deja turno como "cancelado" y se aplica política de [no-show](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#estados).  

---

### **ESCENARIO 3: GESTIONAR [TURNO URGENTE](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#estados)**  
**Objetivo:** Atender casos prioritarios sin afectar turnos regulares.  
**Contexto:**  
- **Precondición:**  
  - [Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#paciente) solicita turno urgente (ej: dolor agudo).  

**Recursos:**  
- [Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#agenda-física).  
- Criterios de urgencia (definidos por [profesionales](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional)).  

**Actores:** [Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#administradora) y [Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional).  

**Episodios:**  
1. La [administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#administradora) valora la urgencia con preguntas clave.  
2. Si cumple criterios, asigna turno en horario especial (ej: 8 AM o 6:30 PM).  
3. Notifica al [profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#profesional) para ajustar su disponibilidad.  
   - *Restricción:* Solo **1 [turno urgente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#estados)** por franja horaria.  

**Excepciones:**  
- *Conflicto con otro [turno urgente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#estados):* Prioriza al [paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#paciente) con síntomas más graves (según criterio médico).  