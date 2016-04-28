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

Presionamos **Guardar+nuevo** en caso de seguir registrando mas columnas, caso contrario solo **guardar**.Y ya estará listo la configuración de la planilla para generarla.

