Para crear una nueva planilla en el sistema se debe ingresar a la opcion de "Registro de Planillas" como se puede observar en la imagen.

![menu registro](https://github.com/kplian/sis_planillas/blob/master/docs/menuregistro.png)

Una vez dentro de la interfaz, la misma se encuentra dividida en 2 partes; la parte superior donde se encuentra el listado de planillas y la parte inferior donde se encuentra el listado de funcionarios dentro de una planilla seleccionada en la parte superior.

![pantall registro](https://github.com/kplian/sis_planillas/blob/master/docs/pantalla_registro.png)

1. Listado de planillas
2. Planilla seleccionada
3. Listado de funcionarios en la planilla seleccionada

En la parte superior podemos ver que la misma contiene 3 pestanas una donde estan las planillas que se estan procesando actualmente, otra donde se encuentran las planillas en proceso de contabilizacion(si el sistema se encuentra integrado a contabilidad) y otra donde se encuentran las planillas finalizadas.

![pestanas registro](https://github.com/kplian/sis_planillas/blob/master/docs/pestanas_registro.png)

Para registrar una nueva planilla se debe presionar el boton nuevo en la parte superior de la pantalla y registrar la siguiente informacion:

![boton nuevo](https://github.com/kplian/sis_planillas/blob/master/docs/nuevo_registro.png)

![formulario registro](https://github.com/kplian/sis_planillas/blob/master/docs/formularioregistro.png)

1. Elegir tipo de planilla que se va a generar. Aca se listan los tipos de planillas que se configuraron en [Tipo Planilla](https://github.com/kplian/sis_planillas/wiki/Registrar-un-nuevo-tipo-de-planilla)
2. Elegir departamento de RRHH que se usara para generar la planilla(si es que hay mas de uno)
3. Elegir la gestion de la planilla
4. Elegir el periodo de la planilla (En caso de que corresponda ya que hay planillas solo anuales)
5. Elegir la fecha de la planilla para la contabilizacion y ejecucion presupeustaria en caso de que corresponda
6. Uo de la que se generara la planilla en caso de que corresponda
7. Cualquier observacion sobre la planilla que quiera hacer

Una vez registrada la informacion se presiona el boton guardar y automaticamente el sistema registrara todos los funcionario a los que les corresponda pago en la planilla generada.

### Registro de Funcionarios
En este punto es posible agregar nuevos funcionarios a la planilla en caso de que corresponda. Para esto se selecciona la planilla creada y en la parte inferior de la pantalla presionamos el boton nuevo.

![registro funcionarios](https://github.com/kplian/sis_planillas/blob/master/docs/registro_funcionario.png)

### Registro de Horas
Una vez se tengan todos los funcionarios incluidos en la planilla, vamos a pasar al siguiente estado que en el caso de las planillas de sueldos es "registros_horas" y en el resto de las planillas "calculo_columnas"

![planilla siguiente](https://github.com/kplian/sis_planillas/blob/master/docs/registro_siguiente.png)

Para pasar al siguiente estado solo es necesario:

1. Seleccionar la planilla 
2. Presionar el boton siguiente

El sistema mostrara un formulario prellenado que solo es necesario guardar

![wizard](https://github.com/kplian/sis_planillas/blob/master/docs/registro_wizard.png)

Una vez realizado esto la planilla cambiara de estado a "registro_horas" y se habilitara el boton con el reloj en el menu. 

Si presionamos dicho boton tendremos un detalle de horas trabajadas por empleado y por contrato durante el mes. Es posible editar la cantidad de horas trabajadas haciendo doble click en la columan horas y presionando el boton guardar tal como se muestra en la siguiente imagen.


![registro horas](https://github.com/kplian/sis_planillas/blob/master/docs/registro_horas.png)

### Calculo de Columnas
Una vez concluidas las modificaciones de horas trabajadas es necesario presionar el boton siguiente para pasar al siguiente estado que es "calculo_columnas". En este estado se calcularan todas las columnas configuradas([configuracion de columnas](https://github.com/kplian/sis_planillas/wiki/Registro-de-Tipo-de-Columna)) empleado por empleado

Es posible ver los calculos realizados por el sistema para cada uno de los funcionarios, asi como tambien modificarlos. Presionamos el boton Columnas y tenemos las opciones:

![calculo](https://github.com/kplian/sis_planillas/blob/master/docs/calculo_columnas.png)
### Detalle Columnas

En esta pantalla en la parte superior tenemos el listado de empleados, y en la parte inferior tenemos el detalle de columnas calculadas para cada empleado seleccionado en la parte superior.

Para modificar un valor se hace doble click sobre la columna valor y se presiona el boton guardar.

![detalle columnas](https://github.com/kplian/sis_planillas/blob/master/docs/detalle_columnas.png)

### Subir columnas CSV

En la opcion de subir columnas por CSV se puede hacer una modificacion masiva de valores de una columna. Para esto se requiere de un archivo con los documentos de identidad de los empleados y los valores que se subiran a la columna en formato CSV y separados por el caracter |.

![subir csv](https://github.com/kplian/sis_planillas/blob/master/docs/archivo.png)

1. Seleccionar la columna que se va a cargar
2. Elegir el archivo a cargar y presionar guardar 

Si se realizan cambios en las columnas, es necesario recalcular la planilla para esto presionamos el boton siguiente y nuevamente vamos al estado calculo_columnas como se ven en la imagen.

En caso de que ya no se quiera realizar mas modificaciones podemos pasar al estado calculo_validado

![recalcular](https://github.com/kplian/sis_planillas/blob/master/docs/recalcular.png)

### Generacion Presupuestaria y de Obligaciones
El siguiente paso para la planilla es generar las obligaciones y generar el detalle de ejecucion presupeustaria o de costos. Para esto nuevamente se presiona el boton siguiente y la planilla pasara al estado "obligaciones_validado" si no existe integracion con el sistema de contabilidad y "comprobante_generado" en caso de que existiera integracionc con el modulo contable.

En este punto es posible ver el detalle de ejecucion presupuestaria y las obligaciones generadas de la planilla.

![presupeustos obli](https://github.com/kplian/sis_planillas/blob/master/docs/presupeustos_obligaciones.png)

El consolidado de ejecucion presupuestaria muestra el total de ejecucion por presupeusto y por columna generada en la planilla

![consolidado](https://github.com/kplian/sis_planillas/blob/master/docs/consolidado.png)

El detalle de obligaciones muestra los pagos que se deben realizar como consecuencia de la planilla generada ademas de la ejecucion correpondiente por cada obligacion. De acuerdo a lo configurado en [Registro Tipo Obligacion](https://github.com/kplian/sis_planillas/wiki/Registro-de-Tipo-de-Obligacion)

![obligaciones](https://github.com/kplian/sis_planillas/blob/master/docs/obligaciones.png)

### Finalizar planilla
En el caso de que la planilla no este integrada con contabilidad se debe pasar la planilla nuevamente al siguiente estado, con lo cual llegariamos al estado "planilla_finalizada". Por otro lado si se tiene la integracion con contabilidad la planilla pasara automaticamente a estado "planilla_finalizada" cuando se validen los comprobantes contables correspondientes.

### Reportes de Planilla

Todas las planillas tienen un conjunto de reportes asociados. Estos resportes son configurados por tipo de planilla. ([Configuracion tipo de reporte](https://github.com/kplian/sis_planillas/wiki/Registro-de-Tipo-de-Reporte))

Para poder acceder a estos reportes disponibles se debe ingresar a la opcion "Documentos" de la planilla.

![acceso reportes](https://github.com/kplian/sis_planillas/blob/master/docs/ingresar_reportes.png)

Una ves en esta pantalla el sistema mostrara el listado de reportes configurados para este tipo de planilla. Para acceder a cualquier reporte se debe ahcer click en el icono de impresora del reporte que se quiere abrir, tal como se ve en la imagen.

![listado reportes](https://github.com/kplian/sis_planillas/blob/master/docs/listado_reportes.png)

Algunas planillas tambien tienen algun reporte de tipo boleta de pago, el cual puede ser accedido desde el listado de funcionarios de la planilla.

![reporte boleta](https://github.com/kplian/sis_planillas/blob/master/docs/boleta_reporte.png)