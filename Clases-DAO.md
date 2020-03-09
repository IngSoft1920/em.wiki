### public class BajaDAO
`public static List<BajaModel> BajaModelSacaBajas(int id_empleado)`
> Envía la baja con el id_empleado(es un int) que la pide junto con su id_baja (int), duracion (String) y estado (boolean)
### 
`public static void editaBaja(BajaBean baja)`
> Cambia el estado (boolean) de la baja que le llega (BajaBean)
### 
`public static void insertaBaja(int id_empleado,String duracion)`
> Inserta una nueva baja con su id_empleado y duración
### public class EmpleadoDAO
`public static EmpleadoModel sacaEmpleados()`
> Envía todos los empleados, es decir su id_empleado (int) junto con su id_turno (int)
### 
`public static List<EmpleadoModelC2> sacaEmpleados2(int id_rol)`
> Envía los empleados correspondientes a un rol, envía su id_empleado (int), nombre (String) y estado (boolean)
### 
`public static List<EmpleadoModelC3> sacaEmpleados3(int id_hotel)`
> Envía los empleados correspondientes a un hotel, envía su id_empleado (int), id_hotel(int) y nombre_rol (String)
### 
`public static void añadirEmpleado(int id_empleado, String nombre, String telefono, String correo)`
> Inserta en la base de datos los empleados con su id_empleado (int),nombre (String),teléfono (String) y correo (String)
### 
`public static void eliminarEmpleado(String correo)`
> Elimina un empleado de una base de datos a partir de su correo.
### 
`public static DatoEmpleadoBean sacaEmpleado(int id_empleado)`
> Envía los datos del empleado correspondiente al id, envía su nombre (String), telefono (String), correo (String) y nombre_rol (Nombre_rol)
### public class NominaDAO
`public static void asignarNomina(int id_Empleado,int sueldo)`
> Inserta en la base de datos las nominas, con su id_empleado (int) y sueldo (int)
### 
`public static List<NominaModel> verNomina(int id_Empleado)`
> Envía la nómina que corresponde con su id_Empleado, envia su id_nomina(int), id_empleado(int), id_incentivo(int), id_sueldo(int), valor(int)
### public class TurnoDAO
`public static void añadirTurno(int id_Empleado, String horarioInicio, String horarioFin)`
> Inserta los turnos de los empleados en la base de datos, con su id_empleado (int), horarioInicio (String) y horarioFin (String)
### 
`public static List<TurnoModel> enviarTurnos()`
> Envia todos los turnos, envia su id_empleado (int), id_turno (int), horarioInicio (String) y horarioFin (String)
### public class VacacionesDAO
`public static List<VacacionesModel> sacaVacaciones(int id_empleado)`
> Envia las vacaciones correspondientes a un empleado, envia su id_empleado (int), id_vacaciones (int), duracion (String) y estado (boolean)
### 
`public static void editaVacacion(VacacionBean vacacion)`
> Cambia el estado(boolean) del VacacionBean que le llega