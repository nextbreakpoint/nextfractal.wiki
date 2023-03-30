Welcome to NextFractal's Wiki! The Wiki provides the documentation about NextFractal. 

Any help to improve the documentation is welcome. 

# Overview

NextFractal is an application for creating fractals, and other algorithmically generated images. Images are generated from a script and some parameters. NextFractal provides tools for rendering fractals, creating time-based and event-based animations, organising images, and exporting images and animations. 

# Requirements

NextFractal is free software, available for Mac, Windows, and Linux. Download the latest release from [GitHub](https://github.com/nextbreakpoint/nextfractal). No installation is required, just download the distribution, decompress the archive, and run the application to discover the beauty of the Mandelbrot Set and similar fractals.
NextFractal has been tested on OS X (10.14 or later), Windows (7 or later), Linux/Debian (9 or later) and Linux/Fedora (28 or later). We recommend a machine with at least 4-cores CPU and 4Gb RAM.

# Instructions

NextFractal's user interface is very easy to use. Watch the video about NextFractal 2.0 on our YouTube [channel](https://www.youtube.com/channel/UCbchUKkILioc4ju9g7GNMBg) the see a demonstration. 

NextFractal supports few keystroke commands. Those commands are:

| Key | Action |
|-----|--------|
| 1 | Change zoom speed to 1 |
| 2 | Change zoom speed to 2 |
| 3 | Change zoom speed to 3 |
| 4 | Change zoom speed to 4 |
| 5 | Change zoom speed to 5 |
| T | Show or hide traps |
| O | Show or hide orbit |
| P | Show or hide preview |

# Mandelbrot and Fractals

The Fractals discovered by [Benoit Mandelbrot](https://en.wikipedia.org/wiki/Benoit_Mandelbrot) and the homonymous Mandelbrot set are one of the scientific subjects which has inspired the creativity of many people since the diffusion of personal computers capable of advanced computer graphics.
NextFractal follows that tradition and provides tools for exploring the Mandelbrot set and its variants (the Julia and Fatou sets). Each fractal is generated from a script, which contains the instructions for computing the image. The instructions are written using a domain specific language for computing orbits and colors. The language is quite simple but powerful. We can define color palettes and orbit traps, we can use expressions to compute colors, we can use rules to create layers with variable opacity, and we can define time dependent values.
You don't need to learn the scripting language to enjoy the examples provided with NextFractal, but if you do, then it is a lot of fun creating your own fractals. We have created a simple tutorial which shows the various techniques for generating images. You only need to have basic computer programming skills and some math knowledge. The most advanced users can find the [complete grammar specification](https://raw.githubusercontent.com/nextbreakpoint/nextfractal/master/com.nextbreakpoint.nextfractal.mandelbrot/src/main/java/com/nextbreakpoint/nextfractal/mandelbrot/dsl/grammar/Mandelbrot.g4) in the repository.

Get started reading the documentation of [scripting language](https://github.com/nextbreakpoint/nextfractal/wiki/Scripting-language) and the [examples](https://github.com/nextbreakpoint/nextfractal/wiki/Examples).

# Compatibility with Context-Free 

ContextFree is a popular software for creating algorithmic art from scripts. The CFDG language describe an iterative process for drawing geometric shapes. NextFractal provides an implementation of a CFDG interpreter and rendering engine.
Please note that the CFDG interpreter and the rendering engine are still under development, they are incomplete, they have bugs, and they don't perform well for all scripts. Also, the rendering engine doesn't support animations at the moment.
NextFractal is able to interpret CFDG scripts since version 2.0 and it should support the [same grammar](https://raw.githubusercontent.com/nextbreakpoint/nextfractal/master/com.nextbreakpoint.nextfractal.contextfree/src/main/java/com/nextbreakpoint/nextfractal/contextfree/dsl/grammar/CFDG.g4) as ContextFree 3.0.10. You can find a comprehensive documentation about the CFDG language on [www.contextfreeart.org](https://www.contextfreeart.org).