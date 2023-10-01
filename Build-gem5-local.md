# Construir gem5 en local

Para realizar esto necesita de un sistema nativo de linux, o utilizar alguna terminal de linux con wsl en windows.

Puede seguir las instrucciones en la siguiente [guía](https://www.gem5.org/documentation/general_docs/building). Se muestran aquí los principales pasos a modo de resumen, sin embargo en la guía se muestra distintos errores y posibles soluciones que podrían ser de ayuda.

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

Building with SCons (1h~2h):

El siguiente comando se ejecuta en `gem5/` construye el simulador con SCons, se recomienda cerrar todas las aplicaciones en su computadora, se debe indicar la cantidad de threads como, selecciones una cantidad a corde a su computadora, ejemplo para 8 cores `j8`:

```bash
scons build/X86/gem5.opt -8
```


