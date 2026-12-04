# Manual del Programador v1.0.0

**Proyecto:** sistemaproyecto — Actividad 5  
**Materia:** Laboratorio de Programación (LPR) — 5.º 3.º A-B  
**Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López  
**Autor:** Julian Fricker  
**Ciclo lectivo:** 2026

---

## 1. Introducción

Este manual explica los conceptos fundamentales utilizados en el programa
`src/main.cpp`: las estructuras (`struct`), los punteros, el operador flecha
(`->`), el pasaje por referencia y el manejo del buffer de entrada con
`cin.ignore()`. El objetivo es que cualquier programador pueda comprender,
compilar y extender el modelo de datos del proyecto.

El modelo implementado representa una entidad genérica del Proyecto Integrador
Anual (P.I.A.): un sensor o módulo de hardware con un identificador, un nombre
descriptivo y una métrica de operación.

---

## 2. Estructuras (`struct`)

Una estructura es un tipo de dato compuesto que agrupa variables de distintos
tipos bajo un mismo nombre. En lugar de declarar variables sueltas, el struct
permite modelar una entidad completa del mundo real y mantener sus atributos
juntos en memoria.

```cpp
struct EntidadProyecto {
    int id;              // Identificador único
    char nombre[50];     // Nombre o descripción (cadena de caracteres)
    float metrica;       // Lectura o medición (número decimal)
};
```

### 2.1 Ventajas del modelado con struct

- **Heterogeneidad:** permite combinar tipos distintos (`int`, `char[]`,
  `float`) en una sola entidad lógica.
- **Organización:** el código resulta más legible y coherente, porque los datos
  relacionados viajan juntos.
- **Mantenibilidad y escalabilidad:** agregar un nuevo atributo implica
  modificar una sola definición.
- **Pasaje eficiente:** una función puede recibir toda la entidad mediante un
  único parámetro (idealmente un puntero).

### 2.2 Declaración e inicialización

```cpp
EntidadProyecto miEntidad = {0, "Vacio - Julian Fricker", 0.0f};
```

La inicialización de seguridad asigna valores válidos desde el comienzo, evitando
lecturas de memoria indeterminada.

---

## 3. Punteros y pasaje por referencia

Un puntero es una variable que almacena una **dirección de memoria**. El
operador `&` obtiene la dirección de una variable y el operador `*` permite
desreferenciar un puntero para acceder al valor apuntado.

```cpp
EntidadProyecto miEntidad;
EntidadProyecto* ptr = &miEntidad; // ptr guarda la dirección de miEntidad
```

### 3.1 Pasaje por copia vs. pasaje por referencia

| Aspecto | Pasaje por copia | Pasaje por puntero/referencia |
|---|---|---|
| Datos transferidos | Se duplica el struct completo | Solo se transfiere una dirección (8 bytes en x64) |
| Uso de RAM | Mayor | Mínimo |
| Modificación del original | No (se modifica la copia) | Sí (se modifica el original) |
| Rendimiento | Menor para structs grandes | Mayor |

En el programa, la función `cargarDatos` recibe la dirección del struct:

```cpp
cargarDatos(&miEntidad);
```

De esta forma, los cambios realizados dentro de la función impactan directamente
en `miEntidad`, sin crear una copia pesada en la pila (Stack).

---

## 4. Operador flecha (`->`)

El operador flecha se utiliza para acceder a los miembros de una estructura a
través de un puntero. Es una forma abreviada de combinar la desreferenciación y
el acceso al miembro:

```cpp
ptr->id        // equivalente a (*ptr).id
ptr->nombre    // equivalente a (*ptr).nombre
ptr->metrica   // equivalente a (*ptr).metrica
```

No es posible utilizar la notación de punto (`ptr.id`) cuando la variable es un
puntero, porque el operador punto espera un objeto (o una referencia) y no una
dirección de memoria. Para usar el punto habría que desreferenciar primero:
`(*ptr).id`. El operador flecha evita esa sintaxis y mejora la legibilidad.

---

## 5. Buffer de entrada y `cin.ignore()`

Cuando se lee un número con `cin >>`, el carácter Enter (`\n`) que el usuario
ingresa queda pendiente en el buffer de entrada. Si inmediatamente después se
ejecuta `cin.getline()`, esta función encuentra ese `\n`, interpreta que la
línea terminó y devuelve una cadena vacía, omitiendo el ingreso del nombre.

La solución es limpiar el buffer antes del `getline`:

```cpp
cin >> ptr->id;
cin.ignore(); // descarta el '\n' remanente
cin.getline(ptr->nombre, 50);
```

### 5.1 Versión robusta

Para descartar cualquier residuo (no solo un carácter), puede utilizarse:

```cpp
#include <limits>
cin.ignore(numeric_limits<streamsize>::max(), '\n');
```

De este modo se garantiza que el próximo `getline` lea correctamente la línea
completa ingresada por el usuario.

---

## 6. Código completo comentado

```cpp
/*
   ====================================================================
   Materia: Laboratorio de Programación (LPR) — 5°
   Archivo: src/main.cpp
   Actividad 5: Modelado de datos con Structs y Punteros
   Alumno: Julian Fricker
   ====================================================================
*/

#include <iostream>
#include <limits>
#include <cstring>

using namespace std;

// 1. DEFINICIÓN DE LA ESTRUCTURA
struct EntidadProyecto {
    int id;
    char nombre[50];
    float metrica; // Lecturas de sensores, consumo, avance, etc.
};

// Prototipo de función con pasaje por dirección mediante puntero
void cargarDatos(EntidadProyecto* ptr);

int main() {
    // Inicialización de seguridad en la memoria Stack
    EntidadProyecto miEntidad = {0, "Vacio - Julian Fricker", 0.0f};

    cout << "=====================================================" << endl;
    cout << "  MODELADO STRUCT - ESTUDIANTE: Julian Fricker" << endl;
    cout << "=====================================================" << endl;

    // Invocación enviando la dirección física de memoria con '&'
    cargarDatos(&miEntidad);

    cout << "\n=== DATOS VERIFICADOS EN LA MEMORIA RAM ===" << endl;
    cout << "ID Registrado:     " << miEntidad.id << endl;
    cout << "Nombre Registrado: " << miEntidad.nombre << endl;
    cout << "Metrica Guardada:  " << miEntidad.metrica << endl;
    cout << "Direccion RAM Hexadecimal: " << &miEntidad << endl;
    cout << "=====================================================" << endl;

    // Pausa final: evita que la consola se cierre automáticamente
    // al ejecutar el .exe con doble clic en Windows.
    cout << "\nPresione Enter para finalizar...";
    cin.ignore(numeric_limits<streamsize>::max(), '\n');
    cin.get();

    return 0; // Código 0: Finalización exitosa
}

void cargarDatos(EntidadProyecto* ptr) {
    cout << "\n--- INGRESO DE DATOS MEDIANTE OPERADOR FLECHA ---" << endl;

    cout << "=> Ingrese el ID de la entidad (entero): ";
    cin >> ptr->id;

    // Limpieza del buffer obligatoria antes de cin.getline
    cin.ignore();

    cout << "=> Ingrese el Nombre o Descripcion: ";
    cin.getline(ptr->nombre, 50);

    cout << "=> Ingrese la Metrica de Operacion (decimal/float): ";
    cin >> ptr->metrica;
}
```

---

## 7. Compilación y ejecución

```powershell
# Compilación básica
g++ src/main.cpp -o src/sistemaproyecto.exe

# Compilación con estándar C++17 y advertencias
g++ -std=c++17 -Wall -Wextra src/main.cpp -o src/sistemaproyecto.exe

# Ejecución
.\src\sistemaproyecto.exe
```

### 7.1 Ejemplo de ejecución

```text
=====================================================
  MODELADO STRUCT - ESTUDIANTE: Julian Fricker
=====================================================

--- INGRESO DE DATOS MEDIANTE OPERADOR FLECHA ---
=> Ingrese el ID de la entidad (entero): 5
=> Ingrese el Nombre o Descripcion: Sensor DHT11 - Modulo de temperatura
=> Ingrese la Metrica de Operacion (decimal/float): 23.75

=== DATOS VERIFICADOS EN LA MEMORIA RAM ===
ID Registrado:     5
Nombre Registrado: Sensor DHT11 - Modulo de temperatura
Metrica Guardada:  23.75
Direccion RAM Hexadecimal: 0xfb8ffffe30
=====================================================

Presione Enter para finalizar...
```

La dirección hexadecimal puede variar entre ejecuciones, ya que el sistema
operativo decide en qué zona de la memoria RAM se aloja el struct.

La pausa final con `cin.get()` mantiene abierta la ventana de la consola hasta
que el usuario presione Enter. De este modo, al ejecutar el `.exe` con doble
clic, los resultados no desaparecen de la pantalla.

---

## 8. Buenas prácticas

1. Inicializar siempre las estructuras antes de usarlas.
2. Verificar el rango de los índices y el tamaño de los arreglos de caracteres.
3. Limpiar el buffer de entrada antes de `cin.getline()`.
4. Preferir el pasaje por puntero o referencia para structs grandes.
5. Usar `const` en los punteros de solo lectura:
   `void mostrarDatos(const EntidadProyecto* ptr);`
6. Compilar con `-Wall -Wextra` para detectar advertencias tempranas.

---

## 9. Referencias

- Cplusplus. (s.f.). *Structures*. <https://cplusplus.com/doc/tutorial/structures/>
- cppreference.com. (s.f.). *std::basic_istream::ignore*.
  <https://en.cppreference.com/w/cpp/io/basic_istream/ignore>
- GCC. (s.f.). *GCC online documentation*. <https://gcc.gnu.org/onlinedocs/>
- Git. (s.f.). *Pro Git* (2.ª ed.). <https://git-scm.com/book/es/v2>

---

## 10. Enlace del repositorio

<https://github.com/M0l4dora/actividad5_sistemaproyecto.git>
