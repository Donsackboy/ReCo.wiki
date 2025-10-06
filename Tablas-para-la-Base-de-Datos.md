## 1.Tabla "Usuarios"
Guarda los datos generales de todas las personas (adoptantes, donantes, voluntarios, etc.).

|        Campo         |      Tipo     |                            Descripción                                |
|----------------------|---------------|-----------------------------------------------------------------------|
| id_usuario (PK       |      INT      |                       Identificador único                             |
|    nombre            |  VARCHAR(100) |                         Nombre Completo                               |
|     email            |  VARCHAR(100) |                        Correo de usuario                              |
|   contraseña         |  VARCHAR(255) |                      Hash de la contraseña                            |
|    teléfono          |  VARCHAR(20)  |                       Teléfono de contacto                            |   
|   dirección          |  VARCHAR(150) |                            Domicilio                                  |
| tipo_usuario         |     ENUM      |                         Rol en el sistema                             |
|contador_voluntariados|      INT      |Cantidad de veces que ha sido voluntario (se actualiza automáticamente)|

## 2. Tabla "Refugios"
Información de cada refugio conectado a la red ReCo.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_refugio (PK) | INT | Identificador |
| nombre | VARCHAR(100) | Nombre del refugio |
| dirección | VARCHAR(150) | Ubicación |
| correo_contacto | VARCHAR(100) | Email de contacto |
| teléfono | VARCHAR(20) | Teléfono |
| descripción | TEXT | Breve descripción del refugio |
| latitud | DECIMAL(10,8) | Latitud GPS |
| longitud | DECIMAL(11,8) | Longitud GPS |
| direccion_completa | VARCHAR(255) | Dirección completa para mostrar |
| comuna | VARCHAR(100) | Comuna (para filtros) |
| region | VARCHAR(100) | Región (para filtros) |

## 3. Tabla "Animales"
Registra los animales disponibles, adoptados o en hogar temporal.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_animal (PK) | INT | Identificador |
| nombre | VARCHAR(100) | Nombre del animal |
| especie | VARCHAR(50) | Perro, gato, etc. |
| edad | INT | Edad |
| estado | ENUM('disponible','adoptado','en_hogar_temporal') | Estado actual |
| id_refugio (FK) | INT | Refugio responsable |

## 4. Tabla "HogaresTemporales" *(opcional)*

|      Campo      |                   Tipo                     |        Descripción       |
|-----------------|--------------------------------------------|--------------------------|
| id_hogar (PK)   | INT                                        | Identificador            |
| id_usuario (FK) | INT                                        | Usuario postulante       |
| id_animal (FK)  | INT                                        | Animal acogido           |
| fecha_inicio    | DATE                                       | Inicio del cuidado       |
| fecha_fin       | DATE                                       | Fin estimado             |
| estado          | ENUM('en_proceso','aprobado','finalizado') | Estado de la postulación |

## 5. Tabla "Donaciones"
Control de las donaciones únicas y recurrentes (suscripciones).

| Campo | Tipo | Descripción |
|------------------|------------------------------------------|-------------|
| id_donacion (PK) | INT                                      | Identificador |
| id_usuario (FK)  | INT                                      | Donante |
| id_refugio (FK)  | INT                                      | Refugio beneficiado |
| monto            | DECIMAL(10,2)                            | Monto donado |
| tipo             | ENUM('única','recurrente')               | Tipo de donación |
| fecha            | DATETIME                                 | Fecha de la transacción |
| estado           | ENUM('pendiente','completada','fallida') | Estado |
| transbank_token  | VARCHAR(255)                             | Token/ID de pago seguro |

🔸 Las donaciones recurrentes se manejan creando una **suscripción** que guarda el token de Transbank. Luego un **cron job o webhook** ejecuta las transacciones mensuales automáticamente.

## 6. Tabla "Suscripciones"
Para gestionar donaciones automáticas.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_suscripcion (PK) | INT | Identificador |
| id_usuario (FK) | INT | Donante |
| id_refugio (FK) | INT | Refugio |
| monto_mensual | DECIMAL(10,2) | Monto fijo mensual |
| estado | ENUM('activa','pausada','cancelada') | Estado actual |
| fecha_inicio | DATE | Fecha de creación |
| fecha_proximo_cobro | DATE | Siguiente fecha programada |

## 7. Tabla "Eventos"
Eventos donde se pueden inscribir voluntarios.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_evento (PK) | INT | Identificador |
| id_refugio (FK) | INT | Refugio organizador |
| nombre | VARCHAR(100) | Nombre del evento |
| fecha | DATE | Fecha del evento |
| lugar | VARCHAR(150) | Lugar |
| descripción | TEXT | Detalles del evento |

## 8. Tabla "InscripcionesEvento"
Tabla intermedia (N:N) entre `Usuarios` y `Eventos`.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_inscripcion (PK) | INT | Identificador |
| id_usuario (FK) | INT | Voluntario inscrito |
| id_evento (FK) | INT | Evento al que se inscribe |
| asistencia | BOOLEAN | `TRUE` si asistió (marcado por el refugio) |

🔸 Cuando `asistencia = TRUE`, el sistema **incrementa automáticamente** el campo `contador_voluntariados` del usuario.
