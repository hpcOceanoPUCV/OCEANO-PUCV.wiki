### **Descripción**

El clúster Océano de la PUCV fue diseñado y fabricado para la Pontificia Universidad Católica de Valparaíso por la empresa [DELL](https://www.delltechnologies.com/). El cluster funciona con el gestor de colas [SLURM](slurm.schedmd.com) (Simple Linux Utility for Resources Management) uno de los sistemas de administración más populares entre los HPC a nivel global. En esta guía se realiza una breve descripción de los recursos computacionales del HPC Océano así como instrucciones básicas para el acceso y el trabajo en el HPC. 

**Acceso**

El acceso se realiza de forma remota por medio de un canal SSH (Secure Shell) en el que toda la información está cifrada.

ssh: usuario@200.54.220.139 -p 2525

La cuenta de usuario se solicita al director académico del cluster.

**Particiones y nodos**

Para observar las particiones se trabaja con el comando:

_`scontrol show partition_`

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

**Directorios disponibles para cada usuario**

/home/usuario/ -> Instalación de programas

/scratch/usuario/ -> Envio de resultados de análisis

/work/usuario/ -> Almacenamiento de datos crudos

Para revisar el espacio disponible en el directorio se usa por ejemplo el comando **_df -h /home/usuario/_**

**Sistema de colas SLURM**

Para enviar un trabajo a la cola (batch job) se trabaja con un job_script, es decir, un archivo ejecutable (con extensión .sh, por ejemplo, "random.sh") con el que se solicita la asignación de recursos del supercomputador para efectuar una tarea, por ejemplo, una descarga de programas o datos desde internet. A continuación se describen algunos ejemplos de comandos para la ejecución de trabajos y, en la sección 2.5 de "comandos más usados", se presenta un ejemplo de un job_script para ejecutar la copia de un directorio en otro directorio.

- Si por ejemplo quiero enviar a la cola un trabajo al que he titulado random.sh, lo puedo hacer con el comando:
  
_sbatch random.sh_

- Si se desea buscar trabajos que están en cola, trabajo con el comando "squeue -u" más el nombre del usuario, por ejemplo:

_squeue -u usuario_

- Para revisar el archivo de salida, generado en el momento en el que se envió el trabajo a la cola, se puede trabajar con el comando "cat", más el código del archivo generado, por ejemplo:

_cat 176544.out_
         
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

_squeue -u usuario_

**_2.5.4. Ejemplo de comando para copiar directorios_**

Crear el archivo ejecutable con extensión .sh bajo el nombre de copy.sh

_https://github.com/OceanoHPC/OceanoPUCV/blob/main/copy.sh_

- Mandar a la cola

_sbatch copy.sh_

- Revisar el trabajo en cola

_squeue -u usuario_





