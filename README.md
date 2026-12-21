# xeus-python on Python 3.15

A JupyterLite site whose Python kernel (xeus-python) runs CPython 3.15,
compiled to WebAssembly with threads, with numpy, scipy and matplotlib.

Experimental. The packages come from the emscripten-forge channel
`7x-experimental` (emscripten 7), flavor `pthreads`.

- `environment.yml`: the packages of the kernel.
- `content/python315.ipynb`: versions, threads, a scipy ODE and a numpy
  Mandelbrot set, plotted with matplotlib.
- `content/threads.ipynb`, `content/scipy_threads.ipynb`,
  `content/js_in_threads.ipynb`: the notebooks of
  [xeus-python-threads-demo](https://github.com/DerThorsten/xeus-python-threads-demo).
- `isolate.py`: threads need a cross-origin isolated page; GitHub Pages cannot
  send the headers for that, so a service worker
  ([coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker)) adds them.

Build and look at it locally:

    pixi run build
    pixi run serve
