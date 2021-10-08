# Drawing
All common practices to draw onto surfaces in pygame.
## Drawing basic shapes
Very straight forward, follow docs: [pygame.draw](https://www.pygame.org/docs/ref/draw.html)

## Blitting
#### Surfaces to use:
- [pygame.image.load -> Surface](https://www.pygame.org/docs/ref/image.html#pygame.image.load)
- [pygame.Surface -> Surface](https://www.pygame.org/docs/ref/surface.html)
#### Actual Blitting:
[pygame.Surface.blit(Surface,dest,flags=0,depth=0) -> Rect](https://www.pygame.org/docs/ref/surface.html#pygame.Surface.blit)
This will copy the Surface argument to the Surface calling it, optionally positioning on the Surface calling it with dest.