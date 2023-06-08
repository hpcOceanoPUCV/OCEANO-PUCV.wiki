## **Comandos más comunes y ejemplos de Scripts Sbatch**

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