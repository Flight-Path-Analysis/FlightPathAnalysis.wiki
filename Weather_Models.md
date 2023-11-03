## Pressure + Temperature model

From the barometric formula:
$$\frac{dP}{P} = -\frac{g M}{RT(h)}dh$$

We get that:
$$P(h) = A exp\left(-\frac{g M}{R}\int_0^h\frac{1}{T(h')}dh'\right)$$

Let's define $I_T(h)$ as $I_T(h) = \int_0^h\frac{dh'}{T(h)}$ and the constant $k = \frac{g M}{R}$

So:
$$P(h) = A e^{-k\ I_T(h)}$$

We have information about $P(0)$ from the METAR variables, and since $I_h(0) = 0$, we can determine $A = P(0) = P_o$

We also have information about $T(h_s) = T_s$ where $h_s$ is the station's elevation.
So, for a given temperature model, say $T(h) = A + B h$, we first can found plug in the known values:

$T_s = A + B h_s \to A = T_s - B h_s$

$$T(h) = T_s + B (h - h_s)$$

A = T_s - B h_s

For this case, we know that:
$$I_T(h) = \frac{1}{T_s}\gamma\log\left(\frac{h}{\gamma - h_s} + 1\right)$$

Where $\gamma = \frac{T_s}{B}$

Thus

$$P(h) = P_o \left(\frac{h}{\gamma - h_s} + 1\right)^{-\frac{k\gamma}{T_s}}$$


By plugging in the known values of $P(h_s) = P_s$
$$P_s = P_o \left(\frac{1}{\frac{\gamma}{h_s} - 1} + 1\right)^{-\frac{k\gamma}{T_s}}$$



