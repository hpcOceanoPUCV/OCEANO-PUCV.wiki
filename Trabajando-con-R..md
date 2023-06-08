## **Trabajo con R**

Es probable que al instalar softwares externos en el HPC se tenga alguna dificultad en el reconocimiento de los programas debido a las características de los mismos, que en gran parte son adaptadas para Windows. A modo de ejemplo, en esta sección, indicamos como trabajar con el software de descarga libre "R" en su última versión 4.1.2, desde su instalación en linux con línea de comando, hasta la ejecución de scripts con el gestor de colas.

**Descarga de Rv4.1.2.**

Para realizar la descarga e intalación de R, previamente se debe contar con la instalación de la herramienta conda en el HPC. También de debe considerar que R se puede instalar en cualquier directorio afín a los trabajos que desee realizar, sin embargo, para efectuar un orden adecuado y comprensible de los procedimientos, en esta sección emplearemos directorios exclusivos de trabajo

- Ingresar al HPC con usuario y contraseña asignadas por el administrador del clúster.
- Al acceder ingresará a su carpeta de usuario en home. Por ejemplo: `/home/maria.rueda/` 
- Traládese a un directorio de trabajo donde pueda ejecutar scripts: `cd /work/maria.rueda`
- En el directorio actual, cree una carpeta nueva para sus trabajos: `mkdir gwas_statgengwas`
- Ingrese al directorio de trabajo: `cd gwas_statgengwas` 
- En la terminal, constate de que disponga de conda colocando los siguientes comandos para revisar su versión: `conda --version` o el contenido de conda: `conda list` 
- En el mismo directorio en la terminal, proceda a la instalación de **Rv4.1.2** con el comando: `conda install r-base=4.1.2`. Indispensable, considerar las siguientes **_recomendaciones_**; es necesario mencionar que, en ocasiones los HPC cuentan con versiones anteriores de los softwares y antes de instalar una versión actualizada es necesario desintalar la anterior para evitar conflictos en el funcionamiento de los programas. La desintalación de una versión pasada de R, se puede hacer con el comando: `conda uninstall r-base=3.1.8`. Otra recomendación importante, es que, de presentarse alguna complicación con la instalación directa en la terminal, se puede optar por trabajar en un ambiente de trabajo, usando canales específicos de conda, como por ejemplo, lo indicado en la siguiente página: https://www.biostars.org/p/498049/ 

**Uso de R en la terminal**

- Una vez instalado R, ya puede trabajar con el programa desde la terminal, únicamente colocando "R".
- Se desplegará la terminal similar a la consola que maneja en Rstudio, donde puede ejecutar las órdenes de sus trabajos, como se observa en la imagen:

![Consola R en linux](https://user-images.githubusercontent.com/80792310/157467775-89915cae-5372-43a7-b82b-20cdf151c612.png)

- En la consola puede ejecutar comandos como lo hace normalmente en Rstudio, como la instalación de paquetes y librerías, por ejemplo `install.packages("data.table")` o `library(ggplot2)`. Si desea instalar varios paquetes puede trabajar con `install.packages(c("data.table","ggplot2","jsonlite"))`, aunque como observación, con esta última opción para instalar toda la paquetería necesaria en un solo paso, suele presentarse el error de que no se instaló algún paquete, por lo que es recomendable en un inicio, probar con la instalación individual de paquetes y librerías.
- Si desea salir de R, coloque en la consola **q()** y conteste con **y**: si desea guardar los cambios de su sesión, **n**: si no desea guardarlos y **c** si desea cancelar. Si guardó los cambios, cuando inicie una nueva sesión de R, aparecerá en la consola, el mensaje de que la sesión anterior fue restaurada y con la tecla de navegación hacia arriba puede observar los comandos que empleó con anterioridad.

- Algunos paquetes de R compatibles con linux requieren una descarga manual con su archivo ejecutable y compatible con linux, para posteriormente poder instalarlo en R. Para esto puede trabajar como sigue:

**Descarga**
    
_Si desea descargar el software directamente en la terminal: No ingrese a R. ingrese al home del usuario (/home/maria.rueda/) y descargue de la página o repositorio oficial el ejecutable del software deseado (aquí una guía de paquetes disponibles en CRAN: https://cran.r-project.org/web/packages/available_packages_by_name.html ). Linux trabaja bien con archivos ".gz" sin necesidad de descomprimir. En la terminal se puede descargar un ejecutable con `wget + link de descarga`_ 

_La descarga de un paquete específico para R, también puede realizarce a través de conda, por ejemplo: `conda install -c r Rtools`, desde la terminal en home._


_Si trabaja con una conexión desde Windows a través de un cliente externo como _WinSCP_ o _Filezilla_, puede descargar el archivo ejecutable del programa compatible con linux, en su ordenador y, subirlo por dicho medio al home del usuario (/home/maria.rueda/)._ 


_Antes de proceder con la instalación, asegúrese de que, dispone dele archivo descargado con `ls` en el home_
    
**Instalación**

Generalmente cada programa cuenta con un manual para instalar los paquetes de R manualmente, sin embargo, aquí se indica una breve descripción de como hacerlo:


_Una vez que cuente con el ejecutable del programa deseado en el home, revise y copie el nombre del paquete a instalar, por ejemplo, "asreml-4.1.0.160-CentOS-7-R4.1.tar.gz"._
     
_Ingrese al directorio (/work/maria.rueda/), ejecute R, e introduzca el comando `install.packages("/home/maria.rueda/asreml-4.1.0.160-CentOS-7-R4.1.tar.gz", repos = NULL)`, esta instrucción cuenta con el directorio donde se encuentra descargado el programa, el nombre del archivo que copió anteriormente y el argumento repos=NULL._ 

_A continuación, pruebe activar la librería correspondiente al paquete para comprobar que la instalación fue exitosa: `library (asreml)`_ 

_Si desea revisar los paquetes instalados en R, puede acceder a la capeta donde se almacenan las librerías de R en el directorio de miniconda: `cd /home/maria.rueda/miniconda3/lib/R/libr`_

** Ejecución de scripts de R con el gestor de colas**

A continuación se propone un ejemplo de una instrucción simple para ejecutar una gráfica con ggplot en el sistema de colas con un script ejecutable:

- Ingrese al directorio de trabajo /work/maria.rueda/gwas_statgengwas/
- Con un editor de texto como nano, cree un script de R con un nombre y la extensión ".R", así: `nano mat.R`. Dentro del archivo coloque las instrucciones que desea ejecutar para obtener la gráfica, como se indica en la imagen

![script mat.R](https://user-images.githubusercontent.com/80792310/157570272-1fd693e5-084f-42bf-859c-c63f1176d740.png)

_Cabe recalcar que el paquete (ggplot2) fue instalado previamente en la terminal en R y por ello únicamente en este script, se activa la librería (ggplot2) y se introduce la orden de la gráfica_

- Una vez creado el archivo **"mat.R"**, salga del editor de texto presionando Ctrl + X y guarde los cambios efectuados con el nombre del archivo.
- En el directorio /work/maria.rueda/gwas_statgengwas/, cree otro archivo con nano, esta vez, con la extensión de archivo ejecutable en cola **".sh"**, y con el nombre, **"r_mat.sh"**, como sigue:

![script.sh](https://user-images.githubusercontent.com/80792310/157573088-9be918b7-4ee9-4457-a5c1-1dda9885b521.png)

_Como se nota en la imagen, el archivo "r_mat.sh", contiene el texto:_
 
`#!/bin/bash`


`#SBATCH --job-name=mat.sh`


`Rscript /work/maria.rueda/gwas_statgengwas/mat.R` 

_Donde la última línea indica la instrucción para el envio del archivo a ejecución en cola. Otros argumentos que se pueden usar como argumentos en el archivo ejecutable son, el envio a una partición específica: `#SBATCH --partition=LM`, número de CPUs para una tarea `#SBATCH --cpus-per-task=12`, aviso por email: `#SBATCH --mail-type=END` y `#SBATCH --mail-user=mjose.gallardo@pucv.cl`; entre otros._

- Una vez creado el script de R (**"mat.R"**) y su correspondiente archivo para ejecución(**"r_mat.sh"**), solo queda por enviar el trabajo a la cola. Para ello se emplea el comando descrito anteriormente `sbatch r_mat.sh` y por defecto el gráfico que se ha creado para este ejemplo con ggplot, aparecerá en el directorio donde estamos trabajando y se puede comprobar su  existencia con el comando `ls -l -h /work/maria.rueda/gwas_statgengwas/`. 

![listado de documentos en directorio](https://user-images.githubusercontent.com/80792310/157571878-a6661d31-41a4-4bcb-b45c-e82db40cd34c.png)

_Como se nota en la imagen, el archivo ggplot en formato png aparece en la lista de archivos creados, este puede ser exportado con un cliente externo como WinSCP o directamente al escritorio en caso de trabajar con linux._

El resultado del archivo png es el siguiente:

![archivo png resultado del script con ggplot](https://user-images.githubusercontent.com/80792310/157534455-b4af66c7-e754-443b-9911-f41de182388b.png)
