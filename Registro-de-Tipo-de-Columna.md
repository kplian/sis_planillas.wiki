Cada tipo de planilla tiene un conjunto de tipo de columnas que definen los calculos que se haran para una planilla. En una planilla por cada empleado que se tenga en la planilla se generara todo el conjunto de columnas definidas en esta interfaz.

Existen 3 tipos de columnas en una planilla que son las siguientes:

* Basica
* Formula
* Variable

Las columnas **basicas** son aquellas que se definene en codigo fuente, especificamente en la funcion : [plani.f_calcular_basica](https://github.com/kplian/sis_planillas/blob/master/base/funciones/plani.f_calcular_basica.sql). Un ejemplo de columna basica puede ser el sueldo basico, el cual se obtiene a partir de la escala salarial asignada al funcionario.

Las columnas de tipo **formula** son aquellas que se calculan a traves del valor de otras columnas mediante una formula que se registra en el sistema. Un ejemplo de una columna de tipo formula puede ser el la afp vivienda, la cual se calcula con la siguiente formula : **{COTIZABLE}*0.02**

8. Que pasa con el valor de la columna en caso de que el empleado tenga un finiquito para el mes* 
Las columnas variables son aquellas registradas por el usuario. Un ejemplo de columna variable puede ser multas y atrasos registradas por el usuario.

Un aspecto importante a tomar en cuenta al momento de registrar columnas es el orden de las mismas. Ya que el orden en el que se iran ejecutando las columnas esta definido por el campo **orden**

A continuacion se identifican las partes mas importantes de la interfaz.

![Tipo Columna Planillas KERP](https://github.com/kplian/sis_planillas/blob/master/docs/TipoColumna.png)

1. Crear una nuevo tipo de columna
2. Editar un tipo de columna existente
3. Orden de ejecucion de las columnas
4. Listado de columnas definidas para el tipo de planilla seleccionado

Al crear o editar un tipo de columna se debe llenar el siguiente formulario:

![Formulario Tipo Columna KERP](https://github.com/kplian/sis_planillas/blob/master/docs/FormTipocolumna.png)

1. Codigo identificador del tipo de columna
2. Nombre de la columna
3. Tipo de columna : basico, formula, variable
4. Si la columna se calculara
5. Si la columna solo se ejecutara en recalculo es decir en la segunda corrida de la planilla. Siempre y cuando el campo "Recalcular desde" no sea nulo
6. Aqui va la formula en caso de que la columna sea de tipo formula. Se puede poner como variables otras columnas de la misma planilla o parametros basicos del sistema de planillas. Las variables deben ir entre llaves como en el siguiente ejemplo : **{SUELDOBA}/({HORNORM}/8)*{DIAHAB}**
7. Si la columna ejecuta presupuesto, paga presupuesto o tiene algun tipo de movimiento contable. Las opciones son:
    * si (Ejecuta presupuestos)
    * si_pago (No ejecuta presupuesto pero permite asociar esta columna al registrar las obligaciones)
    * si_contable (No ejecuta presupuesto pero sera parte del comprobante contable en al parte de los debitos)
    * no (No ejecuta presupuestos, no aparece en los comprobantes contables que se generaran y no se realiza ningun pago con esta columna)
8. Que pasa con el valor de la columna en caso de que el empleado tenga un finiquito para el mes
9. Que tipo descuento bono es esta columna (Si es que es algun tipo de descuento o bono). En caso de que la columna sea de tipo formula o basica se obtendra el monto a partir de estas definiciones; en caso de no ser asi se obtendra el valor de la interfaz de descuento-bono. Las opciones para este dato son:
    * monto_fijo_indefinido (Este tipo de descuento o bono se pagara de manera indefinida en la planilla con un monto fijo)
    * cantidad_cuotas (Cantidad de cuotas fija que tendra el descuento o bono)
    * monto_fijo_por_fechas (se ralizara el descuento o bono durante el rango de fechas definido en el descuento o bono)
10. Orden de ejecucion de la columna
11. Texto de descripcion de la columna
12. Numero de decimales de redondeo para la columna