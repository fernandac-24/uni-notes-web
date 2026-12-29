
_Aqui vai ficar tudo que eu acreditar ser relevante e não quero perder, ou me esquecer_.

1. Livro "The Nature Of Code"
Disponível gratuitamente nesse [link](https://natureofcode.com/). 
> [!tldr]- Book's Chapters
> *Chapter 0: Randomness
> *Chapter 1: Vectors
> *Chapter 2: Forces
> *Chapter 3: Oscillation
> *Chapter 4: Particle Systems
> *Chapter 5: Autonomous Agents
> *Chapter 6: Physics Libraries
> *Chapter 7: Cellular Automata
> *Chapter 8: Fractals
> *Chapter 9: Evolutionary Computing
> *Chapter 10: Neural Networks
> *Chapter 11: Neuroevolution

Peguei nesse vídeo do YouTube : [I Tried to Build an AI From Scratch](https://youtu.be/IoM5zUI8oFc?si=0kPEw0U8Ebv12qLU). 


## Como compactar pdfs no terminal
Usando o Ghostscript

```bash
 gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 \
  -dDownsampleColorImages=true -dColorImageResolution=96 \
  -dDownsampleGrayImages=true -dGrayImageResolution=96 \
  -dDownsampleMonoImages=true -dMonoImageResolution=150 \
  -dNOPAUSE -dQUIET -dBATCH \
  -sOutputFile=saida_2mb.pdf original.pdf
```

