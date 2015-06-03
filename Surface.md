# Surface

Surface is the wrapping component for all of your `react-art` components.

Depending on the [Mode](https://github.com/browniefed/react-art-docs/wiki/Modes) you are in will change the element that Surface renders.

If let unchanged `react-art` will render in `fast` mode. Fast mode determines the fastest way to render itself in the current browser. This is typically `canvas`.

If changed to `dom` mode then `react-art` will render Surface as an `svg` element.


### IE8
In IE8 everything will render as VML regardless of the mode that you set `react-art` to. That creates a `vml` tag as the wrapping surface element.