Las obligaciones son los pagos que se deben hacer en base a la planilla generada. Las obligaciones estan formadas generalmente por alguna columna que es contable o presupuestaria y otra columna de pago.

Los componentes principales de la interfaz de obligaciones son los siguientes:

![Tipo Obligacion KERP](https://github.com/kplian/sis_planillas/blob/master/docs/TipoObligacion.png)

1. Nueva Obligacion
2. Editar Obligacion
3. Columnas por obligacion

Para registro o edicion de un tipo de obligacion se debe llenar el siguiente formulario:

![Formulario Tipo Obligacion KERP](https://github.com/kplian/sis_planillas/blob/master/docs/FormTipoObligacion.png)

1. Codigo unico del tipo de obligacion
2. Nombre del tipo de obligacion
3. Tipo de obligacion, puede ser: pago_empleados (pago con transferencia bancaria a empleados que tienen cuenta bancaria registrada en el sistema y cheque a los que no tienen), pago_afp (pago dividido por afp), pago_comun (pago unico para el proveedor), una_obligacion_x_empleado (genera una obligacion por cada empleado que tiene la planilla)
4. Divide el pago por lugar de ls empleados
5. Si la obligacion generara cheque o transferencia o no

Una vez definida la obligacion se debe definir las columnas que intervendran en la obligacion. Para eso se presiona el boton nuevo en la pantalla inferior y registrar el siguiente formulario.

![Formulario tipo obligacion columna](https://github.com/kplian/sis_planillas/blob/master/docs/FormTipoObligacionColumna.png)

1. Seleccionar columna
2. Si la columna es contable o presupuestaria (Minimamente una columna)
3. Si la columna es de pago (Minimamente una columna)
4. Si el pago presupuestario se realizara por resta

