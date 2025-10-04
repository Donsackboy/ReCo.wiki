# 1. Requerimientos Funcionales

La plataforma debe permitir:

- **Homepage y Header**
    
    - Página de inicio con visión general del proyecto (**Prioridad Alta**).
        
    - Barra de navegación con acceso a secciones principales (**Prioridad Alta**).
        
- **Gestión de Refugios**
    
    - Visualizar listado de refugios asociados (**Prioridad Alta**).
        
    - Ficha individual de cada refugio con:
        
        - Descripción breve del refugio.
            
        - Galería de animales rescatados (**Prioridad Media**).
            
        - Información de donación (**Prioridad Alta**).
            
        - Calendario de eventos (**Prioridad Baja**, planificado para etapas posteriores).
            
    - CRUD de refugios gestionado por el Admin (**Prioridad Alta**).
        
    - CRUD de animales y datos del refugio realizado por los propios refugios (**Prioridad Alta**).
        
- **Gestión de Insumos**
    
    - Sección con costos referenciales de insumos veterinarios y de cuidado (**Prioridad Media**).
        
    - CRUD para agregar/editar insumos (**Prioridad Media**).
        
- **Gestión de Usuarios**
    
    - Roles de usuario:
        
        - **Admin:** gestión global de la plataforma (**Prioridad Alta**).
            
        - **Refugio:** gestión del perfil y animales del refugio (**Prioridad Alta**).
            
        - **Usuario:** perfil de visitantes con registro y acceso limitado (**Prioridad Baja**, dejar al final).
            

---

# 2. Requerimientos No Funcionales

- **Usabilidad:** interfaz intuitiva y accesible.
    
- **Escalabilidad:** permitir integrar más refugios y usuarios sin comprometer el rendimiento.
    
- **Seguridad:** manejo seguro de datos sensibles (donaciones, cuentas de refugio).
    
- **Disponibilidad:** despliegue en un servidor remoto con acceso público.
    
- **Mantenibilidad:** código modular con buenas prácticas para facilitar futuras actualizaciones.
    