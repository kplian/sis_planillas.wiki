Cada tipo de planilla tiene un conjunto de tipo de columnas que definen los calculos que se haran para una planilla. En una planilla por cada empleado que se tenga en la planilla se generara todo el conjunto de columnas definidas en esta interfaz.

Existen 3 tipos de columnas en una planilla que son las siguientes:

* Basica
* Formula
* Variable

Las columnas **basicas** son aquellas que se definene en codigo fuente, especificamente en la funcion : [plani.f_calcular_basica](https://github.com/kplian/sis_planillas/blob/master/base/funciones/plani.f_calcular_basica.sql). Un ejemplo de columna basica puede ser el sueldo basico, el cual se obtiene a partir de la escala salarial asignada al funcionario.

Las columnas de tipo **formula** son aquellas que se calculan a traves del valor de otras columnas mediante una formula que se registra en el sistema. Un ejemplo de una columna de tipo formula puede ser el la afp vivienda, la cual se calcula con la siguiente formula : **{COTIZABLE}*0.02**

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