# Modelo de Dominio (DER) — Calendis

**Proyecto:** Sistema Integral de Gestión y Seguimiento de Calendarios de Vacunación (Calendis)
**Grupo:** 5313 — UTN 2026
**Fuente:** Documento de Alcance, Historias de Usuario y Documento de Arquitectura.

Modelo pensado para la base **OLTP (PostgreSQL)** del monolito modular, con multi-tenancy
lógica (Row-Level Security por `organizacion`).

---

## Diagrama Entidad-Relación

```mermaid
erDiagram
    ORGANIZACION ||--o{ USUARIO : "agrupa"  ## uno a muchos
    ORGANIZACION ||--o{ PACIENTE : "registra"  ##uno a muchos
    ORGANIZACION ||--o{ CALENDARIO : "administra" ##uno a muchos
    ORGANIZACION ||--o{ CENTRO_VACUNACION : "opera" ##uno a muchos

    USUARIO ||--o{ USUARIO_ROL : "posee"           ##esto es un mucho a muchos
    ROL     ||--o{ USUARIO_ROL : "asignado en"
    USUARIO ||--o| PROFESIONAL_SALUD : "es"
    USUARIO ||--o| PACIENTE : "autogestiona"
    USUARIO ||--o{ LOG_AUDITORIA : "genera"

    PACIENTE ||--o{ PACIENTE_TUTOR : "tiene"
    TUTOR    ||--o{ PACIENTE_TUTOR : "responsable de"
    PACIENTE ||--|| DOMICILIO : "reside en"
    PACIENTE ||--o{ PACIENTE_CONDICION : "presenta"
    CONDICION_BASE ||--o{ PACIENTE_CONDICION : "aplica a"
    PACIENTE ||--o{ APLICACION_VACUNA : "recibe"
    PACIENTE ||--o{ RECOMENDACION : "obtiene"
    PACIENTE ||--o{ ALERTA : "motiva"
    PACIENTE ||--o{ INTERACCION_BOT : "participa en"

    CALENDARIO ||--o{ VERSION_CALENDARIO : "versiona"
    VERSION_CALENDARIO ||--o{ ESQUEMA_VACUNACION : "contiene"
    VACUNA ||--o{ ESQUEMA_VACUNACION : "define"
    PERFIL_PACIENTE ||--o{ ESQUEMA_VACUNACION : "aplica a"
    ESQUEMA_VACUNACION ||--o{ DOSIS_ESQUEMA : "compone"
    ESQUEMA_VACUNACION ||--o{ REGLA_ELEGIBILIDAD : "condiciona"
    CONDICION_BASE ||--o{ REGLA_ELEGIBILIDAD : "referencia"

    VACUNA ||--o{ LOTE : "se fabrica en"
    VACUNA ||--o{ APLICACION_VACUNA : "es aplicada como"
    DOSIS_ESQUEMA ||--o{ APLICACION_VACUNA : "corresponde a"
    LOTE ||--o{ APLICACION_VACUNA : "trazabiliza"
    PROFESIONAL_SALUD ||--o{ APLICACION_VACUNA : "registra"
    CENTRO_VACUNACION ||--o{ APLICACION_VACUNA : "sede de"
    CENTRO_VACUNACION ||--|| DOMICILIO : "ubicado en"

    RECOMENDACION ||--o{ RECOMENDACION_ITEM : "detalla"
    VERSION_CALENDARIO ||--o{ RECOMENDACION : "sustenta"
    VACUNA ||--o{ RECOMENDACION_ITEM : "sugiere"
    ESQUEMA_VACUNACION ||--o{ RECOMENDACION_ITEM : "propone"
    PROFESIONAL_SALUD ||--o{ RECOMENDACION : "solicita"

    ALERTA ||--o{ NOTIFICACION : "se envía por"
    INTERACCION_BOT ||--o| APLICACION_VACUNA : "confirma"

    ORGANIZACION {
        int    id_organizacion PK
        string nombre
        string tipo "GUBERNAMENTAL|PRIVADO|PROFESIONAL"
        string cuit
        date   fecha_alta
        bool   activo
    }

    USUARIO {
        int    id_usuario PK                  ##esto habria que reverlo, por que me acuerdo que en diseño lo tomaban como erroneo, pero al ser un sistema mas complejo
        int    id_organizacion FK               podría tener sentido, ya que tambien deberían existir clavs y roles por usuario.
        string cognito_sub "UK"
        string email "UK"
        string nombre
        bool   activo
    }

    ROL {
        int    id_rol PK
        string nombre "ADMINISTRADOR|EQUIPO_SALUD|PACIENTE|TUTOR"
    }

    USUARIO_ROL {
        int id_usuario PK,FK                   ##me lo genero claude, pero conceptualmente es un mucho a muchos, un usuario puede tener muchos roles y un rol muchos
        int id_rol PK,FK                            usuarios.
    }

    PROFESIONAL_SALUD {
        int    id_profesional PK
        int    id_usuario FK
        string matricula "UK"
        string especialidad
    }

    PACIENTE {
        int    id_paciente PK
        int    id_organizacion FK
        int    id_usuario FK "nullable"
        int    id_domicilio FK
        string dni "UK por organizacion"
        string nombre
        string apellido
        date   fecha_nacimiento
        char   sexo
        decimal peso_nacimiento
    }

    TUTOR {
        int    id_tutor PK
        string dni
        string nombre
        string apellido
        string telefono
    }

    PACIENTE_TUTOR {
        int    id_paciente PK,FK
        int    id_tutor PK,FK
        string relacion "PADRE|MADRE|TUTOR_LEGAL"
    }

    DOMICILIO {
        int     id_domicilio PK
        string  calle
        string  numero
        string  localidad
        string  cp
        decimal latitud
        decimal longitud
    }

    CONDICION_BASE {
        int    id_condicion PK
        string nombre "HIV|ONCOLOGICO|EMBARAZO|PREMATURO|..."
        string descripcion
        bool   es_temporal
    }

    PACIENTE_CONDICION {
        int  id_paciente PK,FK
        int  id_condicion PK,FK
        date fecha_inicio
        date fecha_fin "nullable"
    }

    CALENDARIO {
        int    id_calendario PK
        int    id_organizacion FK
        string nombre
        string ambito "NACIONAL|PRIVADO"
        string pais
    }

    VERSION_CALENDARIO {
        int    id_version PK
        int    id_calendario FK
        int    numero_version
        date   fecha_publicacion
        string estado "BORRADOR|VIGENTE|HISTORICO"
        int    publicado_por FK "usuario admin"
    }

    VACUNA {
        int    id_vacuna PK
        string nombre
        string enfermedad_previene
        bool   aprobada_anmat
        bool   es_marcadora "OMS: BCG, pentavalente, etc."
    }

    PERFIL_PACIENTE {
        int    id_perfil PK
        string nombre "ESTANDAR|PREMATURO|HIV|EMBARAZADA|..."
        string descripcion
    }

    ESQUEMA_VACUNACION {
        int    id_esquema PK
        int    id_version FK
        int    id_vacuna FK
        int    id_perfil FK
        bool   es_recupero
        string descripcion
    }

    DOSIS_ESQUEMA {
        int  id_dosis PK
        int  id_esquema FK
        int  orden
        int  edad_min_dias
        int  edad_max_dias
        int  intervalo_min_dias
        int  intervalo_max_dias
        bool es_refuerzo
    }

    REGLA_ELEGIBILIDAD {
        int    id_regla PK
        int    id_esquema FK
        int    id_condicion FK "nullable"
        string tipo "INDICACION|CONTRAINDICACION"
        string atributo "EDAD|PESO|CONDICION|SEXO"
        string operador ">=|<=|=|!="
        string valor
    }

    LOTE {
        int    id_lote PK
        int    id_vacuna FK
        string numero_lote
        string fabricante
        date   fecha_vencimiento
    }

    APLICACION_VACUNA {
        int    id_aplicacion PK
        int    id_paciente FK
        int    id_vacuna FK
        int    id_dosis FK "nullable"
        int    id_lote FK "nullable"
        int    id_profesional FK "nullable"
        int    id_centro FK "nullable"
        date   fecha_aplicacion
        string lugar
        string origen "SISTEMA|MANUAL|BOT"
    }

    RECOMENDACION {
        int  id_recomendacion PK
        int  id_paciente FK
        int  id_profesional FK "solicitante, nullable"
        int  id_version FK
        date fecha_generacion
    }

    RECOMENDACION_ITEM {
        int    id_item PK
        int    id_recomendacion FK
        int    id_vacuna FK
        int    id_esquema FK
        string estado "AL_DIA|PENDIENTE|VENCIDA|RECUPERO"
        date   fecha_sugerida
        int    dosis_sugerida
    }

    ALERTA {
        int    id_alerta PK
        int    id_paciente FK
        int    id_profesional FK "destinatario, nullable"
        string tipo "PROXIMA_DOSIS|RETRASO|VENTANA_CRITICA"
        string motivo
        date   fecha_generacion
        string estado "GENERADA|ENVIADA|RESUELTA"
    }

    NOTIFICACION {
        int    id_notificacion PK
        int    id_alerta FK
        string canal "WHATSAPP|EMAIL"
        string destinatario
        string estado_envio "PENDIENTE|ENVIADA|FALLIDA"
        date   fecha_envio
        string respuesta "nullable"
    }

    INTERACCION_BOT {
        int    id_interaccion PK
        int    id_paciente FK
        int    id_aplicacion FK "generada, nullable"
        string canal "WHATSAPP"
        date   fecha
        string tipo "CONFIRMACION_VACUNA|CONSULTA"
        string contenido
    }

    LOG_AUDITORIA {
        int    id_log PK
        int    id_usuario FK
        string entidad
        int    id_entidad
        string accion "ALTA|MODIFICACION|BAJA|CONSULTA"
        date   fecha
        string datos_antes
        string datos_despues
    }
```

---

## Entidades por bounded context

| Contexto (módulo) | Entidades |
|---|---|
| **Tenancy / Identidad** | `ORGANIZACION`, `USUARIO`, `ROL`, `USUARIO_ROL`, `PROFESIONAL_SALUD` |
| **Pacientes** | `PACIENTE`, `TUTOR`, `PACIENTE_TUTOR`, `DOMICILIO`, `CONDICION_BASE`, `PACIENTE_CONDICION` |
| **Calendario / Esquemas** | `CALENDARIO`, `VERSION_CALENDARIO`, `VACUNA`, `PERFIL_PACIENTE`, `ESQUEMA_VACUNACION`, `DOSIS_ESQUEMA`, `REGLA_ELEGIBILIDAD` |
| **Aplicaciones / Historial** | `APLICACION_VACUNA`, `LOTE` |
| **Motor de recomendación** | `RECOMENDACION`, `RECOMENDACION_ITEM` |
| **Alertas / Mensajería / Bot** | `ALERTA`, `NOTIFICACION`, `INTERACCION_BOT` |
| **Infraestructura / Compliance** | `CENTRO_VACUNACION`, `LOG_AUDITORIA` |

---

## Notas de diseño

- **Multi-tenancy:** `ORGANIZACION` es el tenant. `PACIENTE`, `CALENDARIO`, `USUARIO` y
  `CENTRO_VACUNACION` cuelgan de él; el aislamiento se refuerza con Row-Level Security.
  El DNI del paciente es único **por organización**, no global (un paciente puede existir
  en varios centros — HU: "confirmar el acceso del nuevo centro").
- **Versionado de calendario:** `CALENDARIO 1—N VERSION_CALENDARIO`. Los esquemas y reglas
  cuelgan de la **versión**, preservando el histórico (RNF de Flexibilidad/trazabilidad).
- **Esquemas alternativos:** para una misma `VACUNA` hay N `ESQUEMA_VACUNACION`, uno por
  `PERFIL_PACIENTE` (estándar, prematuro, HIV, embarazada…) y con `es_recupero` para los
  esquemas de recupero.
- **Motor de reglas:** `REGLA_ELEGIBILIDAD` modela indicaciones y **contraindicaciones**
  (HU H0009) como datos en la BD, no en el código (RNF Flexibilidad). Puede referenciar
  una `CONDICION_BASE`.
- **Origen de la aplicación:** `APLICACION_VACUNA.origen` distingue carga por el sistema,
  manual o vía bot (HU H0002/H0012 — distinción visual). `id_lote` opcional (H0013).
- **Recomendación:** es una foto calculada (`RECOMENDACION` + `RECOMENDACION_ITEM`) del
  estado del paciente contra una versión del calendario; cada ítem lleva estado
  al día / pendiente / vencida / recupero (HU H0008, H0010, H0011).
- **Alertas y bot:** `ALERTA` genera `NOTIFICACION` por canal (WhatsApp/Email vía SQS);
  la respuesta del paciente por bot (`INTERACCION_BOT`) puede generar una `APLICACION_VACUNA`.
- **Auditoría (HIPAA):** `LOG_AUDITORIA` conserva trazabilidad de accesos y cambios
  (retención mínima 6 años).
- **Fuera del núcleo OLTP:** los **reportes/estadísticas** (vacunas marcadoras OMS,
  cobertura por edad) se resuelven en la instancia **OLAP** (CQRS) que alimenta los
  dashboards de Google Data Studio; por eso no se modelan como tablas transaccionales aquí.
