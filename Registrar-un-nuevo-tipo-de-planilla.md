Una vez dentro del sistema (--link manual acceder al sistema--), se debe ingresar a la opcion "Tipo Planilla":

![Tipo Planilla KERP](https://github.com/kplian/sis_planillas/blob/master/docs/menu_tipo_planilla.png)

En esta opcion del sistema se pueden registrar los distintos tipos de planilla que existiran en el sistema, por ejemplo : Planilla de Sueldos, Quincena, Aguinaldo, Prima, Subsidios, etc.

Las principales opciones que tenemos en esta interfaz del sistema son las siguientes:

![Interfaz Tipo Planilla](https://github.com/kplian/sis_planillas/blob/master/docs/TipoPlanilla.png)

1. Registrar un nuevo tipo de planilla
2. Editar un tipo de planilla ya existente
3. [Administracion de tipos de columnas de una planilla seleccionada](https://github.com/kplian/sis_planillas/wiki/Registro-de-Tipo-de-Columna)
4. [Administracion de tipos de obligaciones de una planilla seleccionada](https://github.com/kplian/sis_planillas/wiki/Registro-de-Tipo-de-Obligacion)
5. [Administracion de tipos de reportes de una planilla seleccionada](https://github.com/kplian/sis_planillas/wiki/Registro-de-Tipo-de-Reporte)

Al Registrar un nuevo tipo de planilla y al editar un tipo de planilla ya existente el sistema mostrara un formulario como el que se muestra a continuacion

![Formulario Tipo Planilla](https://github.com/kplian/sis_planillas/blob/master/docs/FormularioTipoPlanilla.png)

Donde las principales opciones a configurar son las siguientes:

1. Es un identificador y debe ser unico entre todos los tipos de planilla
2. El nombre de la planilla
3. Es el proceso del sistema de workflow que se usara para el manejo de estados de la planilla
4. Esta funcion correra al registrar una nueva planilla del tipo que se esta creando. Y registrara de manera inicial a todos los empleados a los que les corresponda entrar al tipo de planilla
5. Esta funcion correra al insertar un nuevo empleado en una planilla de este tipo. Y debera validar que al empleado que se esta registrando le corresponda entrar a este tipo de planilla
6. Esta funcion sera llamada para realizar el calculo de horas trabajadas en caso de que corresponda. Por lo general en planilla de sueldos.
7. Como se generaran los presupuestos para este tipo de planilla: parametrizacion (toma el presupuesto en base a las horas trabajadas en el mes), ultimo_activo_periodo(toma el ultimo presupuesto que tuvo asignado el empleado en el mes de la planilla), ultimo_activo_gestion (toma el ultimo presupuesto que tuvo asignado el empleado en el año de la planilla), prorrateo_aguinaldo (toma los presupuestos en base a los prorrateos de toda la gestion), retroactivo_sueldo (toma los presupuestos en base a los calculos mensuales de los retroactivos), retroactivo_asignaciones (toma el presupuesto en base al ultimo activo de cada periodo del retroactivo), ultimo_activo_gestion_anterior(toma el ultimo presupuesto activo de la gestion anterior)
8. Define si es una planilla anual o mensual
9. Define si habra calculo de horas o no para la planilla
10. Define si habra recalculo y desde que columna se recalculara (Esto se utilizara si se tiene columnas de tipo formula que dependen de columnas posteriores)