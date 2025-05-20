# Wiki de Gestión de Turnos Médicos

## Índice
- [1. SUJETOS](#1-sujetos)  
  - [Administradora (s)](#término-administradora)  
  - [Profesional (s)](#término-profesional)  
  - [Paciente (s)](#término-paciente)
- [2. OBJETOS](#2-objetos)  
  - [Agenda física (o)](#término-agenda-física)  
  - [Historia clínica (o)](#término-historia-clínica)  
  - [Seña (o)](#término-seña)
- [3. VERBOS](#3-verbos)  
  - [Filtrar consultas (v)](#término-filtrar-consultas)  
  - [Asignar turno (v)](#término-asignar-turno)  
  - [Gestionar demora (v)](#término-gestionar-demora)
- [4. ESTADOS](#4-estados)  
  - [Turno activo (e)](#término-turno-activo)  
  - [Cancelado (e)](#término-cancelado)  
  - [Urgencia (e)](#término-urgencia)

## 1. SUJETOS

### Término: Administradora
**Noción:** Persona encargada de gestionar turnos, historias clínicas y comunicación con [pacientes (s)](#término-paciente) y [profesionales (s)](#término-profesional).  
**Impacto:**
- Agenda turnos (físicos/digitales).
- [Filtra consultas (v)](#término-filtrar-consultas) iniciales.
- Asigna señas y horarios.
- Comunica cambios a [profesionales (s)](#término-profesional) y [pacientes (s)](#término-paciente).

### Término: Profesional
**Noción:** Especialista (ej: kinesióloga, osteópata) que atiende en días/horarios fijos.  
**Impacto:**
- Recibe [agenda (o)](#término-agenda-física) diaria de turnos.
- Atiende [pacientes (s)](#término-paciente) según [historial clínico (o)](#término-historia-clínica).
- Informa demoras o cancelaciones.

### Término: Paciente
**Noción:** Persona que solicita [turno (v)](#término-asignar-turno) para consulta médica o tratamiento.  
**Impacto:**
- Contacta por redes/WhatsApp/presencial.
- Paga [seña (o)](#término-seña) (25% del valor).
- Proporciona datos básicos (nombre).

## 2. OBJETOS

### Término: Agenda física
**Noción:** Libro/manual donde se registran turnos, especialidades y datos del [paciente (s)](#término-paciente).  
**Impacto:**
- Única fuente de verdad para la [administradora (s)](#término-administradora).
- Se actualiza manualmente con reservas/cancelaciones.
- Base para generar recordatorios.

### Término: Historia clínica
**Noción:** Documento (físico/digital en Word) con antecedentes médicos del [paciente (s)](#término-paciente).  
**Impacto:**
- Se actualiza en cada consulta.
- Solo accesible para el [profesional (s)](#término-profesional) tratante (excepto casos interdisciplinarios).

### Término: Seña
**Noción:** Pago inicial (25% del valor) para reservar [turno (v)](#término-asignar-turno).  
**Impacto:**
- Garantiza compromiso del [paciente (s)](#término-paciente).
- No reembolsable en no-show.
- Se registra en [agenda física (o)](#término-agenda-física).

## 3. VERBOS

### Término: Filtrar consultas
**Noción:** Evaluar mensajes iniciales (redes/WhatsApp) para derivar a especialidad correcta.  
**Impacto:**
- Reduce turnos mal asignados.
- Requiere preguntas clave (ej: "¿Qué dolor tiene?").

### Término: Asignar turno
**Noción:** Reservar horario según disponibilidad y especialidad.  
**Impacto:**
- Consume espacio en [agenda física (o)](#término-agenda-física).
- Genera recordatorio 24h antes.
- Prioriza sobre-turnos/[urgencias (e)](#término-urgencia).

### Término: Gestionar demora
**Noción:** Avisar a [pacientes (s)](#término-paciente) si un [profesional (s)](#término-profesional) se retrasa.  
**Impacto:**
- Reorganiza turnos posteriores.
- Puede derivar en reprogramación o devolución de [seña (o)](#término-seña).

## 4. ESTADOS

### Término: Turno activo
**Noción:** [Paciente (s)](#término-paciente) confirmó asistencia y pagó [seña (o)](#término-seña).  
**Impacto:**
- Aparece en [agenda física (o)](#término-agenda-física).
- [Profesional (s)](#término-profesional) recibe [historial clínico (o)](#término-historia-clínica) previo.

### Término: Cancelado
**Noción:** [Paciente (s)](#término-paciente) no asiste sin aviso.  
**Impacto:**
- Se registra en historial.
- Tras 3 incumplimientos, se bloquean futuros turnos.

### Término: Urgencia
**Noción:** [Turno (v)](#término-asignar-turno) prioritario por gravedad.  
**Impacto:**
- Se agenda fuera de horario habitual (ej: 8 AM o 6:30 PM).
- Comunica al [profesional (s)](#término-profesional) para ajustar agenda.
