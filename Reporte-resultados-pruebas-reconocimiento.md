Luego de utilizar las herramientas de [monkey-cypress](https://github.com/TheSoftwareDesignLab/monkey-cypress) y [RIPuppet](https://github.com/TheSoftwareDesignLab/RIPuppetCoursera), nos encontramos con dos experiencias muy diferentes:

# Experiencia de Monkey Cypress

Evidentemente los monkeys con Cypress es una herramienta que permite generar acciones aleatorias y no planificadas en la interfaz de usuario de la aplicación (En este caso Ghost), para descubrir errores o defectos del software. Adicionalmente se comprobó que con los monkeys se encuentran errores que no pueden ser detectados mediante pruebas manuales o automatizadas tradicionales.

Acorde a lo anterior, también es notorio que con los monkeys en Cypress son mucho mas fáciles de implementar y no requieren como tal una planeación exaustiva.

También los monkeys pueden proporcionar una cobertura mas amplia y exhaustiva de la apliación.

Por otro lado no todo es tan bueno, por ejemplo con los monkeys no es tan eficiente la identificación de errores específicos o críticos. Esto conlleva a que puedan generar resultados falsos positivos o negativos de manera inestable o no reproducibles.

Nota: Los resultados de la ejecución de monkey-cypress con ghost, se pueden encontrar en el siguiente [link](https://uniandes-my.sharepoint.com/:u:/g/personal/ja_henriquez_uniandes_edu_co/EZhxBDmJtxxLiYrPtuAQynoBesIWggfgjthrzXaFPXbKGw?e=yHNYod), para poder acceder al link se debe estar logueado con una cuenta @uniandes.edu.co.


# Experiencia de RIPuppet

Los rippers, por otro lado, son herramientas que han permitido extraer datos de la aplicación web (Ghost), lo cual ha sido útil para explorar la estructura de la página web (Ghost) y extraer datos específicos, como texto, imágenes o información de formularios. Todo esto permite de manera apropiada efectuar pruebas de integración y como tal la extracción de datos.

En consecuencia también se logró evidenciar que pueden detectar errores de integración e interacción entre componentes de una aplicación, lo que conlleva a que sean eficientes y rápidos para extraer grandes cantidades de datos.

Pero, los rippers pueden ser vulnerables a cambios en la estructura de las paginas web (En este caso Ghost), de igual manera pueden ser menos efectivos para descubrir errores en la lógica del negocio de la aplicación.

Finalmente los rippers requieren de una planificación mucho más exhaustiva y un configuración adeacuada para extraer los datos deseados.


Nota: Los resultados de la ejecución de RIPupper con ghost, se pueden encontrar en el siguiente [link](https://uniandes-my.sharepoint.com/:u:/g/personal/ja_henriquez_uniandes_edu_co/EaO6yfyqbZ9FpToq0gL8Jn0B7Vuz7J9i738DNsV-QpEw_A?e=V5t9JO), para poder acceder al link se debe estar logueado con una cuenta @uniandes.edu.co.