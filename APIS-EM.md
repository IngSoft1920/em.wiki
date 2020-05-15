### 
### `/incentivos POST`
  - Entrada
    >`{'id_empleado':int}`
    >`{'descripcion':String}`
    >`{'valor':float}`
     

    
`/empleadoTipo GET`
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

### `/creaTurno POST` DHO
  - Entrada:
    >{


       >`'id_empleado':String`

       >`'horarioInicio':String`

       >`'horarioFin':String`

     >}

     >Recibimos (id_turno,id_empleado y horario), y lo 
      insetaremos en la tabla de turnos.
  - Salida
    >`{}`

### `/seleccionaTurno GET` DHO
  - Entrada
    >`{}`
  - Salida
    >{

       >`'id_turno':int`

       >`'id_empleado':String`

       >`'horarioInicio':String`

       >`'horarioFin':String`

     >}
### `/sacaEmpleadoHotel GET` DHO
  - Entrada
    >`{
         >`'id_hotel':int
      }`
  - Salida
    >{

       >`'id_empleado':int`

       >`'id_hotel':String`

       >`'rol':String`

     >}
### `/creaEmpleado POST` CM
  - Entrada
    >{
       >`'id':int`

       >`'nombre':String`

       >`'telefono':String`

       >`'email':String`

       >`'ocupacion':String`
     
       >`'id_hotel':int`
       >`'valor':int`
       >`'fecha_contratacion':Date yyyy/mm/dd`
       >'superior': String (gobernanta o vacío si su ocupación es gobernanta)
       >`'contrasenia':String`
       >`'dias_libres':int[]` (0-6 "lunes-domingo")
     >}

     >Recibimos id_empleado,nombre,telefono, correo y 
      rol (ocupación)
    
  - Salida
    >`{}`

### `/eliminarEmpleado POST` CM
  - Entrada
    >`{'id':int}`
     
  - Salida
    >`{}`

### `/resultadoAusencia POST` CM
  - Entrada
    >`{'id_ausencia':int}`

    >`{'resultado':String}` ///O bien aprobada o denegada

    >`{'motivo':String}`   /// o bien baja o vacaciones

     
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