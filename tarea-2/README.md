# Cerradura convexa con Gift Wrapping y Graham Scan

Tareas 2 y 3 de **CC5502 · Geometría Computacional** — Arianne Peña

Ambos algoritmos reciben una nube de puntos y calculan el polígono convexo mínimo que los contiene. Comparten una interfaz que permite comparar sus resultados y medir sus tiempos de ejecución con distintas distribuciones de puntos.

| Gift Wrapping | Graham Scan |
| :---: | :---: |
| ![Construcción con Gift Wrapping](docs/gift.gif) | ![Construcción con Graham Scan](docs/graham.gif) |

[Enunciado](docs/enunciado.pdf) · [Gráficos](analysis/graficar.ipynb) · [Mediciones originales](analysis/resultados.csv)

## Compilar y probar

Desde el directorio `tarea-2/`, con GNU Make y un compilador compatible con C++17, ejecuta

```sh
make all
make test
```

Las pruebas cubren puntos, vectores y polígonos. También comparan las cerraduras obtenidas por ambos algoritmos, admitiendo cambios de vértice inicial y de sentido de recorrido.

## Visualizaciones opcionales

Instala SFML 2 y ejecuta uno de estos comandos en un entorno gráfico.

```sh
make run_visualizacion_gift
make run_visualizacion_graham
```

La primera ejecución copia los puntos de `examples/puntos.txt` si aún no hay datos en `build/`. Usa `make run_generar_puntos` para sustituir la copia por 30 puntos aleatorios.

## Experimentos

`make run_experimento` mide ambos algoritmos con los generadores aleatorio y mixto. El experimento procesa hasta diez millones de puntos por conjunto y puede tardar mucho. Cada ejecución sobrescribe `build/resultados.csv`.

Abre el cuaderno desde `analysis/` con Jupyter, pandas, Matplotlib y seaborn. Por defecto lee las mediciones originales. Para analizar una ejecución nueva, cambia la ruta de lectura a `../build/resultados.csv`.

**Guarda los resultados que quieras conservar antes de ejecutar `make clean`**, que elimina todo el directorio `build/`.

## Código

- `include/` contiene los tipos geométricos, las interfaces y los generadores.
- `src/` contiene los algoritmos y los programas de generación y medición.
- `tests/` reúne las cuatro suites de pruebas.
- `visualizations/` contiene las dos aplicaciones de SFML.

## Equipo docente

Profesora Nancy Hitschfeld-Kahler · Auxiliar Gustavo Medel · Ayudante Catalina Gajardo
