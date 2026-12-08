# pixdecor
![pixdecor](https://github.com/soreau/pixdecor/assets/1450125/af891554-8eeb-4769-b571-fa587afd8350)

A highly configurable decorator plugin for wayfire, pixdecor features antialiased rounded corners with shadows and optional animated effects.

## Installing

Set `--prefix` to the same as the wayfire installation.

```
$ meson setup build --prefix=/usr
$ ninja -C build
# ninja -C build install
```

Restart wayfire.

## Running

Disable other decorator plugins and enable pixdecor plugin in core section of `wayfire.ini`.

## Shared fullscreen shader

Enable **Shared Fullscreen Shader** to compute a procedural material once per
output frame and reuse it across decorations. The default is off. Each window
receives a uniformly scaled centre crop using a GPU framebuffer copy; corners
and shadows still use the existing per-window overlay. Smoke and Ink keep their
independent interactive simulations. Sharing changes the material's scale and
can help with many windows, but a fullscreen source may cost more for a few
small decorations. This does not share window textures or change client content.
