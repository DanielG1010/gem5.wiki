# Construir gem5 en local

Para realizar esto necesita de un sistema nativo de linux, o utilizar alguna terminal de linux con wsl en windows. WARNING si intenta utilizar la VM que fué compartida con liteX, va tener un error que no he podido arreglar. 

Puede seguir las instrucciones en la siguiente [guía](https://www.gem5.org/documentation/general_docs/building). Se muestran aquí los principales pasos a modo de resumen, sin embargo en la guía se muestran distintos errores y posibles soluciones que podrían ser de ayuda.

Setup on Ubuntu 22.04

Install dependencies:
```
sudo apt install build-essential git m4 scons zlib1g zlib1g-dev \
    libprotobuf-dev protobuf-compiler libprotoc-dev libgoogle-perftools-dev \
    python3-dev libboost-all-dev pkg-config
```

Getting the code:

Se recomienda la siguiente estructura para el lab2:
```bash
lab2
├── gem5
└── Laboratorio2_2Sem23
```

Clonar el repo de gem5:
```bash
git clone https://github.com/DanielG1010/gem5.git
```

Building with SCons (1h~3h):

El siguiente comando se ejecuta en `gem5/` construye el simulador con SCons, se recomienda cerrar todas las aplicaciones en su computadora, se debe indicar la cantidad de threads como, selecciones una cantidad a corde a su computadora, ejemplo para 8 cores `j8`:

```bash
scons build/X86/gem5.opt -j8
```

Para comprobar que todo funciono, puede probar realizar una simulación sencilla de un hello world en un sistema X86 con dos niveles de cache:

```bash
build/X86/gem5.opt configs/learning_gem5/part1/two_level.py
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

