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
|contador_hogares_temporales| INT | Cantidad de hogares temporales completados|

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
|busca_hogar_temporal|BOOLEAN|TRUE  si necesita hogar temporal|
|motivo_hogar_temporal|TEXT|Razón(recuperación, falta de espacio en refugio, etc)|
|duracion_estimada_hogar|VARCHAR(50)|Ej:"2-4 semanas"|

## 4. Tabla "HogaresTemporales" *(opcional)*

|      Campo      |                   Tipo                     |        Descripción       |
|-----------------|--------------------------------------------|--------------------------|
| id_hogar (PK)   | INT                                        | Identificador            |
| id_usuario (FK) | INT                                        | Usuario postulante       |
| id_animal (FK)  | INT                                        | Animal acogido           |
| fecha_inicio    | DATE                                       | Inicio del cuidado       |
| fecha_fin       | DATE                                       | Fin estimado             |
| estado          | ENUM('en_proceso','aprobado','finalizado','rechazado', 'cancelado_usuario') | Estado de la postulación |
|motivo_postulacion|TEXT|Por qué quiere ser hogar temporal|
|experiencia_previa|TEXT| Experincia con animales|
|tipo_vivienda|ENUM ("casa", "departamento", "otro"| Tipo de hogar|
|tiene_otras_mascotas|BOLEAN|Si tiene mascotas|
|duracion_disponible|VARCHAR(50)|Ej: "1-3 meses"|
|fecha_postulacion| DATETIME|Cuándo postuló|
|motivo_rechazo| TEXT|Si fue rechazado, por qué|
|motivo_cancelacion| TEXT|Si el usuario cancela, por qué|
|fecha_cancelacion|DATETIME|Cuándo canceló el usuario|
|regiones_postulacion|JSONField|son las regiones de las que acepta animales|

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

## 9. Tabla "HistorialMedico"
Expediente médico completo de cada animal.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_historial (PK) | INT | Identificador |
| id_animal (FK) | INT | Animal |
| tipo_atencion | ENUM('vacuna','desparasitacion','cirugia','consulta','tratamiento','otro') | Tipo |
| descripcion | TEXT | Detalles de la atención |
| veterinario | VARCHAR(100) | Nombre del veterinario |
| clinica | VARCHAR(150) | Clínica donde se atendió |
| fecha | DATE | Fecha de atención |
| proximo_control | DATE | Cuándo debe volver (NULL si no aplica) |
| costo | DECIMAL(10,2) | Costo de la atención |
| documentos_url | VARCHAR(255) | PDF de exámenes, recetas, etc. |
| notas | TEXT | Observaciones adicionales |

## 10. Tabla "CatalogoServicios"
Catálogo estandarizado de servicios veterinarios con costos de referencia.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_servicio (PK) | INT | Identificador |
| categoria | ENUM('vacuna','desparasitacion','cirugia','tratamiento','examen','otro') | Tipo de servicio |
| nombre | VARCHAR(150) | Ej: "Vacuna Antirrábica", "Esterilización Perro Macho" |
| descripcion | TEXT | Detalles del servicio |
| costo_promedio | DECIMAL(10,2) | Costo estándar en CLP |
| especie_aplicable | ENUM('perro','gato','ambos') | A qué animales aplica |
| frecuencia | VARCHAR(50) | Ej: "Anual", "Cada 6 meses", "Una vez" |
| es_obligatorio | BOOLEAN | Si es vacuna/tratamiento obligatorio por ley |
| icono_url | VARCHAR(255) | Ícono representativo (opcional) |
| activo | BOOLEAN | Si está disponible para donaciones |
| fecha_actualizacion | DATETIME | Última actualización de precio |

## 11. Tabla "DonacionesEspecificas"
Donaciones dirigidas a servicios veterinarios concretos.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_donacion_especifica (PK) | INT | Identificador |
| id_donacion (FK) | INT | Referencia a tabla Donaciones |
| id_servicio (FK) | INT | Servicio del catálogo |
| id_animal (FK) | INT | Animal beneficiado (NULL si genérico) |
| id_refugio (FK) | INT | Refugio beneficiado |
| cantidad | INT | Cantidad de servicios (ej: 3 vacunas) |
| monto_unitario | DECIMAL(10,2) | Costo por unidad al momento de la donación |
| estado_uso | ENUM('pendiente','utilizado','parcial') | Si ya se usó la donación |
| fecha_uso | DATETIME | Cuándo se aplicó el servicio |
| notas | TEXT | Observaciones |

## 12. Tabla "ComprobantesServicios"
Evidencia fotográfica y documental de servicios aplicados.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_comprobante (PK) | INT | Identificador |
| id_donacion_especifica (FK) | INT | Donación que se está comprobando |
| id_animal (FK) | INT | Animal que recibió el servicio |
| tipo_documento | ENUM('foto_animal','boleta','receta','carnet_vacuna','otro') | Tipo de evidencia |
| url_archivo | VARCHAR(255) | Ruta del archivo subido |
| descripcion | TEXT | Descripción de la foto/documento |
| fecha_subida | DATETIME | Cuándo se subió |
| subido_por | INT | FK a Usuarios (quien subió) |
| verificado | BOOLEAN | Si admin ReCo lo verificó |
| fecha_verificacion | DATETIME | Cuándo se verificó |

## 13. Tabla "NecesidadesRefugio" *(opcional)*
Lista de deseos/necesidades urgentes de cada refugio.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_necesidad (PK) | INT | Identificador |
| id_refugio (FK) | INT | Refugio que necesita |
| tipo | ENUM('alimento','medicamento','servicio','articulo','otro') | Categoría |
| descripcion | VARCHAR(200) | Ej: "10kg alimento para cachorros" |
| monto_necesario | DECIMAL(10,2) | Costo total |
| monto_recaudado | DECIMAL(10,2) | Lo que ya se ha conseguido |
| prioridad | ENUM('baja','media','alta','urgente') | Nivel de urgencia |
| estado | ENUM('activa','cumplida','cancelada') | Estado |
| fecha_creacion | DATETIME | Cuándo se publicó |
| fecha_limite | DATE | Fecha límite (opcional) |
| imagen_url | VARCHAR(255) | Foto del ítem/animal |

## 14. Tabla "PerfilAdoptante" *(opcional - para sistema de matching)*
Perfil de preferencias del adoptante para mejorar el matching con animales.

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_perfil (PK) | INT | Identificador |
| id_usuario (FK) | INT | Usuario |
| tipo_vivienda | ENUM('casa','depto') | Tipo de hogar |
| tiene_patio | BOOLEAN | Si tiene espacio exterior |
| horas_disponibles | ENUM('muchas','algunas','pocas') | Tiempo libre |
| nivel_energia | ENUM('activo','moderado','tranquilo') | Estilo de vida |
| tiene_mascotas | BOOLEAN | Si ya tiene mascotas |
| tiene_ninos | BOOLEAN | Si hay niños en casa |
| experiencia_previa | BOOLEAN | Si ha tenido mascotas antes |
