# El canvas no se repinta: diagnóstico completo y arreglo

Este documento explica por qué, bajo Wine en Linux, el lienzo (canvas) de una
aplicación Qt con superficie GPU propia puede quedarse mostrando el estado de la
acción anterior —o directamente en negro al arrancar— y cómo este shim lo
resuelve. Está escrito para que otra IA o otra persona pueda reproducir el
diagnóstico sin repetir los caminos muertos.

Caso de referencia: Toon Boom Harmony 25 Premium (Qt 6.4.2, motor Vulkan
propio) bajo Wine 11.21 en Bazzite/Fedora con driver propietario NVIDIA. Otros
programas con la misma arquitectura (ventana hija con contexto GPU propio)
pueden presentar el mismo síntoma.

## 1. El síntoma, medido

- La acción **sí se aplica** al primer clic: el objeto queda seleccionado.
- Lo que falta es el **píxel**: la caja de selección, el cambio de visibilidad
  de una capa o el resultado de un comando aparecen recién con el **siguiente**
  evento (mover el mouse, hacer clic en otra parte, apretar Alt, cambiar de
  herramienta).
- Al abrir la aplicación, el canvas puede quedarse **negro** de forma
  indefinida: no es carga lenta, es un estado trabado que se destraba con
  cualquier evento real.
- Dibujar con la tableta sí se ve en vivo. La diferencia es que el trazo
  produce un flujo continuo de eventos; una selección produce uno solo.

## 2. Lo que NO es

Cada uno de estos se descartó con una medición, no por razonamiento:

| hipótesis | cómo se descartó |
|---|---|
| Copia de buffers entre GPUs (PRIME) | Con **todas** las salidas conectadas a la NVIDIA el defecto persiste. |
| El monitor o su escala | Mover la ventana al monitor de la GPU dedicada no cambia nada. |
| El compositor (KWin) | Bajo el driver Wayland de Wine el problema desaparece con la misma KWin. |
| Filtro de mouse del shim | Con el filtro desactivado y con el `wintab32` de Wine, igual. |
| El ejecutable o su parche de licencia | Comparado byte a byte contra el original: sólo cambian 29 bytes de licencia. |
| El prefix de Wine, las preferencias o la instalación | Instalación limpia en un `WINEPREFIX` nuevo reproduce el defecto. |
| Swapchain Vulkan / renderer | Forzar render por CPU o `UseEGL=N` no cambia nada; el canvas arranca negro igual. |
| Un mensaje Win32 concreto que "dispare" el pintado | Se instrumentó la cola: `WM_PAINT`, `WM_NCPAINT`, `WM_SYNCTIMER` no correlacionan. |

## 3. La causa

Wine 11.x, en `winex11.drv`, **difiere la presentación de una superficie** al
siguiente paso por el bucle de mensajes (`flush_window_surfaces` en idle,
`win32u/dce.c`). Para una ventana de nivel superior eso no se nota, porque el
bucle gira siempre. Para una **ventana hija con superficie GPU propia** —el
canvas— el frame recién pintado queda en cola y no llega al servidor gráfico
hasta que entra otro evento X. El resultado es exactamente el síntoma: se ve el
resultado de la acción *anterior*, y el primer frame tras cargar nunca se
entrega.

Con el driver Wayland nativo de Wine (`winewayland.drv`) ese camino no existe,
por eso ahí el canvas se dibuja solo.

## 4. El arreglo

Después de procesar la acción, invalidar el canvas para que Wine lo vuelva a
componer **ahora**:

```c
HWND cv = /* ventana hija, clase Qt642QWindowOwnDCIcon en Harmony */;
InvalidateRect(cv, NULL, FALSE);
UpdateWindow(cv);
```

Se dispara en tres momentos, y cada uno cubre un caso distinto:

1. **Al levantar la punta del lápiz** (hilo del lector evdev): cubre la tableta.
2. **Al soltar cualquier botón de mouse** (hook `WH_GETMESSAGE`): cubre clics
   reales y posteados.
3. **Una vez al arrancar** (con reintentos): mata el canvas negro.

La invalidación va en un hilo aparte con un retardo corto
(`WT_INVAL_MS`, por defecto 30 ms) porque el render ocurre después de que el
mensaje fue procesado; invalidar en el mismo instante no sirve.

### Cómo encontrar el canvas

El contexto WinTab se abre sobre una ventana auxiliar de Qt
(`Qt642TabletDummyWindow`), así que no se puede llegar al canvas subiendo por
`GetAncestor`. La búsqueda va en cascada:

1. `EnumChildWindows` desde `GetForegroundWindow()` buscando la clase del canvas.
2. Si falla, `EnumWindows` recorriendo las ventanas de nivel superior.

## 5. Verificación en cinco minutos

El error clásico es medir con la herramienta equivocada. Reglas que costaron
horas:

- **No uses `import -window`** para juzgar el canvas: sobre una ventana tapada
  devuelve los píxeles de la ventana que la tapa, y sobre una superficie GPU
  puede devolver el mapa viejo. Usa una captura de pantalla completa
  (`spectacle -b -n -f -o salida.png` en KDE) o recorta de ahí.
- **No uses `ffmpeg -f x11grab` del root**: en Xwayland el root no contiene el
  contenido de las ventanas.
- **Exige un control positivo en la misma corrida**: antes de medir, comprueba
  que el instrumento ve algo (por ejemplo, que al abrir un menú la captura
  cambie). Sin eso, un cero puede ser un fallo del banco.
- **No uses el error absoluto de píxeles como criterio de "apareció un
  cuadro"**: el repintado completo produce diferencias de cientos de miles de
  píxeles con el mismo contenido. Busca cambio estructural (marco con
  esquinas) mirando la imagen ampliada.
- **Ojo con las coordenadas**: mezclar coordenadas de cliente de ventana con
  coordenadas de pantalla manda los clics a otro sitio, y el resultado se lee
  como "la aplicación no responde".

Procedimiento mínimo:

1. Abre la aplicación y **no toques nada**. Captura. Si el canvas está negro,
   ya tienes el defecto.
2. Activa la herramienta de selección y haz **un** clic sobre un elemento.
   Captura 1,5 s después, sin ningún otro evento. Con el arreglo, la caja está
   ahí; sin el arreglo, no está.
3. Para el canvas negro: un clic en cualquier parte lo destraba en ~2 s (eso es
   lo que el hilo de arranque hace solo).

## 6. Variables de entorno

| variable | por defecto | qué hace |
|---|---|---|
| `WT_INVAL` | `1` | Interruptor general del arreglo. `0` lo desactiva (para comparar). |
| `WT_INVAL_MS` | `30` | Retardo entre la acción y la invalidación. Valores entre 0 y 90 dan el mismo resultado; 30 deja aire al bucle. |
| `WT_INVAL_BOOT` | `1` | Invalidación al arrancar (canvas negro). |
| `WT_CURSOR_POST` | `1` | Postea `WM_SETCURSOR` en hover para que Qt cambie la forma del cursor. **Nunca con la punta apoyada**: corta el trazo. |

## 7. Efectos secundarios que hay que evitar

- **No inyectes clics sintéticos** al canvas para "forzar" la selección. En
  Harmony deja el puntero muerto en algunas combinaciones y rompe el arrastre.
  El arreglo correcto no necesita inyectar nada: la aplicación ya recibió la
  acción, sólo faltaba el píxel.
- **No postees mensajes de mouse con la punta apoyada.** Harmony cambia la
  fuente del trazo según cuál fue el último evento; un `WM_MOUSEMOVE` en medio
  del trazo lo aborta (medido: 0 px de tinta con el ping activo, 209.811 sin
  él). El ping del cursor está limitado a hover por esa razón.
- **No muevas la ventana** como disparador (`SetWindowPos` ±1 px): funciona a
  mano pero es visible y no es fiable cuando no hay frame pendiente.

## 8. Lo que queda abierto

- Presión del lápiz: el shim la entrega tal cual viene del eje
  `ABS_PRESSURE`. Verificar con hardware real; un dispositivo sintético no
  reproduce el comportamiento del motor de trazo.
- Forma del cursor: la señal (`WM_SETCURSOR`) ya llega a la aplicación. El
  cursor del compositor no aparece en capturas, así que el efecto final sólo se
  comprueba a ojo.
- Menús y popups: no se recortaron en ninguna prueba bajo X11; el recorte
  observado pertenecía a la etapa `winewayland`, abandonada.
