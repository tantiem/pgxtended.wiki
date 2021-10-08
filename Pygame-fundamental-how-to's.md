# Drawing
All common practices to draw onto surfaces in pygame.
## Drawing basic shapes
Very straight forward, follow docs: [pygame.draw](https://www.pygame.org/docs/ref/draw.html)

## Blitting
#### Surfaces to use:
- [pygame.image.load -> Surface](https://www.pygame.org/docs/ref/image.html#pygame.image.load)
-- loads an image onto a surface object
- [pygame.Surface -> Surface](https://www.pygame.org/docs/ref/surface.html)
-- Makes just a surface. You can blit onto this surface, and then do multiple blitting for scaling and stuff!
#### Actual Blitting:
[pygame.Surface.blit(Surface,dest,flags=0,depth=0) -> Rect](https://www.pygame.org/docs/ref/surface.html#pygame.Surface.blit)
This will copy the Surface argument to the Surface calling it, optionally positioning on the Surface calling it with dest.
This is THE way of drawing. All other methods of drawing to screen utilize this.
