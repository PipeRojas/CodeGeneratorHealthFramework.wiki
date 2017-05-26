Welcome to the CodeGeneratorHealthFramework wiki!

![Logo ECI](http://www.escuelaing.edu.co/uploads/descargables/1193_logo_horizontal.jpg)

# **MANUAL DE USO DE PLATAFORMA GENÉRICA PARA EL DESARROLLO DE APLICACIONES DE E-HEALTH Y M-HEALTH**

##**INTRODUCCIÓN**

En este documento se quiere evidenciar los pasos a seguir para el uso de la PLATAFORMA GENERICA de aplicaciones de salud con la cual se pueden generar automáticamente aplicaciones para el uso del diagnóstico, tratamiento y análisis estadístico de una gran cantidad de enfermedades y donde simplemente será necesario definir la estructura de datos requerida para dichas aplicaciones. Como resultado se obtendrá una aplicación lista para su despliegue en la nube con herramientas como Heroku, lista además para ser integrada a una base de datos externa que cumpla con la estructura de datos definida y dicha aplicación estará enfocada en servicios web usados por clientes web diseñados para tres actores principales:
* El Paciente: quien podrá hacer registro de los diagnósticos que haga por su cuenta y podrá ver su avance en dichos diagnósticos.
* El Doctor: quien podrá consultar los diagnósticos realizados por los pacientes, así como ver sus avances, y además enviar comentarios al paciente de acuerdo a su evolución para aconsejarlo en pro de mantener una buena salud.
* El investigador: quien podrá consultar los datos conjunto de todos los pacientes registrados en la aplicación, dichos datos están anonimizados para mantener la seguridad de los datos de cada paciente.

##**REQUERIMIENTOS INICIALES**

* Cuenta activa en GitHub y Heroku
* git (descarga en https://git-scm.com/downloads)
* maven (descarga en https://maven.apache.org/download.cgi)
* bower (descarga en https://bower.io/#install-bower)
* heroku (descarga en https://devcenter.heroku.com/articles/heroku-cli)
* Eclipse IDE (descarga en https://www.eclipse.org/downloads/)
* xText Eclipse Plugin (descarga e instalación en https://eclipse.org/Xtext/download.html)

##**DESCARGA Y USO DE LA PLATAFORMA**

1. **Descargar el Repositorio:**
Ingresamos desde cualquier navegador al sitio: [Plataforma para aplicaciones de eHealth y mHealth](https://github.com/PipeRojas/CodeGeneratorHealthFramework) y clonamos el repositorio en cualquier carpeta de nuestro equipo:
![Primer paso](https://github.com/AlejandraZamora/HealthImages/blob/master/imagenes/1.png)