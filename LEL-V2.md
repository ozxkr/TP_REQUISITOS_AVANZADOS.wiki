# Wiki de Gestión de Turnos Médicos

## Índice
- [1. SUJETOS](#1-sujetos)
 - [Administradora](#término-administradora)
 - [Profesional](#término-profesional)
 - [Paciente](#término-paciente)
- [2. OBJETOS](#2-objetos)
 - [Agenda física](#término-agenda-física)
 - [Historia clínica](#término-historia-clínica)
 - [Seña](#término-seña)
- [3. VERBOS](#3-verbos)
 - [Filtrar consultas](#término-filtrar-consultas)
 - [Asignar turno](#término-asignar-turno)
 - [Gestionar demora](#término-gestionar-demora)
- [4. ESTADOS](#4-estados)
 - [Turno activo](#término-turno-activo)
 - [Cancelado](#término-cancelado)
 - [Urgencia](#término-urgencia)

## 1. SUJETOS

### Término: Administradora
**Noción:** Persona encargada de gestionar turnos, historias clínicas y comunicación con [pacientes](#término-paciente) y [profesionales](#término-profesional).
**Impacto:**
- Agenda turnos (físicos/digitales).
- [Filtra consultas](#término-filtrar-consultas) iniciales.
- Asigna señas y horarios.
- Comunica cambios a [profesionales](#término-profesional) y [pacientes](#término-paciente).

### Término: Profesional
**Noción:** Especialista (ej: kinesióloga, osteópata) que atiende en días/horarios fijos.
**Impacto:**
- Recibe [agenda](#término-agenda-física) diaria de turnos.
- Atiende [pacientes](#término-paciente) según [historial clínico](#término-historia-clínica).
- Informa demoras o cancelaciones.

### Término: Paciente
**Noción:** Persona que solicita [turno](#término-asignar-turno) para consulta médica o tratamiento.
**Impacto:**
- Contacta por redes/WhatsApp/presencial.
- Paga [seña](#término-seña) (25% del valor).
- Proporciona datos básicos (nombre).

## 2. OBJETOS

### Término: Agenda física
**Noción:** Libro/manual donde se registran turnos, especialidades y datos del [paciente](#término-paciente).
**Impacto:**
- Única fuente de verdad para la [administradora](#término-administradora).
- Se actualiza manualmente con reservas/cancelaciones.
- Base para generar recordatorios.

### Término: Historia clínica
**Noción:** Documento (físico/digital en Word) con antecedentes médicos del [paciente](#término-paciente).
**Impacto:**
- Se actualiza en cada consulta.
- Solo accesible para el [profesional](#término-profesional) tratante (excepto casos interdisciplinarios).

### Término: Seña
**Noción:** Pago inicial (25% del valor) para reservar [turno](#término-asignar-turno).
**Impacto:**
- Garantiza compromiso del [paciente](#término-paciente).
- No reembolsable en no-show.
- Se registra en [agenda física](#término-agenda-física).

## 3. VERBOS

### Término: Filtrar consultas
**Noción:** Evaluar mensajes iniciales (redes/WhatsApp) para derivar a especialidad correcta.
**Impacto:**
- Reduce turnos mal asignados.
- Requiere preguntas clave (ej: "¿Qué dolor tiene?").

### Término: Asignar turno
**Noción:** Reservar horario según disponibilidad y especialidad.
**Impacto:**
- Consume espacio en [agenda física](#término-agenda-física).
- Genera recordatorio 24h antes.
- Prioriza sobre-turnos/[urgencias](#término-urgencia).

### Término: Gestionar demora
**Noción:** Avisar a [pacientes](#término-paciente) si un [profesional](#término-profesional) se retrasa.
**Impacto:**
- Reorganiza turnos posteriores.
- Puede derivar en reprogramación o devolución de [seña](#término-seña).

## 4. ESTADOS

### Término: Turno activo
**Noción:** [Paciente](#término-paciente) confirmó asistencia y pagó [seña](#término-seña).
**Impacto:**
- Aparece en [agenda física](#término-agenda-física).
- [Profesional](#término-profesional) recibe [historial clínico](#término-historia-clínica) previo.

### Término: Cancelado
**Noción:** [Paciente](#término-paciente) no asiste sin aviso.
**Impacto:**
- Se registra en historial.
- Tras 3 incumplimientos, se bloquean futuros turnos.

### Término: Urgencia
**Noción:** [Turno](#término-asignar-turno) prioritario por gravedad.
**Impacto:**
- Se agenda fuera de horario habitual (ej: 8 AM o 6:30 PM).
- Comunica al [profesional](#término-profesional) para ajustar agenda.