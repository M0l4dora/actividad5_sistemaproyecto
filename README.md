# Actividad 5: Modelado de Datos con Estructuras (Struct) y Punteros

**Materia:** Laboratorio de Programación (LPR) — 5.º 3.º A-B  
**Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López  
**Profesores:** Ganduglia Yamil y Mansilla Muñoz York Elías  
**Ciclo lectivo:** 2026

---

## Integrante

- **Julian Fricker**

## Descripción del modelo

Este proyecto tiene como objetivo comprender y aplicar el modelado de datos
mediante estructuras (`struct`) y punteros en C++. Se explora cómo la memoria
RAM almacena y gestiona los datos, utilizando direcciones hexadecimales para
visualizar la ubicación de las variables en memoria.

El programa modela una **entidad del Proyecto Integrador Anual (P.I.A.)**: un
sensor o módulo de hardware representado por la estructura `EntidadProyecto`,
compuesta por los miembros `id` (identificador), `nombre` (descripción del
sensor) y `metrica` (lectura o medición). El ingreso de datos se realiza por
referencia mediante un puntero y el operador flecha (`->`), y luego se verifican
los valores almacenados junto con la dirección física de memoria del struct.

## Estructura del repositorio

```text
sistemaproyecto/
├── .gitignore                       <-- Reglas de exclusión
├── LICENSE                          <-- Licencia MIT escolar
├── README.md                        <-- Portada e información del proyecto
├── docs/
│   ├── InformeEEST1_LPR2026_ACT05_Fricker_v1.0.0.pdf
│   └── manuales/
│       ├── manual_programador_v1.0.0.pdf
│       └── manual_programador_v1.0.0.md
├── src/
│   ├── main.cpp                     <-- Código fuente C++
│   └── sistemaproyecto.exe          <-- Ejecutable compilado (evidencia)
└── capturas/
    ├── codigo_fuente.png
    ├── compilacion.png
    └── ejecucion_struct.png
```

## Código fuente

El programa completo se encuentra en [`src/main.cpp`](src/main.cpp). La
estructura central es:

```cpp
struct EntidadProyecto {
    int id;              // Identificador único de la entidad
    char nombre[50];     // Nombre o descripción del sensor/módulo
    float metrica;       // Lectura: temperatura, consumo, avance, etc.
};
```

El acceso a los miembros se realiza por puntero con el operador flecha:

```cpp
void cargarDatos(EntidadProyecto* ptr) {
    cout << "=> Ingrese el ID de la entidad (entero): ";
    cin >> ptr->id;

    cin.ignore(); // Limpia el Enter pendiente del buffer

    cout << "=> Ingrese el Nombre o Descripcion: ";
    cin.getline(ptr->nombre, 50);

    cout << "=> Ingrese la Metrica de Operacion (decimal/float): ";
    cin >> ptr->metrica;
}
```

## Compilación y ejecución

Requisitos: `g++` (MSYS2 / MinGW-w64) y una terminal en Windows.

```powershell
# 1. Compilar generando el ejecutable en src/
g++ src/main.cpp -o src/sistemaproyecto.exe

# 2. Ejecutar
.\src\sistemaproyecto.exe
```

Compilación recomendada con verificación de advertencias:

```powershell
g++ -std=c++17 -Wall -Wextra src/main.cpp -o src/sistemaproyecto.exe
```

El ejecutable ya compilado se incluye en `src/sistemaproyecto.exe` como
evidencia de la compilación. El programa incluye una pausa final
(`Presione Enter para finalizar...`) para que la consola no se cierre
automáticamente al ejecutar el `.exe` con doble clic.

## Capturas de ejecución

### Código fuente

![Código fuente en C++](capturas/codigo_fuente.png)

### Compilación

![Compilación con g++](capturas/compilacion.png)

### Ejecución del programa

![Ejecución del programa](capturas/ejecucion_struct.png)

## Ramas del repositorio

El historial de desarrollo está ramificado de la siguiente manera:

- `main`: rama principal con la versión final integrada.
- `development`: rama de desarrollo donde se realizaron los commits de avance.

## Documentación

- Informe APA 7: [`docs/InformeEEST1_LPR2026_ACT05_Fricker_v1.0.0.pdf`](docs/InformeEEST1_LPR2026_ACT05_Fricker_v1.0.0.pdf)
- Manual del programador (PDF): [`docs/manuales/manual_programador_v1.0.0.pdf`](docs/manuales/manual_programador_v1.0.0.pdf)
- Manual del programador (Markdown): [`docs/manuales/manual_programador_v1.0.0.md`](docs/manuales/manual_programador_v1.0.0.md)

## Enlace del repositorio

<https://github.com/M0l4dora/actividad5_sistemaproyecto.git>
