### **ESCENARIO 1: ASIGNAR TURNO A PACIENTE**  
**Objetivo:** Gestionar la reserva de turnos de manera eficiente.  
**Contexto:**  
- **Ubicación Geográfica:** Consultorio (físico/digital).  
- **Ubicación Temporal:**  
  - *Precondición:*  
    - El paciente contactó al consultorio (WhatsApp/redes/presencial).  
    - La administradora verificó la especialidad requerida.  

**Recursos:**  
- Agenda física.  
- Datos del paciente (nombre, edad, motivo).  
- Disponibilidad de profesionales (días/horarios fijos).  

**Actores:** Administradora.  

**Episodios:**  
1. La administradora examina la agenda física para la especialidad solicitada.  
2. Asigna fecha y hora según disponibilidad del profesional y prioridad (urgencia/sobre-turno).  
3. Si el paciente acepta, registra el turno y solicita el pago de la **seña (25%)**.  
   - *Restricción:* No puede asignar más de **2 sobre-turnos** por día.  

**Excepciones:**  
- *Misma prioridad y horario:* La administradora decide el orden (ej: por orden de llegada) o consulta con el profesional.  
- *Pago no confirmado:* Turno queda en "pendiente" hasta verificación.  

---

### **ESCENARIO 2: REASIGNAR TURNO POR AUSENCIA DEL PROFESIONAL**  
**Objetivo:** Reorganizar la agenda ante imprevistos.  
**Contexto:**  
- **Precondición:**  
  - El profesional informa que no asistirá en su día asignado.  

**Recursos:**  
- Agenda física.  
- Lista de pacientes afectados (con datos de contacto).  
- Política de devolución de señas.  

**Actores:** Administradora.  

**Episodios:**  
1. La administradora identifica los turnos asignados al profesional ausente.  
2. Contacta a los pacientes para ofrecer:  
   - Reprogramación (siguiente fecha disponible del profesional).  
   - Devolución de seña (si el paciente rechaza alternativas).  
3. Actualiza la agenda física y notifica al profesional sobre cambios.  
   - *Restricción:* Máximo **3 reprogramaciones** por paciente antes de devolver seña.  

**Excepciones:**  
- *Paciente no responde:* Se deja turno como "cancelado" y se aplica política de no se presentó.  

---

### **ESCENARIO 3: GESTIONAR TURNO URGENTE**  
**Objetivo:** Atender casos prioritarios sin afectar turnos regulares.  
**Contexto:**  
- **Precondición:**  
  - Paciente solicita turno urgente (ej: dolor agudo).  

**Recursos:**  
- Agenda física.  
- Criterios de urgencia (definidos por profesionales).  

**Actores:** Administradora y Profesional.  

**Episodios:**  
1. La administradora valora la urgencia con preguntas clave.  
2. Si cumple criterios, asigna turno en horario especial (ej: 8 AM o 6:30 PM).  
3. Notifica al profesional para ajustar su disponibilidad.  
   - *Restricción:* Solo **1 turno urgente** por franja horaria.  

**Excepciones:**  
- *Conflicto con otro turno urgente:* Prioriza al paciente con síntomas más graves (según criterio médico).  