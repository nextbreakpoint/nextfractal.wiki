NextFractal is currently able to interpret two scripting languages: Mandelbrot and CFDG. Mandelbrot is a domain specific language for creating images of the Mandelbrot’s set (and its variants, such as Julia and Fatou sets). CFDG which is a context-free grammar for creating images by an iterative process.

This is the documentation for the Mandelbrot language

Each script begins with a fractal block which contains two mandatory blocks, orbit and color. The orbit block defines the algorithm to be used for computing the orbit for each point of the complex plane, or pixel of the screen if you prefer. The color block defines the algorithm to be used for computing the color of the point or pixel. Each one of those blocks have its own isolated variables scope, but we can export variables from orbit's scope to color's scope. Typically we export the right amount of variables required to compute the color (to limit the amount of memory required to process the image).

    fractal {
      orbit [...] [...] {
        ...
      }

      color [...] {
        ...
      }
    }

TBC
