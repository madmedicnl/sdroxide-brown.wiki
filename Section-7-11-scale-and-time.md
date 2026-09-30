# 7.11 Scale and time

**Scale** — the Earth is 23 000 times smaller than its distance from the Sun, so
at true scale it is invisible whenever the Sun is in frame. `body` exaggerates
Earth and Moon radius (default 20×) and `moon orbit` stretches the
Earth–Moon distance. **Positions are never exaggerated** — only sizes — so the
orbits and the CME geometry stay physically truthful. Body scale is capped
against the moon-orbit scale, because past that point the enlarged Moon would
render inside the Earth. Every body also has a glow with a minimum on-screen
size, so nothing is ever invisible however you set these.

**Eclipses** — during a solar eclipse the Moon's shadow falls across the
globe: the penumbra as a broad dimming of the daylit side, the umbra as the
small patch of night it really is, and the cloud deck darkens under both. The
occlusion is computed at **true scale** — the real Moon, at its real distance,
against the real Sun — and painted geographically, so the shadow follows the
Earth's own `body` scale and ignores the Moon's exaggerations entirely: however
swollen the rendered Moon, the shadow crosses the countries the real eclipse
crosses, when it crosses them. The mirror case is drawn too: during a lunar
eclipse the Earth's shadow sweeps across the Moon, and inside the umbra the
Moon turns the dim copper every photograph of a total lunar eclipse shows —
sunlight bent through the ring of the Earth's atmosphere, not blackness. There
is no layer button for any of this, because when there is no eclipse there is
no shadow — which is almost always. The total solar eclipse of 12 August 2026
(Greenland, Iceland, northern Spain, greatest at 17:46 UTC) is the nearest
occasion for the one; the total lunar eclipse of 3 March 2026 (greatest at
11:33 UTC) was the most recent for the other.

**Time** — `NOW`, `−24h`, `−6h`, `+6h`, `+24h` scrub the whole scene, bodies and
all, forwards and backwards.

**Clock** — a UTC time readout sits in the top-left corner. Scrubbing the time 
with the `±6h`/`±24h` buttons turns it yellow and relabels it `SIM`, denoting  
that the time displayed is not the current real time.

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*
