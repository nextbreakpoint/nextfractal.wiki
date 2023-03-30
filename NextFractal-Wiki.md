Welcome to NextFractal Wiki! 

This Wiki provides the documentation about NextFractal. Any help is welcome to improve the documentation. 

# Overview

NextFractal is an application for exploring fractals, and other algorithmically generated images. Images are generated processing a script, and some other configurable parameters. NextFractal provides tools for rendering fractals, creating time-based and event-based animations, organising images, and exporting images and animations. There is a [video](https://www.youtube.com/channel/UCbchUKkILioc4ju9g7GNMBg) on YouTube which shows the main feature of the application. 

# Mandelbrot and Fractals

The Fractals discovered by [Benoit Mandelbrot](https://en.wikipedia.org/wiki/Benoit_Mandelbrot) and the homonymous Mandelbrot set are one of the scientific subjects which has inspired the creativity of many people since the diffusion of personal computers capable of advanced computer graphics.
NextFractal follows that tradition and provides tools for exploring the Mandelbrot set and its variants (the Julia and Fatou sets). Each fractal is generated from a script, which contains the instructions for computing the image. The instructions are written using a domain specific language for computing orbits and colors. The language is quite simple but powerful. We can define color palettes and orbit traps, we can use expressions to compute colors, we can use rules to create layers with variable opacity, and we can define time dependent values.
You don't need to learn the scripting language to enjoy the examples provided with NextFractal, but if you do, then it is a lot of fun creating your own fractals. We have created a simple tutorial which shows the various techniques for generating images. You only need to have basic computer programming skills and some math knowledge. The most advanced users can find the complete grammar specification.

# Note about Context-Free

ContextFree is a popular software for creating algorithmic art from scripts. The CFDG language describe an iterative process for drawing geometric shapes. NextFractal provides an implementation of a CFDG interpreter and rendering engine.
Please note that the CFDG interpreter and the rendering engine are still under development, they are incomplete, they have bugs, and they don't perform well for all scripts. The rendering engine doesn't support animations at the moment.
NextFractal is able to interpret CFDG scripts since version 2.0 and it supports the same grammar as ContextFree 3.0.10. You can find a comprehensive documentation about the CFDG language on [www.contextfreeart.org](https://www.contextfreeart.org).