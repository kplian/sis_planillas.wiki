Para poder Generar un reporte de alguna planilla seleccionada, presionamos el icono **Reportes**. Generara la siguiente ventana.

![Registro de tipo de reporte](https://github.com/kplian/sis_planillas/blob/master/docs/Registro%20de%20tipo%20de%20Reporte.png)

Consta de dos partes, la primera de _**Diseño de reportes para la planilla**_ en el cual definiremos las características físicas del reporte y las columnas de datos del personal y la parte de _**Reporte Columna**_, define las columnas a generar y las características físicas que tendrá cada una.
En el área de _**Diseño de Reportes para la Planilla**_ observamos un menú superior en el cual tenemos varias opciones, Al presionar **Nuevo** se generara el siguiente formulario.

![Registro de tipo de reporte  frm nuevo](https://github.com/kplian/sis_planillas/blob/master/docs/Registro%20de%20tipo%20de%20Reporte%20Frm%20Nuevo.png)

Donde se pueden visualizar los siguientes campos 

  1. Redactamos el titulo que tendrá nuestra planilla.
  2. 
  3. Definimos el tipo de tamaño de la hoja junto con la posición que se debe generar el reporte.    
  4. Seleccionar si se numerara cada una de las filas del reporte o no.
* _Ahora procedemos a definir que datos del personal serán vistos o no._
  5. Determinar si sera visible el nombre del empleado que aparecerá en planillas o no.
  6. Se decide si se podrá ver el código del empleado o no.
  7. Elegimos si veremos o no el documento de identidad.
  8. Se concluye los datos del personal definiendo si se mostrara el código del cargo del personal o no.
* _Definiendo los parámetros del listado registramos los siguientes campos_
  9. Se define si se agrupara por gerencia o por gerencia_presupuesto.
  10. Determinar si los campos serán ordenados pro nombre, documento de identidad,código de cargo o código de empleado.
  11. Elegimos si sera de tipo planilla, boleta o archivo de texto

Una vez definidos todos los parámetros procedemos a guardar el registro.Y ahora se debe determinar las columnas de la planilla y sus demás características, para eso en la parte inferior _**Reporte Columna**_ visualizamos un menú en el cual podemos presionar **Nuevo** para ir definiendo las columnas y veremos el siguiente formulario.

![reporte de columna frm nuevo](https://github.com/kplian/sis_planillas/blob/master/docs/Reporte%20de%20Columna%20frm%20Nuevo.png)

En el anterior formulario tenemos los siguiente campos:

 1. Donde elegimos el código de la columna para hacer referencia al dato que se generara.
 2. En totalizar definimos si esa columna al final se hará una suma general o no es necesario.
 3. Se define el ancho que ocupara esa columna de toda la tabla.
 4. El titulo superior hace referencia a que en caso de el titulo contener mas de una palabra acomodar el mismo en dos 
 filas por lo tanto se escribe la primera palabra o la única palabra del titulo de la columna.
 5. El titulo inferior se define en caso de el titulo tener dos palabras en este campo se redacta la segunda para que se          acomode bien en la tabla.
 6. Se define de manera secuencial el orden que se generara cada columna después de las filas que determinamos de personal   al momento de crear la planilla.

Presionamos **Guardar+nuevo** en caso de seguir registrando mas columnas, caso contrario solo **guardar**.Y ya estará listo la configuración de la planilla para generarla. Después de registrar todo sobre nuestra planilla procederemos a definir los documentos necesarios de ser generados o subir dependiendo el tipo de planilla que se elija.

Para dar inicio a esto se procede ingresando a Flujo de Trabajo -> **Tipo Proceso** y se vera la siguiente pantalla.

![flujo de trabajo tipo proceso](https://github.com/kplian/sis_planillas/blob/master/docs/Flujo%20de%20Trabajo%20Tipo%20Proceso.png)

Una vez dentro se observa que esta divida en tres áreas, en la primera hay una caja de texto **Procesos Macro** en donde se desplegara una lista, en la misma debemos ubicar la planilla que creamos. Después al presionar sobre el registro de planilla el lado derecho va cambiando.

![flujo de trabajo tipo de documento](https://github.com/kplian/sis_planillas/blob/master/docs/Flujo%20de%20Trabajo%20Pesta%C3%B1a%20Tipo%20Documento.png)  

Procedemos a ingresar a la pestaña **Tipo Documento** de la parte superior derecha, e ingresamos a **Nuevo** y se generara el siguiente formulario.

![Flujo de Trabajo Pestaña Tipo Documento frm Nuevo](https://github.com/kplian/sis_planillas/blob/master/docs/Flujo%20de%20Trabajo%20Pesta%C3%B1a%20Tipo%20Documento%20frm%20Nuevo2222.png)

En este formulario se comienza a llenar con la siguiente información

1. Se asigna un código al documento que se creara.
2. El nombre al que hace referencia el código, es decir nombre del documento que se pedirá para planilla.
3. Se redacta una pequeña descripción sobre el contenido que corresponde al documento.
4. Se define un numero dependiendo el orden que ocupara dentro de la lista de documentos que se solicitara.
5. Se elije entre generado (el sistema generara el documento) o escaneado (que se exigirá que se escanee el documento solicitado para posteriormente subirlo al sistema según corresponda).
6. En caso de ser un documento de ser solo lectura se coloca la opción **si** caso contrario **no**.
7. Para action se define la dirección exacta del reporte que se creo en el sistema de planillas, seguido del id del reporte y la palabra excel o pdf según corresponda
8. En categoría se define si sera de tipo legal o de proceso

Posterior al registro correcto presionamos **Guardar** y procedemos a registrar la ventana inferior derecha.Para esto presionamos sobre el registro del documento que realizamos recientemente y en la ventana inferior **Estados por Momento** presionamos **Nuevo**, en esta parte se definirá cuando debe ser creado o solicitado el documento para concluir con la creación de la planilla.

![Flujo de Trabajo Pestaña Estados por Momento frm Nuevo.png](https://github.com/kplian/sis_planillas/blob/master/docs/Flujo%20de%20Trabajo%20Pesta%C3%B1a%20Estados%20por%20Momento%20frm%20Nuevo.png)

En el siguiente formulario se completara los siguientes campos

1. Se define la acción que se realizara en el momento puede ser crear, verificar, exigir, hacer exigible,exigir físico , verificar físico, firmar, eliminar firma, insertar, modificar o eliminar.
2. Marca la planilla en la que se esta registrando el estado por momento.
3. Se elige en que estado se solicitara el documento registrado en tipo de documento.
4. Se elije en búsqueda la opción superior.
5. En caso de ser necesario se llama a alguna función.

Presionamos **Guardar** para finalizar el registro, se tiene ya definido el momento y el tipo de documento que solicitara la planilla para generar el reporte.