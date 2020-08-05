

La idea de esta aplicación es evitar los problemas creados por los formularios estándar preimpresos, en los que uno está legalmente obligado a imprimir los datos de las facturas.

Los clientes querrán un formato específico de todos modos, por lo que algunos trabajos anteriores que hemos hecho son relevantes para este tema.

Jinja es un motor de plantillas. Permite a los usuarios dar formato a los datos con soporte completo de unicode, con Python, CSS y HTML.

<img src="./assets/2018-card-python.png" alt="Python Logo" width="100"/>
<img src="./assets/2018-card-html5.png" alt="HTML Logo" width="100"/>
<img src="./assets/2018-card-css5.png" alt="CSS Logo" width="100"/>
<img src="./assets/2018-card-jinja.png" alt="Jinja Logo" width="100" />

En ERPNext, el usuario puede definir plantillas de impresión en HTML y CSS con plantillas Jinja para el renderizado del lado del servidor.  El HTML permite al usuario controlar qué tipo de elementos aparecen en una página imprimible. El CSS ayuda a definir los estilos para un uso amplio en la página HTML que se va a renderizar. Este ejemplo/tutorial te permitirá fusionar todos los datos necesarios en la página aprovechando el poder de Jinja al permitir la inserción de variables previamente definidas, cuyos valores específicos son llamados al momento de renderizar el documento para servirlo o producirlo. La belleza de esto es que se puede mezclar fácilmente con un documento HTML (u otro).

En nuestro caso particular, tener Jinja disponible en un formato de impresión nos permite extraer datos del tipo de documento que se está imprimiendo, y más allá.

# Sinopsis Cuadrado²

La sinopsis original es [aquí](http://jinja.pocoo.org/docs/2.10/templates/#synopsis)
Jinja depende de cuatro componentes principales. En general, usaremos los tres primeros.

* Declaraciones {% ... %}
* Expresiones {{ ... }}
* Comentarios {# ... #}
* Declaraciones de la línea # ... ##

# Anatomía de una plantilla Jinja

Este documento explora los fundamentos de una Plantilla Jinja para una aplicación específica, y aquellos elementos que realmente nos ayudaron a hacerla funcionar.  Fue sólo a través de varias iteraciones que finalmente logramos que funcionara. Espero que sea una buena base para su plantilla que pueda ayudarle a coger aquellos elementos que le servirán para su aplicación particular.

## Región e idioma

Uno de los aspectos más frustrantes a la hora de configurar su plantilla para su uso con ERPNext será la región y el idioma con los que trabaje. En nuestro caso, nuestro formato estaba destinado a la impresión en español, y por lo tanto era importante conseguir el idioma correcto. El problema específico que nos frustraba perniciosamente era la "cantidad en palabras", que es una función frappe que depende de la biblioteca num2words.



## Encabezado

El encabezado de nuestro código de la plantilla está comentado así, para alertar a quien edite la plantilla sobre aspectos importantes de su modificación. Estamos alertando al usuario para que configure el lenguaje del sistema: **es** Encontramos que el uso del lenguaje regional requerido **es_GT** causaba un error en la cantidad de palabras, dado que este módulo no había sido añadido a la biblioteca python [num2words](https://github.com/savoirfairelinux/num2words).  Desde entonces lo hemos modificado y presentado una solicitud de Pull, pero la solución rápida fue la de utilizar por defecto un idioma que pudiera imprimir la cantidad en palabras correctamente.

```
<!-- ## ADVERTENCIA: Para evitar errores de impresión: El lenguaje del sistema debe ser: es ## -->
<!-- ## Puede configurar esto en Configuración> Configuración del sistema > Idioma ## -->
<!-- ## Esto se configura en Configuracion> Ajustes del Sistema > Idioma ## -->
```

## Define el estilo

Lo siguiente será nuestra etiqueta HTML para el estilo. Lo que sea que esté en esta sección estará dentro de estas etiquetas, hasta que comencemos con la primera etiqueta `<div>`.

```
<style></style>
```

### Formato de pantalla de medios
Lo primero es el estilo que definirá el tamaño de la pantalla visible para el usuario desde dentro de ERPNext.
Esta configuración también afecta al tamaño del documento que se configurará en la impresora, por lo que es muy **importante** que se establezca el ancho y la altura (si es necesario) del documento que se desea imprimir. Nota: Utilizo estas líneas de comentarios para hacer claramente evidente en el archivo Jinja lo que necesito editar. Una vez que termino de configurarlo, elimino los caracteres adicionales.
También dejo comentarios con las cantidades medidas por encima de los ajustes reales para el CSS. Esto ayuda a recordar el tamaño medido en caso de que necesites ajustar en uno o dos milímetros los tamaños finales de la vista para obtener una impresión del documento de tamaño exacto.

EN:

```
/* ################################ 1.1 Size of the viewport ############################ */
@media screen {
.print-format {
/*PRINTABLE WIDTH: 21.59cm, 8.5in */
width: 21.59cm;
/*PRINTABLE HEIGHT: 27.94cm, 11.00in */
min-height: 27.94cm;
/*PADDING FROM MARGINS: 0.9cm, .354331in */
padding: 0.0cm;
}
}
```

ES:

```
/* ########################## 1.1 Tamaño del puerto de visualización ######################*/
@pantalla de medios {
.formato de impresión {
/*ANCHO PRINCIPAL: 21.59cm, 8.5in */
ancho: 21,59 cm;
/*ALTURA IMPRESIONABLE: 27.94cm, 11.00in */
Altura mínima: 27,94 cm;
/*Acoplamiento de los márgenes: 0.9cm, .354331in */
acolchado: 0,0 cm;
}
}
```

### Ajustes de ajuste de la posición
Esta sección la añadí para ahorrarme tiempo en el futuro cuando los clientes te digan algo como: "¿podemos mover todo a la derecha/izquierda o más abajo/arriba?"

Estos valores equivalen a la altura y el ancho medidos del documento.

EN:

```
/* Only modify the variable numbers and not the names */
/* Width and Height in Centimeters 21.59 o 27.94 */
{% set alto_doc_cm = 27.94 %} /* 27.94 */
{% set ancho_doc_cm = 21.59 %} /* 21.59 */
```

ES:

```
/* Sólo modifica los números de las variables y no los nombres */
/* Anchura y altura en centímetros 21.59 o 27.94 */
{% set alto_doc_cm = 27.94 %} /* 27.94 */
{% set ancho_doc_cm = 21.59 %} /* 21.59 */
```

Aquí es donde se ajusta la ubicación de cada elemento de la página. La posición original de cada elemento puede ser corregida alterando los datos en una línea.

EN:

```
/* Error adjustment to move everything by a specified quantity. */
{% set error_top_cm = 0 %} /* -1.5 A negative value here moves everything up */
{% set error_left_cm = 0 %} /* -1.88 A negative value here moves everything to the left */
```

ES:

```
/* Ajuste de error para mover todo en una cantidad determinada. */
{% set error_top_cm = 0 %} /* -1.5 Un valor negativo aquí mueve todo hacia arriba */
{% set error_left_cm = 0 %} /* -1.88 Un valor negativo aquí mueve todo a la izquierda */
```

Esto establece el margen de la página en centímetros.

EN: 

```
/* Left, right, top and bottom margins in centimeters */
{% set margin_left_cm = 0.74 %}
{% set margin_right_cm = 0.74 %}
{% set margin_top_cm = 1.91 %}
{% set margin_bottom_cm = 1.91 %}
```

ES:

```
/* Márgenes izquierdo, derecho, superior e inferior en centímetros */
{% margen_de_ajuste_a_la_izquierda_cm = 0.74 %}
{% margen_de_ajuste_a_la_derecha_cm = 0.74 %}
{% margen_de_ajuste_superior_cm = 1.91 %}
{% margen_establecido_de_fondo_cm = 1.91 %}
```

Esto establece el ancho de la tabla que contendrá los artículos individuales listados en la factura de venta.

EN:

```
/* The width of the table is calculated automatically */
{% set item_table_width = ancho_doc_cm-(margin_left_cm+margin_right_cm) %}
```

ES:

```
/* El ancho de la tabla se calcula automáticamente */
{% del ancho de la mesa de juego = ancho doc cm-(margen izquierdo cm + margen derecho cm) %}
```



#### Estilos CSS que toman variables de dimensión del documento
Estos estilos definen la ubicación de los principales puntos de inmersión en la página.  Una es una inmersión de contenedor "mastre" o "general" que establece el inicio en las coordenadas 0,0 en un plano x, y.

EN:

```
div.general{
position: relative;
top: 0.0cm;
/*left: 0.0cm; */
}
```

ES: 

```
div.general{
posición: relativa;
superior: 0.0cm;
/*izquierda: 0.0cm; */
}
```

Esta división específica gestiona el tamaño del documento, tomando valores de las variables declaradas anteriormente, y compilando el elemento CSS que lo define.

EN:

```
div.tamano_documento{
position: absolute;
height: {{alto_doc_cm}}cm;
width: {{ancho_doc_cm}}cm;
}
```

ES:

```
div.tamano_documento{
posición: absoluta;
altura: {{alto_doc_cm}}cm;
ancho: {{ancho_doc_cm}}cm;
}
```

### Estilos de documentos
Estos estilos definen el color del texto, el tamaño, la fuente, etc. de todo el documento.

EN:

```
.print-format div, .print-format p, .print-format span, .print-format tr, .print-format td {
font-family: avenir, 'avenir next', helvetica, arial, sans-serif;
line-height: 0%;
vertical-align: middle;
}
```

ES:

```
.formato de impresión div, .formato de impresión p, .formato de impresión span, .formato de impresión tr, .formato de impresión td {
familia de fuentes: avenir, 'avenir next', helvetica, arial, sans-serif;
altura de la línea: 0%;
alineación vertical: media;
}
```

### Limpiar la serie de nombres
### Limpiar la serie de nombres
En nuestro caso, nuestra serie de nombres contiene un punto "." en ERPNext, por lo que asignamos el valor a una variable que limpiamos con el método de reemplazo de Python. Nótese que aquí utilizamos la metodología de la **Declaración** Jinja como se muestra arriba usando `{% %}` para encerrar la asignación de la variable pitón u otra declaración.

EN:

```
/* In this case we remove any "periods" in the series and assign it to the variable that we will print. */
{% set original_series = doc.naming_series %}
{% set clean_series = original_series.replace(".", "") %}
```

ES:

```
/* En este caso eliminamos cualquier "punto" de la serie y lo asignamos a la variable que vamos a imprimir. */
{% establecer serie original = doc.nombrar serie %}
{% establecer serie limpia = serie original.reemplazar (".", "") %}
```

### Obtener datos de otros tipos de documentos
Recopilamos datos específicos de otros tipos de documentos, como el nombre de su empresa, la dirección, los campos personalizados del tipo de documento y otros datos necesarios.   Esto debe ajustarse a lo que usted requiere para su formato de impresión.

EN:

```
{% set company_fields = frappe.get_doc('Company',doc.company) %}
{% set address_fields = frappe.get_doc('Address','Sala de Ventas-Billing') %}
{% set config_series_fields = frappe.get_doc('Configuracion Series','1cc49e63f6') %} /* FIXME */
{% set config_facelec = frappe.get_doc('Configuracion Factura Electronica','CONFIG-FAC00001') %}
```

ES:

```
{% set company fields = frappe.get_doc('Compañía', doc.company) %}
{% establecer campos de dirección = frappe.get_doc('Dirección','Sala de Ventas-Facturación') %}
{% establecer campos de la serie de configuración = frappe.get_doc('Serie de configuración','1cc49e63f6') %}  /* FIXME */
{% set config_facelec = frappe.get_doc('Configuracion Factura Electronica','CONFIG-FAC00001') %}
```

### Variables de texto
Establecí estas variables porque quería simplemente desplazarse hacia abajo 100 líneas en lugar de 400 líneas donde iba a usarlas.  Este es un ejemplo de cómo puedes declarar variables en Jinja para ser usadas dentro de un documento. Claramente, es redundante porque puedes cambiar el HTML real en su lugar, pero esto me ayudó a cambiar los valores más rápido.

EN:

```
{% set firma_digital = 'FIRMA DIGITAL: ' %}
{% set dte_part1 = 'Documento Tributario Electrónico Según Resolución SAT:' %}
{% set dte_part2 = ' De fecha: ' %}
{% set dte_part3 = ' Serie: ' %}
{% set dte_part4 = ' Del ' %}
{% set dte_part5 = ' Al ' %}
{% set dte_part6 = ' GFACE: ' %}
{% set dte_part7 = ' NIT: ' %}
```

ES:

```
{% set firma_digital = 'DIGITAL SIGNATURE: ' %}
{% set dte_part1 = 'Electronic Tax Document According to SAT Resolution:' %}
{% set dte_part2 = ' From date: ' %}
{% set dte_part3 = ' Series: ' %}
{% set dte_part4 = ' From ' %}
{% set dte_part5 = ' Al ' %}
{% set dte_part6 = ' GFACE: ' %}
{% set dte_part7 = ' TIN: ' %}
```

### Estilos de logotipos
Normalmente, la factura tendrá el logo de la compañía impreso en la cabecera. Aquí indico la posición en el documento. Tenga en cuenta que las imágenes se dibujarán a la derecha y abajo de este punto. También declaro el camino, el texto alternativo, el tamaño en píxeles y el estilo del texto alternativo, en caso de que deba ser impreso.  De nuevo por comodidad al modificar el documento, así no tengo que desplazarme demasiado hacia abajo.

SUGERENCIA: Si un estilo CSS no se carga correctamente, trate de agregar el texto `!importante!` justo después del parámetro que desea para asegurarse de que funciona.

EN:

```
/* Indicate the desired position of the logo in cm from the top and left of origin 0,0. */
/* The images are going to be drawn to the right and down from this point. */
{% set top_logo = 0.3 %}
{% set left_logo = 0.74 %}

/* Indicate the path to the image */
{% set logo_path_to_image = "/files/example-factura-gr.jpg" %}

/* Indicat the Alternate text for the image (in case the link is not loaded, this text will be displayed */
{% set logo_alt_text = "◎ Company logo alternate" %}

/* Size of the image in pixels*/

{% set width_logo = 195.19 %}
{% set height_logo = 69.09 %}

/* Fast adjustment of the image scaling, as a percentage value. From 0 and beyond. */
{% set logo_scaling = 100 %}
{% set scaled_width_logo = width_logo * (logo_scaling / 100) %}
{% set scaled_height_logo = height_logo * (logo_scaling / 100) %}

/* Declare the CSS style, taking the values for width and height */
img.logo{
width: {{ scaled_width_logo }}px;
height: {{ scaled_height_logo }}px;


/* Indicate the style of text, color, size, and others just for the Alternate text */
/* This ensures that in case the logo does not load, the alternate text, has the desired format. */
font-size: 10pt;
font-weight: 700;
color: #99989a !important;
}
```

ES:

```
/* Indique la posición deseada del logo en cm. de la parte superior y a la izquierda del origen 0,0. */
/* Las imágenes se dibujarán a la derecha y abajo de este punto. */
{% set top logo = 0.3 %}
{% poner el logo de la izquierda = 0.74 %}

/* Indique el camino a la imagen */
{% establecer la ruta del logo a la imagen = "/archivos/ejemplo-factura-gr.jpg" %}

/* Indica el texto alternativo de la imagen (en caso de que el enlace no se cargue, este texto se mostrará */
{% establecer el texto alternativo del logo = "◎ Logotipo alternativo de la compañía" %}

/* Tamaño de la imagen en píxeles*/
{% de ancho del logo = 195.19 %}
{% logo de altura fija = 69.09 %}


/* Ajuste rápido de la escala de la imagen, como un valor porcentual. Desde 0 y más allá. */
{% establecer escala de logo = 100 %}
{% establecer el logo de ancho escalado = logo de ancho * (escala de logo / 100) %}
{% establecer escala de logo de altura = logo de altura * (escala de logo / 100) %}


/* Declarar el estilo CSS, tomando los valores de ancho y alto */
img.logo{
ancho: {{ logo de ancho escalado }}px;
altura: {{ logo de altura a escala }}px;




/* Indique el estilo del texto, el color, el tamaño y otros sólo para el texto alternativo */
/* Esto asegura que en caso de que el logo no se cargue, el texto alternativo, tiene el formato deseado. */
tamaño de letra: 10pt;
peso de la fuente: 700;
color: #99989a !importante;
}
```

Tenga en cuenta el `¡Importante!`. para el color del texto alternativo en la declaración CSS de arriba.  Esto ayuda en los casos en que el estilo no se cargue por alguna razón. (Y ahorra mucha frustración).

### Estilos de títulos
Ahora definimos los estilos para el Título en la factura. Como antes, declaramos la posición inicial, el estilo, y luego el bloque de corrección.  El bloque de corrección estará presente después del estilo de cada elemento. Opté por tener el control sobre cada elemento individual desde el principio, y claramente pude manejar los estilos generales para simplificar, pero en esta ocasión, me gusta tener el control sobre cada elemento individual. De ahí la larga declaración de estilo.

EN: 

```
/* Indicate the position in cm from the top and left of origin: 0,0 */
{% set top_titulo = 1.0 %}
{% set left_titulo = 14.32 %}

/* Indicate the seller company Title style for text, color, size and other parameters */
p.doc-titulo{
font-family: avenir, 'avenir next', helvetica, arial, sans-serif;
font-size: 10pt;
font-weight: 700;
color: #99989a !important;
}

/* DO NOT MODIFY THIS */
{% set corrected_top_titulo = top_titulo + error_top_cm %}
{% set corrected_left_titulo = left_titulo + error_left_cm %}
span.doc-titulo{
position: absolute;
top: {{ corrected_top_titulo }}cm;
left: {{ corrected_left_titulo }}cm;
}
```

ES:

```/* Indique la posición en cm. de la parte superior y la izquierda del origen: 0,0 */
{% establece el titulo superior = 1.0 %}
{% establecer el titulo izquierdo = 14.32 %}

/* Indique la empresa vendedora Estilo del título para el texto, color, tamaño y otros parámetros */
p.doc-titulo{
familia de fuentes: avenir, 'avenir next', helvetica, arial, sans-serif;
tamaño de la fuente: 10pt;
peso de la fuente: 700;
color: #99989a !importante;
}

/* NO MODIFIQUEN ESTO.
{% set corrected top titulo = top titulo + error top cm %}
{% set corrected left titulo = titulo izquierdo + error izquierdo cm %}
span.doc-titulo{
posición: absoluta;
superior:cm;
izquierda:cm;
}```
```

### La serie de facturas estilo etiqueta
Este bloque es similar al estilo del título, pero para la etiqueta de la serie de nombres de facturas.

EN:

```
/* Indicate the position in cm from the top and left of origin: 0,0 */
{% set top_serie = 2.00 %}
{% set left_serie = 14.32 %}

/* Indicate the seller company series label style for text, color, size and other parameters */
p.doc-serie{
font-family: avenir, 'avenir next', helvetica, arial, sans-serif;
font-size: 10pt;
font-weight: 700;
color: #99989a !important;
}

/* DO NOT MODIFY THIS */
{% set corrected_top_serie = top_serie + error_top_cm %}
{% set corrected_left_serie = left_serie + error_left_cm %}
span.doc-serie{
position: absolute;
top: {{ corrected_top_serie }}cm;
left: {{ corrected_left_serie }}cm;
}
```

ES:

```
/* Indique la posición en cm. de la parte superior y la izquierda del origen: 0,0 */
{% establecer} serie superior = 2.00 %}
{% establecido} serie izquierda = 14.32 %}


/* Indique el estilo de la etiqueta de la serie de la compañía vendedora para el texto, el color, el tamaño y otros parámetros */
p.doc-serie{
familia de fuentes: avenir, 'avenir next', helvetica, arial, sans-serif;
tamaño de la fuente: 10pt;
peso de la fuente: 700;
color: #99989a !importante;
}

/* NO MODIFIQUEN ESTO.
{% conjunto corregido serie superior = serie superior + error superior cm %}
{% conjunto corregido serie izquierda = serie izquierda + error izquierda cm %}
span.doc-serie{
posición: absoluta;
superior: cm;
izquierda: {{ corrected_left_serie }}cm;
}
```

### Numeración de facturas estilo serie
Este bloque es similar al anterior, pero para la factura que nombra los números de serie.









