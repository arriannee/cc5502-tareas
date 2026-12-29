# Tarea 1: Introducción a C++

- Curso: CC5502 Geometría Computacional
- Profesora: Nancy Hitschfeld-Kahler
- Auxiliar: Gustavo Medel
- Ayudante: Catalina Gajardo
- Estudiante: Arianne Peña

[Enunciado de la tarea](docs/enunciado.pdf)

## Compilación y pruebas

Con GNU Make y un compilador compatible con C++17, ejecuta desde la raíz del repositorio

```sh
cd tarea-1
make
make test
```

También puedes usar `make run_all` para compilar y ejecutar las tres suites. Para probar solo los polígonos, ejecuta `make poligono_tests` y luego `./build/poligono_tests`. El comando `make clean` elimina los ejecutables de `build/`.

## Implementación

| Clase | Operaciones | Pruebas |
| --- | --- | --- |
| [Punto](include/punto.hpp) | Coordenadas en tres dimensiones | [Puntos](tests/punto_tests.cpp) |
| [Vector](include/vector.hpp) | Operaciones vectoriales y magnitud | [Vectores](tests/vector_tests.cpp) |
| [Poligono](include/poligono.hpp) | Área, perímetro y orientación | [Polígonos](tests/poligono_tests.cpp) |

Las clases usan plantillas para representar coordenadas de distintos tipos. El signo del área orientada permite determinar el sentido de recorrido de los vértices.
