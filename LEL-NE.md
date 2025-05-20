# Wiki de Símbolos del Consultorio

## Índice

### Sujetos (s)
- [Administradora (s)](#administradora-s)
- [Paciente / Cliente (s)](#paciente--cliente-s)
- [Profesional / Médico (s)](#profesional--médico-s)

### Objetos (o)
- [Consultorio (o)](#consultorio-o)
- [Consulta (o)](#consulta-o)
- [Especialidad (o)](#especialidad-o)
- [Turnos (o)](#turnos-o)
- [Agenda (o)](#agenda-o)
- [Seña (o)](#seña-o)
- [Historia clínica (o)](#historia-clínica-o)
- [Base de datos (o)](#base-de-datos-o)
- [Sobreturno (o)](#sobreturno-o)

### Verbos (v)
- [Reservar un turno (v)](#reservar-un-turno-v)
- [Cancelar el turno (v)](#cancelar-el-turno-v)

### Estados (e)
- [Demorado_1 (e)](#demorado_1-e)
- [Demorado_2 (e)](#demorado_2-e)

---

## Consultorio (o)

**Noción:**
- Espacio físico donde se realizan las [consultas (o)](#consulta-o).
- Lugar donde los [profesionales (s)](#profesional--médico-s) atienden a los [pacientes (s)](#paciente--cliente-s).
- Cuenta con distintas [especialidades (o)](#especialidad-o).

**Impacto:**
- Permite atender a los [pacientes (s)](#paciente--cliente-s).
- Organiza el trabajo de los [profesionales (s)](#profesional--médico-s) según su [especialidad (o)](#especialidad-o).
- Es gestionado por una [administradora (s)](#administradora-s).

---

## Administradora (s)

**Noción:**
- Persona encargada de administrar el [consultorio (o)](#consultorio-o).
- Trabaja atendiendo las [consultas (o)](#consulta-o).
- Gestiona el área de cosmiatría y parte de kinesiología.
- Trabaja de 9 a 18 hs.

**Impacto:**
- Atiende [consultas (o)](#consulta-o) de [pacientes (s)](#paciente--cliente-s).
- Orienta a los [pacientes (s)](#paciente--cliente-s).
- Maneja la [agenda (o)](#agenda-o).
- Asigna los [turnos (o)](#turnos-o) a los [pacientes (s)](#paciente--cliente-s).
- Cobra las [señas (o)](#seña-o).
- Organiza los horarios.

---

## Paciente / Cliente (s)

**Noción:**
- Persona que asiste al [consultorio (o)](#consultorio-o) por una [consulta (o)](#consulta-o).
- Requiere atención según una [especialidad (o)](#especialidad-o).
- Persona que solicita un [turno (o)](#turnos-o).

**Impacto:**
- Recibe atención por parte de un [profesional (s)](#profesional--médico-s).
- Recibe [turnos (o)](#turnos-o) y realiza [consultas (o)](#consulta-o).
- Paga una [seña (o)](#seña-o) para confirmar el [turno (o)](#turnos-o).

---

## Profesional / Médico (s)

**Noción:**
- Persona que trabaja en el [consultorio (o)](#consultorio-o).
- Atiende a los [pacientes (s)](#paciente--cliente-s).
- Posee una [especialidad (o)](#especialidad-o).

**Impacto:**
- Brinda la atención según los [turnos (o)](#turnos-o) asignados.
- Tiene días / horarios fijos.
- Accede a la [historia clínica (o)](#historia-clínica-o) de sus [pacientes (s)](#paciente--cliente-s).

---

## Consulta (o)

**Noción:**
- Preguntas realizadas por los [pacientes (s)](#paciente--cliente-s).
- El [paciente (s)](#paciente--cliente-s) explica cuál es su problema.

**Impacto:**
- Se reciben por Instagram, Facebook, WhatsApp o presencialmente.
- Es analizada por la [administradora (s)](#administradora-s) para derivar al [profesional (s)](#profesional--médico-s) adecuado.

---

## Especialidad (o)

**Noción:**
- Rama de la salud a la que pertenece un [profesional (s)](#profesional--médico-s) (Ej: cosmiatría, kinesiología, osteopatía, nutrición).
- Se organizan por día y por [profesional (s)](#profesional--médico-s).

**Impacto:**
- Determina qué [profesional (s)](#profesional--médico-s) atiende.
- Define el tipo de atención que requiere el [paciente (s)](#paciente--cliente-s).

---

## Turnos (o)

**Noción:**
- Cita programada para que un [paciente (s)](#paciente--cliente-s) sea atendido por un [profesional (s)](#profesional--médico-s).
- Es asignado por la [administradora (s)](#administradora-s).
- Requiere disponibilidad del [profesional (s)](#profesional--médico-s).
- Está vinculado a un día, horario, [especialidad (o)](#especialidad-o) y [profesional (s)](#profesional--médico-s) específico.

**Impacto:**
- Organiza la atención de los [pacientes (s)](#paciente--cliente-s).
- Si el [profesional (s)](#profesional--médico-s) está disponible entonces se registra en la [agenda (o)](#agenda-o).
- Requiere el pago de una [seña (o)](#seña-o) para su confirmación.

---

## Agenda (o)

**Noción:**
- Cuaderno físico usado por la [administradora (s)](#administradora-s).
- Contiene datos de los [pacientes (s)](#paciente--cliente-s) y sus [turnos (o)](#turnos-o) asignados.
- Registra la disponibilidad de los [profesionales (s)](#profesional--médico-s) por día y horario.

**Impacto:**
- Permite organizar los horarios de los [turnos (o)](#turnos-o).
- Se registran los [turnos (o)](#turnos-o) asignados a los [pacientes (s)](#paciente--cliente-s).
- Se anotan las [señas (o)](#seña-o) pagadas por los [pacientes (s)](#paciente--cliente-s).
- Si un [paciente (s)](#paciente--cliente-s) ya fue atendido entonces se borra el [turno (o)](#turnos-o) del [paciente (s)](#paciente--cliente-s).

---

## Reservar un turno (v)

**Noción:**
- Acción que realiza la [administradora (s)](#administradora-s) para asignar un [turno (o)](#turnos-o) a un [paciente (s)](#paciente--cliente-s).
- El [paciente (s)](#paciente--cliente-s) recibe un [turno (o)](#turnos-o).
- La [administradora (s)](#administradora-s) verifica disponibilidad en la [agenda (o)](#agenda-o).
- Si se confirma el [turno (o)](#turnos-o), la [administradora (s)](#administradora-s) envía un mensaje al [paciente (s)](#paciente--cliente-s) con el día y horario acordados.

**Impacto:**
- Requiere preguntas previas al [paciente (s)](#paciente--cliente-s).
- Si no se paga la [seña (o)](#seña-o), entonces no se reserva el [turno (o)](#turnos-o).
- Debe registrarse en la [agenda (o)](#agenda-o).
- Si no hay un horario disponible entonces no se reserva el [turno (o)](#turnos-o).

---

## Seña (o)

**Noción:**
- Pago previo para confirmar un [turno (o)](#turnos-o) (25% del valor de la consulta).
- Puede ser por medios digitales o en efectivo.
- La [administradora (s)](#administradora-s) está a cargo de recibir la [seña (o)](#seña-o).

**Impacto:**
- Sirve para reservar un [turno (o)](#turnos-o).
- Los [pacientes (s)](#paciente--cliente-s) necesitan pagar para recibir un [turno (o)](#turnos-o).
- Si el [paciente (s)](#paciente--cliente-s) no asiste entonces no se le devuelve la [seña (o)](#seña-o).

---

## Historia clínica (o)

**Noción:**
- Registro físico y/o digital de la información de cada [paciente (s)](#paciente--cliente-s).
- Si el [paciente (s)](#paciente--cliente-s) fue atendido anteriormente entonces posee una [historia clínica (o)](#historia-clínica-o).
- La [administradora (s)](#administradora-s) se la entrega al [profesional (s)](#profesional--médico-s).
- Se guarda en la [base de datos (o)](#base-de-datos-o).

**Impacto:**
- Permite hacer seguimiento del [paciente (s)](#paciente--cliente-s).
- Es consultada por el [profesional (s)](#profesional--médico-s).
- Se actualiza con cada nueva atención.

---

## Base de datos (o)

**Noción:**
- Sistema donde se almacena información de [pacientes (s)](#paciente--cliente-s), [turnos (o)](#turnos-o) y [consultas (o)](#consulta-o).
- Contiene la [historia clínica (o)](#historia-clínica-o) de los [pacientes (s)](#paciente--cliente-s).

**Impacto:**
- Mejora la organización y el acceso a la información.
- Se actualiza a medida que los [pacientes (s)](#paciente--cliente-s) se atienden.

---

## Sobreturno (o)

**Noción:**
- [Turno (o)](#turnos-o) adicional fuera del horario habitual del [profesional (s)](#profesional--médico-s).
- Se otorga en casos de urgencia.
- Puede quedar fuera del horario de atención.

**Impacto:**
- Puede alterar la [agenda (o)](#agenda-o).
- Solo se da si hay disponibilidad y el [profesional (s)](#profesional--médico-s) lo permite.
- Es gestionado por la [administradora (s)](#administradora-s).

---

## Demorado_1 (e)

**Noción:**
- Estado cuando el [profesional (s)](#profesional--médico-s) llega tarde.

**Impacto:**
- Se avisa a los [pacientes (s)](#paciente--cliente-s).
- Puede generar [sobreturnos (o)](#sobreturno-o) o reprogramaciones.
- El [paciente (s)](#paciente--cliente-s) puede cancelar el [turno (o)](#turnos-o).

---

## Demorado_2 (e)

**Noción:**
- Estado cuando el [paciente (s)](#paciente--cliente-s) llega tarde.
- Si falta tres veces se cancela el [turno (o)](#turnos-o).

**Impacto:**
- Se intenta contactar al [paciente (s)](#paciente--cliente-s).
- El [turno (o)](#turnos-o) puede perderse o reprogramarse.

---

## Cancelar el turno (v)

**Noción:**
- Acción de suspender un [turno (o)](#turnos-o).

**Impacto:**
- Libera espacio en la [agenda (o)](#agenda-o).
- Puede implicar pérdida de la [seña (o)](#seña-o).
- Si el [paciente (s)](#paciente--cliente-s) falta tres veces, se cancela.
