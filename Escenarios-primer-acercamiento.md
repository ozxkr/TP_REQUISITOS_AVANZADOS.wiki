### **ESCENARIO 1: ASIGNAR TURNO A [Término: Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente)**  
**Objetivo:** Gestionar la reserva de turnos de manera eficiente.  
**Contexto:**  
- **Ubicación Geográfica:** Consultorio (físico/digital).  
- **Ubicación Temporal:**  
  - *Precondición:*  
    - El [Término: Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) contactó al consultorio (WhatsApp/redes/presencial).  
    - La [Término: Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) verificó la especialidad requerida.  

**Recursos:**  
- [Término: Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-agenda-física).  
- Datos del [Término: Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) (nombre, edad, motivo).  
- Disponibilidad de [Término: Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional).  

**Actores:** [Término: Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora).  

**Episodios:**  
1. La [Término: Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) examina la [Término: Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-agenda-física) para la especialidad solicitada.  
2. Asigna fecha y hora según disponibilidad del [Término: Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional) y prioridad ([Término: Urgencia](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados)/[Término: Sobre-turno](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados)).  
3. Si el [Término: Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) acepta, registra el turno y solicita el pago de la **[Término: Seña](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-seña)** (25%).  
   - *Restricción:* No puede asignar más de **2 [Término: Sobre-turnos](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados)** por día.  

**Excepciones:**  
- *Misma prioridad y horario:* La [Término: Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) decide el orden (ej: por orden de llegada) o consulta con el [Término: Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional).  
- *Pago no confirmado:* Turno queda en "pendiente" hasta verificación.  

--- 

### **ESCENARIO 2: REASIGNAR TURNO POR AUSENCIA DEL [Término: Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional)**  
**Objetivo:** Reorganizar la agenda ante imprevistos.  
**Contexto:**  
- **Precondición:**  
  - El [Término: Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional) informa que no asistirá en su día asignado.  

**Recursos:**  
- [Término: Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-agenda-física).  
- Lista de [Término: Pacientes](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) afectados (con datos de contacto).  
- Política de devolución de [Término: Señas](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-seña).  

**Actores:** [Término: Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora).  

**Episodios:**  
1. La [Término: Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) identifica los turnos asignados al [Término: Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional) ausente.  
2. Contacta a los [Término: Pacientes](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) para ofrecer:  
   - Reprogramación (siguiente fecha disponible del [Término: Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional)).  
   - Devolución de [Término: Seña](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-seña) (si el [Término: Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) rechaza alternativas).  
3. Actualiza la [Término: Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-agenda-física) y notifica al [Término: Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional) sobre cambios.  
   - *Restricción:* Máximo **3 reprogramaciones** por [Término: Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) antes de devolver [Término: Seña](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-seña).  

**Excepciones:**  
- *[Término: Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) no responde:* Se deja turno como "cancelado" y se aplica política de [Término: No-show](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados).  

--- 

### **ESCENARIO 3: GESTIONAR [Término: Turno urgente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados)**  
**Objetivo:** Atender casos prioritarios sin afectar turnos regulares.  
**Contexto:**  
- **Precondición:**  
  - [Término: Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) solicita turno urgente (ej: dolor agudo).  

**Recursos:**  
- [Término: Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-agenda-física).  
- Criterios de urgencia (definidos por [Término: Profesionales](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional)).  

**Actores:** [Término: Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) y [Término: Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional).  

**Episodios:**  
1. La [Término: Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) valora la urgencia con preguntas clave.  
2. Si cumple criterios, asigna turno en horario especial (ej: 8 AM o 6:30 PM).  
3. Notifica al [Término: Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional) para ajustar su disponibilidad.  
   - *Restricción:* Solo **1 [Término: Turno urgente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados)** por franja horaria.  

**Excepciones:**  
- *Conflicto con otro [Término: Turno urgente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados):* Prioriza al [Término: Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) con síntomas más graves (según criterio médico).  