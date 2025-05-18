# Wiki de Gestión de Turnos Médicos

## Índice
- [1. SUJETOS](#1-sujetos)
 - [Administradora](#administradora)
 - [Profesional](#profesional)
 - [Paciente](#paciente)
- [2. OBJETOS](#2-objetos)
 - [Agenda física](#agenda-física)
 - [Historia clínica](#historia-clínica)
 - [Seña](#seña)
- [3. VERBOS](#3-verbos)
 - [Filtrar consultas](#filtrar-consultas)
 - [Asignar turno](#asignar-turno)
 - [Gestionar demora](#gestionar-demora)
- [4. ESTADOS](#4-estados)
 - [Turno activo](#turno-activo)
 - [Cancelado](#cancelado)
 - [Urgencia](#urgencia)

## 1. SUJETOS

### <a id="administradora"></a>Término: Administradora
**Noción:** Persona encargada de gestionar turnos, historias clínicas y comunicación con [pacientes](#paciente) y [profesionales](#profesional).
**Impacto:**
- Agenda turnos (físicos/digitales).
- [Filtra consultas](#filtrar-consultas) iniciales.
- Asigna señas y horarios.
- Comunica cambios a [profesionales](#profesional) y [pacientes](#paciente).

### <a id="profesional"></a>Término: Profesional
**Noción:** Especialista (ej: kinesióloga, osteópata) que atiende en días/horarios fijos.
**Impacto:**
- Recibe [agenda](#agenda-física) diaria de turnos.
- Atiende [pacientes](#paciente) según [historial clínico](#historia-clínica).
- Informa demoras o cancelaciones.

### <a id="paciente"></a>Término: Paciente
**Noción:** Persona que solicita [turno](#asignar-turno) para consulta médica o tratamiento.
**Impacto:**
- Contacta por redes/WhatsApp/presencial.
- Paga [seña](#seña) (25% del valor).
- Proporciona datos básicos (nombre).

## 2. OBJETOS

### <a id="agenda-física"></a>Término: Agenda física
**Noción:** Libro/manual donde se registran turnos, especialidades y datos del [paciente](#paciente).
**Impacto:**
- Única fuente de verdad para la [administradora](#administradora).
- Se actualiza manualmente con reservas/cancelaciones.
- Base para generar recordatorios.

### <a id="historia-clínica"></a>Término: Historia clínica
**Noción:** Documento (físico/digital en Word) con antecedentes médicos del [paciente](#paciente).
**Impacto:**
- Se actualiza en cada consulta.
- Solo accesible para el [profesional](#profesional) tratante (excepto casos interdisciplinarios).

### <a id="seña"></a>Término: Seña
**Noción:** Pago inicial (25% del valor) para reservar [turno](#asignar-turno).
**Impacto:**
- Garantiza compromiso del [paciente](#paciente).
- No reembolsable en no-show.
- Se registra en [agenda física](#agenda-física).

## 3. VERBOS

### <a id="filtrar-consultas"></a>Término: Filtrar consultas
**Noción:** Evaluar mensajes iniciales (redes/WhatsApp) para derivar a especialidad correcta.
**Impacto:**
- Reduce turnos mal asignados.
- Requiere preguntas clave (ej: "¿Qué dolor tiene?").

### <a id="asignar-turno"></a>Término: Asignar turno
**Noción:** Reservar horario según disponibilidad y especialidad.
**Impacto:**
- Consume espacio en [agenda física](#agenda-física).
- Genera recordatorio 24h antes.
- Prioriza sobre-turnos/[urgencias](#urgencia).

### <a id="gestionar-demora"></a>Término: Gestionar demora
**Noción:** Avisar a [pacientes](#paciente) si un [profesional](#profesional) se retrasa.
**Impacto:**
- Reorganiza turnos posteriores.
- Puede derivar en reprogramación o devolución de [seña](#seña).

## 4. ESTADOS

### <a id="turno-activo"></a>Término: Turno activo
**Noción:** [Paciente](#paciente) confirmó asistencia y pagó [seña](#seña).
**Impacto:**
- Aparece en [agenda física](#agenda-física).
- [Profesional](#profesional) recibe [historial clínico](#historia-clínica) previo.

### <a id="cancelado"></a>Término: Cancelado
**Noción:** [Paciente](#paciente) no asiste sin aviso.
**Impacto:**
- Se registra en historial.
- Tras 3 incumplimientos, se bloquean futuros turnos.

### <a id="urgencia"></a>Término: Urgencia
**Noción:** [Turno](#asignar-turno) prioritario por gravedad.
**Impacto:**
- Se agenda fuera de horario habitual (ej: 8 AM o 6:30 PM).
- Comunica al [profesional](#profesional) para ajustar agenda.