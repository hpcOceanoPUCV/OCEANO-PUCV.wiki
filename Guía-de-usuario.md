### **Proyecto Genómica Poblacional HPC OceanoPUCV**

**Descripción**

Este proyecto busca analizar la estructura poblacional entre poblaciones silvestres y domesticadas de _Salmo salar_. Para cumplir con este objetivo, se emplea el supercomputador Oceano de la Pontificia Universidad Católica de Valparaíso, dentro del que se trabaja con el clúster "OCEANO". En esta sección se realiza una breve descripción sobre el acceso, elementos y comandos comunes para trabajar en el HPC. 

**1. Claves de acceso**

ssh: usuario@200.54.220.139 -p 2525

Solicita tu password con el director académico del clúster.

**2. Elementos de trabajo en el clúster "OCEANO"**

**2.1. Particiones y nodos**

Para observar las particiones se trabaja con el comando:

_scontrol show partition_

A continuación aparecerán las particiones  con su respectiva información, en el clúster Océano se cuenta con 3 particiones

_**- PartitionName=CPU**_
   AllowGroups=ALL AllowAccounts=ALL AllowQos=ALL
   AllocNodes=ALL Default=YES QoS=N/A
   DefaultTime=NONE DisableRootJobs=NO ExclusiveUser=NO GraceTime=0 Hidden=NO
   MaxNodes=UNLIMITED MaxTime=1-00:00:00 MinNodes=0 LLN=NO MaxCPUsPerNode=UNLIMI       

_**- PartitionName=LM**_
   AllowGroups=ALL AllowAccounts=ALL AllowQos=ALL
   AllocNodes=ALL Default=NO QoS=N/A
   DefaultTime=NONE DisableRootJobs=NO ExclusiveUser=NO GraceTime=0 Hidden=NO
   MaxNodes=UNLIMITED MaxTime=1-00:00:00 MinNodes=0 LLN=NO MaxCPUsPerNode=UNLIMI     

_**- PartitionName=GPU**_
   AllowGroups=ALL AllowAccounts=ALL AllowQos=ALL
   AllocNodes=ALL Default=NO QoS=N/A
   DefaultTime=NONE DisableRootJobs=NO ExclusiveUser=NO GraceTime=0 Hidden=NO
   MaxNodes=UNLIMITED MaxTime=1-00:00:00 MinNodes=0 LLN=NO MaxCPUsPerNode=UNLIM
     
En el caso de que se quiera observar un resumen de las particiones disponibles con sus respectivos nodos, se emplea el comando:

_sinfo_

De donde se desplegará la siguiente información, dependiendo de la disponibilidad de particiones y nodos.

PARTITION   AVAIL  TIMELIMIT   NODES  STATE  NODELIST
CPU*         up   1-00:00:00      1   alloc computo-02
CPU*         up   1-00:00:00     10   idle  computo-[01,03-11]
LM           up   1-00:00:00      2   idle  computo-lm-[01-02]
GPU          up   1-00:00:00      1   idle  computo-gpu-01

Si se requiere obtener información específica sobre los nodos o el detalle específico de un nodo, se pueden usar respectivamente los siguientes comandos:

_sinfo --Node –long_

_scontrol show node computo-lm-02_

**2.2. Directorios disponibles para trabajar**

/home/jose.gallardo/ -> Instalación de programas

/scratch/jose.gallardo/ -> Envio de resultados de análisis

/work/jose.gallardo/ -> Almacenamiento de datos crudos

Para revisar el espacio disponible en el directorio se usa por ejemplo el comando **_df -h /home/jose.gallardo/_**

**2.3. Sistema de colas SLURM**

Para la asignacion de recursos (nodos y particiones), donde se realizarán los trabajos, el clúster OCEANO funciona con el administrador de colas de trabajo Slurm (Simple Linux Utility for Resources Management). Para enviar un trabajo a la cola (batch job) se trabaja con un job_script, es decir, un archivo ejecutable (con extensión .sh, por ejemplo, "random.sh") con el que se solicita la asignación de recursos del supercomputador para efectuar una tarea, por ejemplo, una descarga de varias secuencias de una población. A continuación se describen los comandos para la ejecución de trabajos y, en la sección 2.5 de "comandos más usados", se presenta un ejemplo de un job_script para ejecutar la copia de un directorio en otro directorio

- Si por ejemplo quiero enviar a la cola un trabajo al que he titulado random.sh, lo puedo hacer con el comando:
  
_sbatch random.sh_

- Si se desea buscar trabajos que están en cola, trabajo con el comando "squeue -u" más el nombre del usuario, por ejemplo:

_squeue -u jose.gallardo_

- Para revisar el archivo de salida, generado en el momento en el que se envió el trabajo a la cola, se puede trabajar con el comando "cat", más el código del archivo generado, por jemplo:

_cat 176544.out_

**2.4. Avances del Proyecto de poblaciones**

En el directorio **/work/jose.gallardo/**, se han descargado las "secuencias.SRA" de 8 poblaciones de _Salmo salar_,  distribuidas en subdirectorios con el nombre de cada población, de estas, cinco son domesticadas (1_North American, 2_Tasmania_SCIRO, 3_Domesticated_Schotish, 6_Chile, 7_Aquagen) y, tres son silvestres (4_Norway_12, 5_Norway_24, 8_Wild_Norway ). Cabe recalcar que, para las poblaciones silvestres North American y Tasmania SCIRO, se cuenta con el archivo VCF y, la descarga de las otras 6 poblaciones comprende una totalidad de 366 secuencias, todas con Library Layout "paired".
         
**2.5. Comandos usados y Scripts Sbatch**

**_2.5.1. Descarga e instalación de Sratoolkit en el directorio home_**

_wget http://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-centos_linux64.tar.gz_

- Descompresion Sratoolkit

_tar -xzf sratoolkit.current-centos_linux64.tar.gz_

- Activar Sratoolkit

_~/bin/sratoolkit.2.10-centos_linux64/bin/vdb-config --interactive_


**_2.5.2. Descarga de Miniconda_**

_wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.exe_

- Activacion de miniconda 

_source ~/.bashrc_

- Revision del contenido de conda 

_conda list_

- Revision de version de conda

_conda --version_

**_2.5.3. Ejemplo de comandos para descarga de secuencias_**

Para efectuar las descargas, se puede trabajar directamente en la terminal del directorio work ó, lo más aconsejable es trabajar con un job_script y ejecutar el trabajo en cola. 

- Para trabajar directamente en la terminal, se puede usar el siguiente comando, sin embargo, como recomendación para secuencias muy grandes en este supercomputador, se ha logrado descargar hasta 5 secuencias sin problema:

_/home/jose.gallardo/bin/sratoolkit.2.10.9-centos_linux64/bin/prefetch --max-size 100G  ERR1013423 ERR1013446 ERR1013447 -O /work/jose.gallardo/8_Wild_Norway/_

- Si se prefiere trabajar con el job_script se deben seguir los siguientes pasos

-Crear el archivo ejecutable con extensión .sh bajo el nombre de sequence.sh; en el comando del archivo ejecutable se coloca el nombre d eun archivo de texto que se crea previamente con el nombre de las secuencais a descargarse, como en el ejemplo adjunto a continuación:

_https://github.com/OceanoHPC/OceanoPUCV/blob/main/sequence.sh_

- Mandar a la cola con el comando sbatch:

_sbatch sequence.sh_

- Revisar el trabajo en cola

_squeue -u jose.gallardo_

**_2.5.4. Ejemplo de comando para copiar directorios_**

Crear el archivo ejecutable con extensión .sh bajo el nombre de copy.sh

_https://github.com/OceanoHPC/OceanoPUCV/blob/main/copy.sh_

- Mandar a la cola

_sbatch copy.sh_

- Revisar el trabajo en cola

_squeue -u jose.gallardo_





