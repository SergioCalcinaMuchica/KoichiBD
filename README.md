# KoichiBD

Simulador de disco duro y capa de almacenamiento de un gestor de base de datos, escrito en C++.

El proyecto muestra cómo una base de datos guarda la información en un disco. Simula platos, superficies, pistas y sectores con carpetas y archivos de texto, y maneja los datos por bloques.

> Proyecto académico individual (2025). Es la base de un gestor de datos, todavía no es un gestor completo.

## Qué hace

- Crea un disco con el número de platos, pistas, sectores y bytes por sector que elija el usuario.
- Convierte una dirección lógica (LBA) en su ubicación física dentro del disco.
- Lee y escribe bloques completos usando un buffer en memoria.
- Controla qué bloques están libres con un bitmap.
- Registra esquemas de longitud fija y les asigna el primer bloque libre.
- Guarda los datos del disco, para poder cerrarlo y volver a abrirlo.

## Cómo funciona

```text
main  ->  BufferManager  ->  MicroControlador  ->  Disco
menú      bloques en         convierte LBA        lee y escribe
          memoria            en ruta física       los sectores
```

| Archivo | Función |
|---|---|
| `main.cpp` | Muestra el menú, registra esquemas y actualiza el bitmap |
| `BufferManager` | Carga bloques en memoria y los escribe en el disco |
| `MicroControlador` | Convierte una dirección LBA en plato, superficie, pista y sector |
| `DISCO` | Crea el disco y lee o escribe cada sector |

### El disco

Cada sector es un archivo de texto dentro de esta estructura:

```text
Disco/
  Plato0/
    Superficie0/
      Pista0/
        Sector0.txt
        Sector1.txt
```

### Los bloques

Un bloque junta el mismo sector y la misma pista de todas las superficies. Así, en un disco real, el brazo no tendría que moverse para leer un bloque completo.

### El bloque 0

Guarda la información general del disco:

```text
0--#0#---#4081            cabecera del bloque
4#20#8#512#8#2560--       platos, pistas, sectores, bytes por sector, sectores por bloque, espacio ocupado
1100000000...             bitmap (1 es ocupado, 0 es libre)
titanic#1                 esquema y bloque asignado
```

## Cómo ejecutarlo

Necesitas **Windows** y un compilador con soporte para C++17, como MinGW.

```bash
git clone https://github.com/SergioCalcinaMuchica/KoichiBD.git
cd KoichiBD
g++ -std=c++17 main.cpp Microcontrolador.cpp DISCO.cpp BufferManager.cpp -o main
./main
```

Elige **1** para crear un disco o **2** para continuar con uno que ya existe.

> Crear un disco nuevo borra el disco anterior.

### Valores para probar

| Dato | Valor |
|---|---|
| Platos | 4 |
| Pistas | 20 |
| Sectores | 8 |
| Bytes por sector | 512 |
| Sectores por bloque | 8 |

Los sectores por bloque deben ser el doble del número de platos, porque cada plato tiene dos superficies.

## Limitaciones

- Solo funciona en Windows, por el formato de las rutas.
- De cada esquema se guarda el nombre y su bloque, pero todavía no sus atributos.
- La opción "Insertar datos" aparece en el menú, pero aún no está implementada.
- El buffer no tiene límite de tamaño ni política de reemplazo.

## Próximos pasos

- [ ] Guardar los atributos de cada esquema
- [ ] Insertar registros de longitud fija desde `titanic.csv`
- [ ] Permitir registros de longitud variable
- [ ] Agregar una política de reemplazo al buffer, como LRU
- [ ] Hacer que funcione también en Linux

## Qué aprendí

- Cómo se organiza un disco y cómo se traduce una dirección LBA.
- Por qué las bases de datos trabajan con bloques y usan un buffer.
- Cómo usar un bitmap para administrar el espacio libre.

## Referencias

- Silberschatz, Korth y Sudarshan, *Database System Concepts*
- Garcia-Molina, Ullman y Widom, *Database Systems: The Complete Book*
- OSDever, [LBA to CHS](http://www.osdever.net/tutorials/view/lba-to-chs)
- ChatGPT, como apoyo de consulta

## Autor

**Sergio Calcina Muchica**, estudiante de Ciencia de la Computación en la UNSA (Arequipa, Perú)

[LinkedIn](https://www.linkedin.com/in/sergio-calcina-muchica-5190793b8/) | [GitHub](https://github.com/SergioCalcinaMuchica)
