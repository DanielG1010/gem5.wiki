# Construir gem5 en docker

### Clonar el repositorio de gem5

Clone el repositorio a la par de donde vaya a clonar el repo del lab2 luego, pues se recomienda la siguiente estructura:

```bash
lab2
├── gem5
└── Laboratorio2_2Sem23
```
El nombre `Laboratorio2_2Sem23` dependerá de su grupo.

Para clonar el repo de gem5:
```bash
git clone https://github.com/DanielG1010/gem5.git
```

### Descarga docker y la imagen de docker

Para instalar docker y ver su uso básico vaya a la guía en [docker](https://github.com/EL4314/Laboratorio1_1Sem23/wiki/Guia_docker).

La imagen de docker a utilizar requiere cambios iniciales, para descargarla utilice el comando `docker pull`

```bash
docker pull gcr.io/gem5-test/ubuntu-22.04_all-dependencies:v22-1
```

### Crear una nueva imagen para el laboratorio

En este paso vamos a generar una nueva imagen de docker, que tendrá todo lo necesario para el laboratorio, esto se hará usando el `Dockerfile`, puede descargarlo en el tD [aquí](https://tecdigital.tec.ac.cr/dotlrn/classes/E/EL4314/S-2-2023.CA.EL4314.1/file-storage/view/docker%2FDockerfile). Y ejecute el comando en la misma carpeta donde este el dockerfile.

```
docker build -t arqui_gem5 .
```

Cree un nuevo contenedor a partir de la imagen creada y monte el directorio de `lab2/`, para este caso se está definiendo el nombre del contenedo como `arqui_gem5`. Reemplace la ruta `/home/daniel/arqui/lab2` según la ruta en su sistema.

```bash
docker run --name arqui_gem5 -it --volume /home/daniel/arqui/lab2:/root/lab2 arqui_gem5
```

Para salir del contenedor puede usar `exit`.

### Construir el simulador mediante scons (1h~3h)

Este paso puede tomar tiempo, se recomienda antes de ejecutarlo cerrar todas las aplicaciones en su computadora, el tiempo que dura dependerá de su sistema.

Iniciar el contenedor con `docker start arqui_gem5`.

El comando para hacer el build require indicar la cantidad de threads a utilizar, escoga una opcion apropiada según la cantidad de cpus de su sistema, ejemplo para un cpu con 8 cores `j8`.

El siguiente realiza el build y se ejecuta desde el host pero corre en el contenedor con el comando `docker exec -it arqui_gem5`


```bash
docker exec -it arqui_gem5 bash -c "cd /root/lab2/gem5 && scons build/X86/gem5.opt -j8"
```

Si lo desea también puede entrar manualmente al contenedor y ejecutar el comando entre comillas `scons build/X86/gem5.opt -j8` desde `root/lab2/gem5` estando dentro del contenedor.

Para comprobar que todo funciono, puede probar realizar una simulación sencilla de un hello world en un sistema X86 con dos niveles de cache, esto dentro del contenedor en la carpeta `root/lab2/gem5/`:

```bash
build/X86/gem5.opt configs/learning_gem5/part1/two_level.py
```

o puede hacerlo desde el host con el comando `docker exec` (asegurese de el contenedor esta corriendo con `docker start arqui_gem5` y `docker ps`)

```bash
docker exec -it arqui_gem5 bash -c "cd /root/lab/gem5 && build/X86/gem5.opt configs/learning_gem5/part1/two_level.py"
```

La cual tiene el siguiente resultado:

```
gem5 Simulator System.  https://www.gem5.org
gem5 is copyrighted software; use the --copyright option for details.

gem5 version 23.0.1.0
gem5 compiled Sep 25 2023 06:50:43
gem5 started Sep 25 2023 20:31:20
gem5 executing on 36c4aed7f767, pid 15
command line: build/X86/gem5.opt configs/learning_gem5/part1/two_level.py

/root/lab2/gem5/configs/learning_gem5/part1/../../../tests/test-progs/hello/bin/x86/linux/hello
/root/lab2/gem5/configs/learning_gem5/part1/../../../tests/test-progs/hello/bin/x86/linux/hello
Global frequency set at 1000000000000 ticks per second
src/mem/dram_interface.cc:690: warn: DRAM device capacity (8192 Mbytes) does not match the address range assigned (512 Mbytes)
src/base/statistics.hh:279: warn: One of the stats is a legacy stat. Legacy stat is a stat that does not belong to any statistics::Group. Legacy stat is deprecated.
system.remote_gdb: Listening for connections on port 7000
Beginning simulation!
src/sim/simulate.cc:194: info: Entering event queue @ 0.  Starting simulation...
Hello world!
Exiting @ tick 57562000 because exiting with last active thread context
```

