### `/empleadoTipo GET`
  - Entrada:
    >`{'id_rol':int}`

    > Recibimos el rol del empleado que quiere obtener el 
      cliente   
  - Salida:
    >{

       >`'id_empleado':int`

       >`'nombre':String`

       >`'estado':boolean`

     >}

### `/creaTurno POST`
  - Entrada:
    >{

       >`'id_turno':int`

       >`'id_empleado':String`

       >`'horarioInicio':String`

       >`'horarioFin':String`

     >}

     >Recibimos (id_turno,id_empleado y horario), y lo 
      insetaremos en la tabla de turnos.
  - Salida
    >`{}`

### `/seleccionaTurno GET`
  - Entrada
    >`{}`
  - Salida
    >{

       >`'id_turno':int`

       >`'id_empleado':String`

       >`'horarioInicio':String`

       >`'horarioFin':String`

     >}

### `/creaEmpleado POST` CM
  - Entrada
    >{
       >`'id_empleado':int`

       >`'nombre':String`

       >`'telefono':String`

       >`'correo':String`

       >`'rol':String`
        
       >`'id_hotel':int`

       >`'fecha_contratacion':Date yyyy/mm/dd`
     >}

     >Recibimos id_empleado,nombre,telefono, correo y 
      rol (ocupación)
    
  - Salida
    >`{}`

### `/eliminarEmpleado POST` CM
  - Entrada
    >`{'correo_empleado':String}`
    >Recibimos el correo (email) del empleado que vamos a 
     eliminar
     
  - Salida
    >`{}`

### `/asignaNomina POST`
  - Entrada
    >{
    
     >`'id_empleado':int`

     >`'valor':int`
      
    >}

    >Recibimos el valor de la nomina

  - Salida
    >`{}`

### `/baja GET`
  - Entrada
    >`{'id_empleado':int`} 

    >Recibimos el id del empleado que solicita la baja
       
  - Salida
    >{
    
     >`'id_empleado':int`

     >`'id_baja':int`

     >`'duracion':String`

     >`'estado':boolean`
      
    >}

    >Enviamos información de la baja de un empleado(id del 
     empleado y de la baja, duración y estado)

### `/vacaciones GET`
  - Entrada
    >`{'id_empleado':int}`
     
  - Salida
    >{
    
     >`'id_empleado':int`

     >`'id_vacacion':int`

     >`'duracion':String`

     >`'estado':boolean`
      
    >}

    >Enviamos información de las vacaciones de un empleado

### `/infoEmpleado GET`
  >Obtenemos información de un empleado a través de la BBDD
  - Entrada
    >`{'nombre':String}`
    
  - Salida
    >{
    
     >`'id_empleado':int`

     >`'nombre':String`

     >`'telefono':String`

     >`'correo':String`

     >`'id_rol':int`
      
    >}