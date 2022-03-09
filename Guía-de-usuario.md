## **1. Descripción**

El clúster Océano de la PUCV fue diseñado y fabricado para la Pontificia Universidad Católica de Valparaíso por la empresa [DELL](https://www.delltechnologies.com/). El clúster funciona con el gestor de colas [SLURM](slurm.schedmd.com) (Simple Linux Utility for Resources Management) uno de los sistemas de administración más populares entre los HPC a nivel global. En esta guía se realiza una breve descripción de los recursos computacionales del HPC Océano así como instrucciones básicas para el acceso y el trabajo en el HPC. 

## **2. Acceso**

El acceso se realiza de forma remota por medio de un canal SSH (Secure Shell) en el que toda la información está cifrada.

ssh: usuario@200.54.220.139 -p 2525

La cuenta de usuario se solicita al director académico del clúster.

## **3. Información de particiones y nodos**

Para observar las particiones se trabaja con el comando:

`scontrol show partition`

A continuación aparecerán las particiones  con su respectiva información, en el clúster Océano se cuenta con 3 particiones:

_**- PartitionName=CPU**_
   AllowGroups=ALL AllowAccounts=ALL AllowQos=ALL
   AllocNodes=ALL Default=YES QoS=N/A
   DefaultTime=NONE DisableRootJobs=NO ExclusiveUser=NO GraceTime=0 Hidden=NO
   MaxNodes=UNLIMITED MaxTime=1-00:00:00 MinNodes=0 LLN=NO MaxCPUsPerNode=UNLIMI       

_**- PartitionName=LM**_
   AllowGroups=ALL AllowAccounts=ALL AllowQos=ALL
   AllocNodes=ALL Default=NO QoS=N/A
   DefaultTime=NONE DisableRootJobs=NO ExclusiveUser=NO GraceTime=0 Hidden=NO
   MaxNodes=UNLIMITED MaxTime=5-00:00:00 MinNodes=0 LLN=NO MaxCPUsPerNode=UNLIMI     

_**- PartitionName=GPU**_
   AllowGroups=ALL AllowAccounts=ALL AllowQos=ALL
   AllocNodes=ALL Default=NO QoS=N/A
   DefaultTime=NONE DisableRootJobs=NO ExclusiveUser=NO GraceTime=0 Hidden=NO
   MaxNodes=UNLIMITED MaxTime=1-00:00:00 MinNodes=0 LLN=NO MaxCPUsPerNode=UNLIM
     
En el caso de que se quiera observar un resumen de las particiones disponibles con sus respectivos nodos, se emplea el comando:

`sinfo`

De donde se desplegará la siguiente información, dependiendo de la disponibilidad de particiones y nodos.

PARTITION   AVAIL  TIMELIMIT   NODES  STATE  NODELIST
CPU*         up   1-00:00:00      1   alloc computo-02
CPU*         up   1-00:00:00     10   idle  computo-[01,03-11]
LM           up   5-00:00:00      2   idle  computo-lm-[01-02]
GPU          up   1-00:00:00      1   idle  computo-gpu-01

Si se requiere obtener información específica sobre los nodos, se puede usar el siguiente comando:

`sinfo --Node –long`

De donde se obtiene la siguiente información

NODELIST        NODES PARTITION STATE
computo-01          1      CPU* alloc
computo-02          1      CPU* idle
computo-03          1      CPU* alloc
computo-04          1      CPU* idle
computo-05          1      CPU* idle
computo-06          1      CPU* idle
computo-07          1      CPU* idle
computo-08          1      CPU* idle
computo-09          1      CPU* idle
computo-10          1      CPU* idle
computo-11          1      CPU* idle
computo-gpu-01      1       GPU idle
computo-lm-01       1        LM idle
computo-lm-02       1        LM idle

Si se requiere el detalle específico de un nodo

`scontrol show node computo-lm-02`

De donde se obtiene la siguiente información.

 CPUAlloc=0 CPUTot=40 CPULoad=0.01. 
   AvailableFeatures=(null). 
   ActiveFeatures=(null). 
   Gres=(null). 
   NodeAddr=computo-lm-02 NodeHostName=computo-lm-02 Version=18.08. 
   OS=Linux 3.10.0-957.el7.x86_64 #1 SMP Thu Nov 8 23:39:32 UTC 2018. 
   RealMemory=772240 AllocMem=0 FreeMem=766528 Sockets=2 Boards=1. 
   State=IDLE ThreadsPerCore=1 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A. 
   Partitions=LM. 
   BootTime=2021-03-04T17:40:21 SlurmdStartTime=2021-03-04T17:40:05  
   CfgTRES=cpu=40,mem=772240M,billing=40. 
   AllocTRES=. 
   CapWatts=n/a. 
   CurrentWatts=0 LowestJoules=0 ConsumedJoules=0. 
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s. 

## **4. Directorios disponibles para cada usuario**

`/home/usuario/`    Para la instalación de programas

`/scratch/usuario/` Para el envio de resultados de análisis

`/work/usuario/`    Para el almacenamiento de datos crudos

Adicionalmente, si se desea revisar el espacio disponible en el directorio se usa el comando 

`df -h /home/usuario/`

## **5. Sistema de colas SLURM**

Para realizar la ejecución de un trabajo se puede proceder de dos maneras:

- **1. Con el comando sbatch**_: Para enviar un trabajo a la cola (batch job) se usa un job_script, es decir, un archivo ejecutable (con extensión .sh, por ejemplo, "random.sh") con el que se solicita la asignación de recursos del supercomputador para efectuar una tarea, por ejemplo, una descarga de programas o datos desde internet. 

A continuación se describen algunos ejemplos de comandos sbatch y, en la sección 2.5 de "comandos más comunes", se presentan ejemplos de jobs_scripts y sus respectivos pasos de ejecución.

- Si por ejemplo quiero enviar a la cola un trabajo al que he titulado random.sh, lo puedo hacer con el comando:
  
`sbatch random.sh`

- Si se desea buscar trabajos que están en cola, se emplea el comando:

`squeue -u usuario`

- Para revisar el archivo de salida, generado en el momento en el que se envió el trabajo a la cola, se puede trabajar con el comando "cat", más el código del archivo generado, por ejemplo:

`cat 176544.out`

- 2. **Con el comando srun**: Para trabajar de forma interactiva o con una partición en tiempo real, esta forma de trabajo, se entiende mejor, con el siguiente ejemplo donde se correo un trabajo por 30 minutos en un nodo único:  

`srun -p <partition name> -t 0:30:00 -N 1 --pty /bin/bash -l`

`srun -p 6248 -t 0:30:00 -N 2 –pty /bin/bash -l`

Donde
-p 6248: indica el nombre de la partición, en este caso la 6248 .
-t 0:30:00: el tiempo de ejecución asignado para la tarea, en este caso 30 minutos.
-N 2: solicitud de uso de dos procesadores
/bin/bash: directorio donde se encuentran los softwares que queremos ejecutar.
 
## **6.Comandos más comunes y ejemplos de Scripts Sbatch**

**6.1. Descarga e instalación de Sratoolkit en el directorio home**

- Descarga

`wget http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-centos_linux64.tar.gz`

- Descompresión 

`tar -xzf sratoolkit.current-centos_linux64.tar.gz`

- Activación desde la ubicación del directorio bin 

`~/bin/sratoolkit.2.10-centos_linux64/bin/vdb-config --interactive`


**6.2. Descarga y activación de Miniconda**

- Descarga

`wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.exe`

- Activación

`source ~/.bashrc`

- Revisión del contenido de conda 

`conda list`

- Revision de version de conda

`conda --version`

**6.3. Ejemplos de comandos para descarga de secuencias**

Para efectuar las descargas, se puede trabajar directamente en la terminal del directorio work ó, lo más aconsejable es trabajar con un job_script y ejecutar el trabajo en cola. 

- Para trabajar directamente en la terminal, se puede usar el siguiente comando, sin embargo, como recomendación para secuencias muy grandes en este supercomputador, se ha logrado descargar hasta 5 secuencias sin problema:

`/home/usuario/bin/sratoolkit.2.10.9-centos_linux64/bin/prefetch --max-size 100G  ERR1013423 ERR1013446 -O /work/usuario/8_Wild_Norway/`

Si se prefiere trabajar con el job_script se deben seguir los siguientes pasos

-Crear el archivo ejecutable con extensión .sh bajo el nombre de sequence.sh; en el comando del archivo ejecutable se coloca el nombre de un archivo de texto que se crea previamente con el nombre de las secuencais a descargarse, como en el ejemplo adjunto a continuación:

_https://github.com/OceanoHPC/Genomics/blob/main/Scripts/sequence.sh_

- Mandar a la cola con el comando sbatch:

`sbatch sequence.sh`

- Revisar el trabajo en cola

`squeue -u usuario`

**6.4. Ejemplo de comando para copiar directorios**

Crear el archivo ejecutable con extensión .sh bajo el nombre de copy.sh

_https://github.com/OceanoHPC/Genomics/blob/main/Scripts/copy.sh_

- Mandar a la cola

`sbatch copy.sh`

- Revisar el trabajo en cola

`squeue -u usuario`

## **7. Trabajo con softwares externos en el HPC**

Es probable que al instalar softwares externos en el HPC se tenga alguna dificultad en el reconocimiento de los programas debido a las características de los mismos, que en gran parte son adaptadas para Windows. A modo de ejemplo, en esta sección, indicamos como trabajar con el software de desarga libre "R" en su última versión 4.1.2, desde su instalación en linux con línea de comando, hasta la ejecución de scripts con el gestor de colas.

**7.1. Descarga de Rv4.1.2.**

Para realizar la descarga e intalación de R, previamente se debe contar con la instalación de la herramienta conda en el HPC. También de debe considerar que R se puede instalar en cualquier directorio afín a los trabajos que desee realizar, sin embargo, para efectuar un orden adecuado y comprensible de los procedimientos, en esta sección emplearemos directorios exclusivos de trabajo

- Ingresar al HPC con usuario y contraseña asignadas por el administrador del clúster.
- Al acceder ingresará a su carpeta de usuario en home. Por ejemplo: `/home/maria.rueda/` 
- Traládese a un directorio de trabajo donde pueda ejecutar scripts: `cd /work/maria.rueda`
- En el directorio actual, cree una carpeta nueva para sus trabajos: `mkdir gwas_statgengwas`
- Ingrese al directorio de trabajo: `cd gwas_statgengwas` 
- En la terminal, constate de que disponga de conda colocando los siguientes comandos para revisar su versión: `conda --version` o el contenido de conda: `conda list` 
- En el mismo directorio en la terminal, proceda a la instalación de **Rv4.1.2** con el comando: `conda install r-base=4.1.2`. Indispensable, considerar las siguientes **_recomendaciones_**; es necesario mencionar que, en ocasiones los HPC cuentan con versiones anteriores de los softwares y antes de instalar una versión actualizada es necesario desintalar la anterior para evitar conflictos en el funcionamiento de los programas. La desintalación de una versión pasada de R, se puede hacer con el comando: `conda uninstall r-base=3.1.8`. Otra recomendación importante, es que, de presentarse alguna complicación con la instalación directa en la terminal, se puede optar por trabajar en un ambiente de trabajo, usando canales específicos de conda, como por ejemplo, lo indicado en la siguiente página: https://www.biostars.org/p/498049/ 

**7.2. Uso de R en la terminal**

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

**7.3 Ejecución de scripts de R con el gestor de colas**

A continuación se propone un ejemplo de una instrucción simple para ejecutar una gráfica con ggplot en el sistema de colas con un script ejecutable:

- Ingrese al directorio de trabajo /work/maria.rueda/gwas_statgengwas/
- Con un editor de texto como nano, cree un script de R con un nombre y la extensión ".R", así: `nano mat.R`. Dentro del archivo coloque las instrucciones que desea ejecutar para obtener la gráfica, como se indica en la imagen

![creación script R](https://user-images.githubusercontent.com/80792310/157528234-bee5373b-c8f6-4af8-8568-36d53e197f57.png)

_Cabe recalcar que el paquete (ggplot2) fue instalado previamente en la terminal en R y por ello únicamente en este script, se activa la librería (ggplot2) y se introduce la orden de la gráfica_

- Una vez creado el archivo **"mat.R"**, salga del editor de texto presionando Ctrl + X y guarde los cambios efectuados con el nombre del archivo.
- En el directorio /work/maria.rueda/gwas_statgengwas/, cree otro archivo con nano, esta vez, con la extensión de archivo ejecutable en cola **".sh"**, y con el nombre, **"r_mat.sh"**, como sigue.

![script ejecutable ".sh"](https://user-images.githubusercontent.com/80792310/157531447-0523bd0b-0c5f-4d2a-9f75-461840b6f40d.png)

_Como se nota en la imagen, el archivo "r_mat.sh", contiene el texto:_
 
`#!/bin/bash`
`#SBATCH --job-name=mat.sh`
`Rscript /work/maria.rueda/gwas_statgengwas/mat.R` 

_Donde la última línea indica la instrucción para el envio del archivo a ejecución en cola. Otros argumentos que se pueden usar como argumentos en el archivo ejecutable son, el envio a una partición específica: `#SBATCH --partition=LM`, número de CPUs para una tarea `#SBATCH --cpus-per-task=12`, aviso por email: `#SBATCH --mail-type=END` y `#SBATCH --mail-user=mjose.gallardo@pucv.cl`; entre otros.

- Una vez creado el script de R (**"mat.R"**) y su correspondiente archivo para ejecución(**"r_mat.sh"**), solo queda por enviar el trabajo a la cola. Para ello se emplea el comando descrito anteriormente `sbatch r_mat.sh` y por defecto el gráfico que se ha creado para este ejemplo con ggplot, aparecerá en el directorio donde estamos trabajando y se puede comprobar su  existencia con el comando `ls -l -h /work/maria.rueda/gwas_statgengwas/`. 

![imagen](https://user-images.githubusercontent.com/80792310/157533834-ba625d70-a0c5-483b-8c63-6e10e9f54a23.png)

_Como se nota en la imagen, el archivo ggplot en formato png aparece en la lista de archivos creados, este puede ser exportado con un cliente externo como WinSCP o directamente al escritorio en caso de trabajar con linux._

El resultado del archivo png es el siguiente:

![archivo png resultado del script con ggplot](https://user-images.githubusercontent.com/80792310/157534455-b4af66c7-e754-443b-9911-f41de182388b.png)
