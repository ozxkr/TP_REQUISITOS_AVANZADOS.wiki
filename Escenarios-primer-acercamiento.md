### **ESCENARIO 1: ASIGNAR TURNO A [ Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente)**  
**Objetivo:** Gestionar la reserva de turnos de manera eficiente.  
**Contexto:**  
- **Ubicación Geográfica:** Consultorio (físico/digital).  
- **Ubicación Temporal:**  
  - *Precondición:*  
    - El [Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) contactó al consultorio (WhatsApp/redes/presencial).  
    - La [ Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) verificó la especialidad requerida.  

**Recursos:**  
- [ Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-agenda-física).  
- Datos del [ Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) (nombre, edad, motivo).  
- Disponibilidad de [ Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional).  

**Actores:** [ Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora).  

**Episodios:**  
1. La [ Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) examina la [ Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-agenda-física) para la especialidad solicitada.  
2. Asigna fecha y hora según disponibilidad del [ Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional) y prioridad ([ Urgencia](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados)/[ Sobre-turno](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados)).  
3. Si el [ Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) acepta, registra el turno y solicita el pago de la **[ Seña](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-seña)** (25%).  
   - *Restricción:* No puede asignar más de **2 [ Sobre-turnos](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados)** por día.  

**Excepciones:**  
- *Misma prioridad y horario:* La [ Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) decide el orden (ej: por orden de llegada) o consulta con el [ Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional).  
- *Pago no confirmado:* Turno queda en "pendiente" hasta verificación.  

--- 

### **ESCENARIO 2: REASIGNAR TURNO POR AUSENCIA DEL [ Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional)**  
**Objetivo:** Reorganizar la agenda ante imprevistos.  
**Contexto:**  
- **Precondición:**  
  - El [ Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional) informa que no asistirá en su día asignado.  

**Recursos:**  
- [ Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-agenda-física).  
- Lista de [ Pacientes](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) afectados (con datos de contacto).  
- Política de devolución de [ Señas](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-seña).  

**Actores:** [ Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora).  

**Episodios:**  
1. La [ Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) identifica los turnos asignados al [ Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional) ausente.  
2. Contacta a los [ Pacientes](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) para ofrecer:  
   - Reprogramación (siguiente fecha disponible del [ Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional)).  
   - Devolución de [ Seña](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-seña) (si el [ Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) rechaza alternativas).  
3. Actualiza la [ Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-agenda-física) y notifica al [ Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional) sobre cambios.  
   - *Restricción:* Máximo **3 reprogramaciones** por [ Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) antes de devolver [ Seña](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-seña).  

**Excepciones:**  
- *[ Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) no responde:* Se deja turno como "cancelado" y se aplica política de [ No-show](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados).  

--- 

### **ESCENARIO 3: GESTIONAR [ Turno urgente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados)**  
**Objetivo:** Atender casos prioritarios sin afectar turnos regulares.  
**Contexto:**  
- **Precondición:**  
  - [ Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) solicita turno urgente (ej: dolor agudo).  

**Recursos:**  
- [ Agenda física](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-agenda-física).  
- Criterios de urgencia (definidos por [ Profesionales](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional)).  

**Actores:** [ Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) y [ Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional).  

**Episodios:**  
1. La [ Administradora](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-administradora) valora la urgencia con preguntas clave.  
2. Si cumple criterios, asigna turno en horario especial (ej: 8 AM o 6:30 PM).  
3. Notifica al [ Profesional](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-profesional) para ajustar su disponibilidad.  
   - *Restricción:* Solo **1 [ Turno urgente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados)** por franja horaria.  

**Excepciones:**  
- *Conflicto con otro [ Turno urgente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-estados):* Prioriza al [ Paciente](https://github.com/ozxkr/TP_REQUISITOS_AVANZADOS/wiki/LEL-V2#término-paciente) con síntomas más graves (según criterio médico).  