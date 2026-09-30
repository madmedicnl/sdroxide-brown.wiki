# 7. Solar system 3D view

The **☀ 3D** button in the Display module opens the solar system in three
dimensions — the Sun, the Earth and the Moon, the other seven planets and
eighteen of their moons — with live solar imagery, sunspot regions and
coronal-mass-ejection trajectories. This enables operators to see if anything is
on its way here, and when it will arrive.

In the native app this is a second window. In the [web client](Section-9-web-operation#9-web-operation) it
is a second browser tab, with the same controls, the same layers and the same
QSO visualisation; there, the data below is fetched by the server and relayed to
your browser rather than fetched by the browser itself. Several people may watch
the map at once — it controls nothing, so it does not take the single control
connection — but they share one feed, so changing the SDO channel changes it for
everyone watching.

**The window itself.** There is **one** 3D window, and it belongs to the program
rather than to a radio tab. Switching to another radio leaves it up; opening the
3D on another radio moves it there and closes the previous one, so a session
cannot accumulate them. Where you leave it — its size, and its position where
the platform reports one — is remembered in this screen's settings and put back
when it is opened again, fitted so it never comes up off the screen. On
**Wayland** a client is not told where its windows are, so only the size is
restored and the compositor chooses the place; on a **tiling** compositor the
same applies, and the window keeps the tile you gave it precisely because a tab
switch never closes and reopens it.

> **If the browser crashes.** This view is the app's heaviest graphics
> consumer — a depth buffer, multisampling and a few dozen draws a frame — and
> browser WebGPU implementations vary in how well they take it. Firefox on Linux
> has been seen to abort the whole browser process with this page open. Adding
> `&gfx=webgl` to the URL pins the page to WebGL2, which draws the same scene and
> only gives up multisampling and a little depth precision:
> `http://<host>:4950/?view=solar&gfx=webgl`. `&gfx=webgpu` forces the other way.
> Without either, the browser's own preference is used.

![The solar disk in AIA 171, with sunspot regions, a flare marker and the CME arrival banner](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/3d-sun.jpg)

The Earth carries a higher-resolution version of the same Natural Earth data as
the FT8 world map — coastlines, international borders and rivers — lit by the
real Sun with a soft terminator. Your QTH is the green ring and the yellow dot is the
point the Sun is directly overhead; both appear once you zoom in far enough for
a point on the surface to mean anything.

On the night side the **cities light up**, from Natural Earth's built-up urban
areas: the Ruhr is a sprawl, the Nile is a thread through the desert and the
Sahara around it is empty, which is what the photographs from orbit show. It is
the one place on this globe where the map stops being a line drawing, and it can
afford to be because it is not invented.

The coastlines and borders keep a **faint glow of their own on the night side**,
fading in across the terminator the way city lights do. It is deliberately
subtle — the terminator is still the most obvious thing on the globe — but it
means the dark hemisphere stays a map rather than a slab, which matters because
almost everything worth looking at happens there: the far end of a grey-line
QSO, the auroral oval, a satellite footprint crossing at 3 a.m.

![The Earth with the FT8 coastlines, the QTH ring and the sub-solar point](https://raw.githubusercontent.com/madmedicnl/sdroxide-brown/main/docs/images/3d-earth.jpg)

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*
