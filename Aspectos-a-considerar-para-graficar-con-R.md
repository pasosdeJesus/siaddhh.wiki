1. R

En R se llama librería a un directorio donde se ponene paquetes para R (ver R-Admin)

En R el espacio de trabajo es el directorio desde el cual se inicia R.  Ese directorio será el que le de contexto a R pues allí se almacenan: .RData con los datos de la sesión y .Rhistory con el historial de ordenes.  La motivación es un directorio por análisis, donde digamos se almacene un objeto x cuyo significado es claro en el contexto del análisis que se hace (ver [R-Intro]).

2. Gema rinruby

Cuando se usa desde una aplicación en rails, inicia R desde el mismo directorio principal de la aplicación.

3. shiny

En el video [shiny-tutotorila] hacía el minuto 88 se ve el diagrama siguiente que representa el modelo de ejecución planeado para shiny:

La misma aplicación podría correr en varios servidores, cada servidor podría correr diversas instancias de R con la aplicación shiny.  Una instancia de R con la aplicación shiny podría atender a varios usuarios.



4. Aplicación




[R-Admin] 
[R-Intro] https://cran.r-project.org/doc/manuals/r-release/R-intro.html#Introduction-and-preliminaries
[shiny-tutorial]