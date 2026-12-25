# ZyEdit — hallazgos

> **Qué es este documento.** El registro de lo que ZyEdit descubre sobre **el lenguaje**, no
> sobre el editor. Es el artefacto primario del proyecto (`zymbol-design/LDV.md` § 3, punto 6).
>
> **Forma.** La canónica de `LDV.md` § 5.2: secciones `BUG` / `GAP` / `ERROR` / `IDEA`, tabla
> resumen arriba e identificadores con ámbito de proyecto desde la primera entrada. El ámbito es
> `ZYE`. Como en GoL, la numeración es **una sola secuencia para todos los tipos**, así que
> `ZYE-005` nombra un único hallazgo sea cual sea su tipo.
>
> **Un tipo más: `DIS`, hallazgo de diseño.** Lo propuso el autor el 2026-10-20 para los
> hallazgos que aparecen **al diseñar la aplicación, antes de escribirla**. Salen de sondear el
> lenguaje con un programa mínimo que pregunta lo que la aplicación va a necesitar. No es el
> método LDV en sentido estricto: allí el hallazgo sale de escribir la aplicación como si el
> lenguaje lo permitiera (`LDV.md` § 4, «RED»). Pero se tratan igual en todo lo demás:
> - llevan un programa que los reproduce;
> - se cierran con un cambio del lenguaje o con un rechazo razonado;
> - no se dan por cerrados hasta que un caso mínimo vive en `zyquality/` o en ZyDDT (punto 7
>   del decálogo).
>
> Se separan para que nadie lea un `DIS` como algo que la aplicación encontró escribiéndose.
>
> **Decisión (2026-10-26):** los hallazgos se atienden en la **v0.0.12**; ZyEdit sigue
> escribiéndose con apaños declarados.
>
> **Estado del ciclo (2026-10-27).** Abierto el 2026-10-20, antes de la primera línea del
> editor, con cinco hallazgos de diseño. Escribir las etapas 1 y 2 (2026-10-26 y 27) trajo
> nueve más, y usarlo uno (el 015). Son **quince, todos abiertos y para la v0.0.12**; el 008 está retirado como
> incapacidad y sigue abierto como error sin guía. Ninguno bloquea ya una etapa: donde el
> lenguaje no llega, ZyEdit usa un apaño declarado en la ficha (teclas Ctrl provisionales para
> 001 y 002, caret dibujado para 004, sondeo para 012…).
>
> **Al día (2026-11-23).** Nueve de los quince están corregidos: el 013 (2026-10-30, v0.0.11),
> el 015 (2026-11-22, v0.0.12, el fotograma), el 001, el 002 y el 003 (2026-11-22, v0.0.12, las
> teclas: D-13, D-14 y D-15), el 004 (2026-11-23, el cursor: D-16), el 012 (2026-11-23, el
> redimensionado: D-17), el 010 (2026-11-23, mayúsculas: D-18) y el 007 (2026-11-23, grafemas:
> D-19). Quedan **cinco abiertos** y el 008 a medias, todos para la v0.0.12.
> **Al día (2026-12-07).** El 006 se corrigió en dos tiempos: el lenguaje el 2026-11-24 (D-22,
> los bytes de un fichero) y ZyEdit el 2026-12-07, que abre como Latin-1 lo que no es UTF-8 (D-29,
> `tx::from_utf8`). Quedan **cuatro abiertos** — 005, 009, 011 y 014 — y el 008 a medias.
>
> **2026-12-07, más tarde.** Se corrigen el 009 (D-31: `..` se agrupa más flojo que la
> aritmética), el 011 y el 014. Queda **uno abierto**, el 005, y el 008 a medias.
>
> **2026-12-08.** ZyEdit deja los apaños de los hallazgos ya corregidos: rangos sin paréntesis
> (009), `tx::fold` (010), `<<| k` con `⤢` (012), `tx::graphemes` (007), el cursor del terminal
> (004) y las teclas con nombre y modificador (001, 002 y el punto 1 del 003). Cada ficha lo
> dice en su bloque «Hecho en la aplicación». Sigue el de 005: las comprobaciones de
> `hypotheses/` y `tests/pty/` son Python.
> La tabla de abajo es el estado vivo; la frase anterior es la de su fecha.
>
> **La evidencia vive en [`hypotheses/`](hypotheses/)**: un programa por pregunta, una
> comprobación que da un veredicto por hallazgo (`HOLDS` o `FIXED`) y la respuesta guardada en
> `evidence/<fecha>.txt` con el binario y el commit. Después del arreglo, la misma comprobación
> confirma que está corregido. Luego la pregunta pasa a `zyquality/tui/`, a `zyquality/cost/` o
> a ZyDDT, y solo entonces se cierra el hallazgo. `hypotheses/README.md` describe ese ciclo.

---

## Resumen

| ID | Tipo | Módulo | Contexto | Estado |
|----|------|--------|----------|--------|
| [DIS-ZYE-001](#dis-zye-001) | DIS | entrada de teclado (los 2 motores con terminal) | Inicio, Fin, RePág, AvPág, Supr, F1–F12 y Shift+Tab llegan **todas como `0d0`**, el mismo valor con el que `<<\|?` dice «no hay tecla» | **corregido** · 2026-11-22, v0.0.12: glifos (D-13) |
| [DIS-ZYE-002](#dis-zye-002) | DIS | entrada de teclado | un modificador sobre una tecla que no es letra **se pierde**: Shift+→ y Ctrl+→ llegan como → | **corregido** · 2026-11-22, v0.0.12: `<<\| k, m` (D-14) |
| [DIS-ZYE-003](#dis-zye-003) | DIS | entrada de teclado | tres combinaciones llegan **disfrazadas de una tecla imprimible**: Ctrl+/ como `7`, Ctrl+Espacio como espacio, Alt+x como `x` | **corregido** · 2026-11-22, v0.0.12: `<<\| k, m` (D-14); el resto (Ctrl+/ es `7` en un terminal) lo impone el terminal (D-33, 2026-12-08) |
| [DIS-ZYE-004](#dis-zye-004) | DIS | `>>\|` | ~~dentro de `>>\|` el cursor del terminal está **oculto**, y nada en el lenguaje lo muestra ni lo coloca~~ | **corregido** · 2026-11-23, v0.0.12 (D-16) |
| [DIS-ZYE-005](#dis-zye-005) | DIS | procesos / el lenguaje | las comprobaciones de las hipótesis **no se pueden escribir en Zymbol**: ningún programa puede arrancar otro en un terminal, mandarle teclas y leer lo que dibuja | **decidido** · 2026-12-08 (D-32): `std/proc`, según `zymbol-design/PROCESSES.md`. Fase 1 (tuberías) hecha en v0.0.13, 2026-12-25; **falta la fase 2, el terminal** |
| [GAP-ZYE-006](#gap-zye-006) | GAP | `std/io` | ~~un fichero que no es UTF-8 válido **no se puede abrir**: `io::read` devuelve `##IO(stream did not contain valid UTF-8)` y no hay lectura de bytes~~ | **corregido** · 2026-11-24, v0.0.12 (D-22); el resto, en ZyEdit, el 2026-12-07 (D-29) |
| [GAP-ZYE-007](#gap-zye-007) | GAP | cadenas / `std/term` | ~~el lenguaje no segmenta en **clústeres de grafemas**: un `Char` es un punto de código, y el editor tiene que aproximar el clúster a mano con `t::width(c) == 0`~~ | **corregido** · 2026-11-23, v0.0.12 (D-19) |
| [GAP-ZYE-008](#gap-zye-008) | GAP | texto → número | ~~no hay forma de leer `"42"` como Int~~ — `#\|texto\|` lo hace; lo que falla es que `###"42"` y `##."42"` no dicen que existe | **retirado como incapacidad** · el error sin guía, **corregido** el 2026-12-08, v0.0.12 (D-34) |
| [BUG-ZYE-009](#bug-zye-009) | BUG | parser | ~~`lines$-[r1 + 1..r2]` y `@ i:r1 + 1..r2 - 1` falla en los dos motores de Rust con *«ranges can only be used in for-each loops»*: el `..` toma por la izquierda sólo el último operando; zyjs lo acepta~~ | **corregido** · 2026-12-07, v0.0.12 (D-31) |
| [GAP-ZYE-010](#gap-zye-010) | GAP | cadenas | ~~no se encuentra conversión de mayúsculas a minúsculas (ni al revés): buscar sin distinguirlas exige una tabla propia, y sólo ASCII~~ | **corregido** · 2026-11-23, v0.0.12 (D-18) |
| [BUG-ZYE-011](#bug-zye-011) | BUG | `zymbol-vm` | ~~tras `(a, k) = v[1]` y `v[1]$~ otra`, la VM copia entero el array `a` en la primera edición; el tree-walker no copia nada~~ | **corregido** · 2026-12-07, v0.0.12; destapó una divergencia de salida, corregida con él |
| [GAP-ZYE-012](#gap-zye-012) | GAP | `<<\|` / terminal | ~~un programa bloqueado en `<<\|` no se entera de que la ventana cambió de tamaño: no sale ningún valor ni señal hasta la tecla siguiente~~ | **corregido** · 2026-11-23, v0.0.12 (D-17) |
| [BUG-ZYE-013](#bug-zye-013) | BUG | `zyjs` (lexer) | dentro de una cadena, `"\r"` se lee como la letra `r`; los dos motores de Rust, y el propio zyjs en un literal de carácter `'\r'`, dan el retorno de carro | **corregido** · 2026-10-30, v0.0.11 |
| [BUG-ZYE-014](#bug-zye-014) | BUG | colecciones (los 2 motores de Rust) | ~~insertar en una posición (`a$+[i] v`) y quitar un rango (`a$-[i..j]`) **cuestan el array entero** aunque tenga un solo dueño: el tree-walker copia sus n valores y la VM reserva n huecos; `a$-[i]` y `a[i]$~ v` cuestan uno~~ | **corregido** · 2026-12-07, v0.0.12, en los cuatro motores |
| [GAP-ZYE-015](#gap-zye-015) | GAP | `>>\|` / salida | no hay **fotograma**: cada `>>~` llega al terminal por separado y ningún programa puede enseñar una pantalla entera de una vez, así que un repintado se ve mientras se dibuja (desde el 2026-10-27, una escritura por `>>~` y no cuatro) | **corregido** · 2026-11-22, v0.0.12: la 2 (D-09) |

---

## Las hipótesis

Las comprobaciones viven en [`hypotheses/`](hypotheses/), una carpeta por pregunta:

| carpeta | hallazgos | qué pregunta |
|---|---|---|
| [`hypotheses/keys/`](hypotheses/keys/) | 001, 002, 003 | qué devuelve `<<\|` para cada tecla que necesita un editor con atajos de GUI |
| [`hypotheses/cursor/`](hypotheses/cursor/) | 004 | si dentro de `>>\|` se llega a mostrar el cursor del terminal |
| [`hypotheses/replaced_tuple/`](hypotheses/replaced_tuple/) | 011 | cuánto copia cada motor al editar lo que había en una tupla cuyo hueco se reemplazó |
| [`hypotheses/resize/`](hypotheses/resize/) | 012 | si un programa que espera en `<<\|` se entera de que la ventana cambió de tamaño |
| [`hypotheses/string_cr/`](hypotheses/string_cr/) | 013 | qué hace cada motor con `"\r"` dentro de una cadena |
| [`hypotheses/mid_array/`](hypotheses/mid_array/) | 014 | cuánto cuesta una edición en medio de un array de 10 000 elementos |
| [`hypotheses/frame/`](hypotheses/frame/) | 015 | en cuántas escrituras llega al terminal un fotograma dibujado con `>>!` y `>>~` |

Las cuatro de terminal (`keys`, `cursor`, `resize`, `frame`) arrancan el programa por un **pty de verdad**
en los dos motores, les mandan los bytes que manda xterm (que son los que manda casi cualquier
emulador) y dan un veredicto por hallazgo. Fallan si los motores no coinciden antes de dar
ninguno. No se pueden hacer con `zymbol run --keys`: el guion entrega al programa teclas ya
decodificadas, y lo que se pregunta es justamente la decodificación. Que sean Python es
DIS-ZYE-005. Las dos de coste (`replaced_tuple`, `mid_array`) miden con `--count`, que es exacto,
y llevan programas de control que deben seguir costando lo mismo. `string_cr` compara la salida
de los tres motores.

```bash
bash hypotheses/run.sh                      # todas; sale con 1 mientras alguna siga en pie
python3 hypotheses/keys/check.py --table    # y el valor de cada tecla
```

Medido el 2026-10-20 con el binario de release de `interpreter` en `9666867` (rama `v0.0.11`),
y guardado en `hypotheses/*/evidence/2026-10-20.txt`. **Los dos motores dan la misma
respuesta**, como era de esperar: los dos traducen la tecla con una función `map_key_code` que
debe coincidir. Están en `crates/zymbol-host/src/lib.rs` (VM) y
`crates/zymbol-interpreter/src/io.rs` (tree-walker).

| tecla | bytes enviados | `<<\|` devuelve | |
|---|---|---|---|
| Ctrl+Z | `1a` | 26 | correcto |
| Ctrl+S | `13` | 19 | correcto |
| Ctrl+C | `03` | 3 | correcto: en modo raw no hay SIGINT |
| Ctrl+Q | `11` | 17 | correcto: en modo raw no hay XON/XOFF |
| Ctrl+V | `16` | 22 | correcto |
| Ctrl+H | `08` | 8 | correcto, y distinto del retroceso (127) |
| Ctrl+I | `09` | 9 | es el tabulador: el terminal manda el mismo byte (ver abajo) |
| Inicio | `1b 5b 48` | **0** | DIS-ZYE-001 |
| Fin | `1b 5b 46` | **0** | DIS-ZYE-001 |
| Supr | `1b 5b 33 7e` | **0** | DIS-ZYE-001 |
| RePág | `1b 5b 35 7e` | **0** | DIS-ZYE-001 |
| AvPág | `1b 5b 36 7e` | **0** | DIS-ZYE-001 |
| F1 | `1b 4f 50` | **0** | DIS-ZYE-001 |
| Shift+Tab | `1b 5b 5a` | **0** | DIS-ZYE-001 |
| Shift+→ | `1b 5b 31 3b 32 43` | **8594** (→) | DIS-ZYE-002 |
| Ctrl+→ | `1b 5b 31 3b 35 43` | **8594** (→) | DIS-ZYE-002 |
| Ctrl+/ | `1f` | **55** (`7`) | DIS-ZYE-003 |
| Ctrl+Espacio | `00` | **32** (espacio) | DIS-ZYE-003 |
| Alt+x | `1b 78` | **120** (`x`) | DIS-ZYE-003 |

Las siete primeras filas también se comprueban, y en sentido contrario: si un arreglo las
rompiera, `keys/check.py` sale con 4 («regresión») aunque los tres hallazgos estén corregidos.

**Lo que el autor temía no ocurre.** Ctrl+Z, Ctrl+S y el resto de Ctrl+letra llegan bien desde
la v0.0.9, cuando se corrigió BUG-ZYB-006 (`ZyBank/HALLAZGOS.md`). Ese arreglo enseñó a
`map_key_code` el modificador Control **sobre una letra** y nada más. Los tres primeros
hallazgos son el resto de aquella misma función.

---

## DIS-ZYE-001

**Inicio, Fin, RePág, AvPág, Supr, F1–F12 y Shift+Tab llegan todas como `0d0`.**

`map_key_code` termina en `_ => '\0'`. Cualquier tecla que no sea una letra, una flecha, Enter,
Esc, Tab o retroceso cae ahí. Se pierde información de dos maneras:

1. **Siete teclas, un valor.** Un programa no puede distinguir Inicio de Supr, ni RePág de F1.
2. **Ese valor ya significa otra cosa.** `GUIDE.md` § 3b dice que `<<|?` devuelve `'\0'` cuando
   no hay ninguna tecla pendiente. En un bucle que sondea con `<<|?`, pulsar Supr es
   indistinguible de no pulsar nada.

Para ZyEdit esto deja fuera de la etapa 1 cuatro cosas que cualquier editor tiene: borrar hacia
delante, ir al principio y al final de la línea, y avanzar y retroceder una pantalla. Para un
editor «con los atajos de una GUI», que es lo que el autor pidió, son las teclas más usadas
después de las flechas.

**`--keys` tiene el mismo hueco.** Su guion admite `UP`, `DOWN`, `LEFT`, `RIGHT`, `ENTER`, `ESC`,
`TAB`, `BACKSPACE`, `SPACE` y `CTRL+letra`. Un arreglo que solo tocase `<<|` dejaría las teclas
nuevas sin forma de probarse en la puerta. Los dos tienen que cambiar juntos.

**Lo que ZyEdit hace mientras tanto** (2026-10-26), y cuenta como rojo (decálogo, punto 4):
teclas Ctrl propias. Ctrl+D borra hacia delante, Ctrl+U y Ctrl+E van al principio y al final
de la línea, y Ctrl+P y Ctrl+L suben y bajan una pantalla. Son cinco letras que un editor de GUI
usa para otra cosa, y por eso lo que se usa poco vive detrás de Ctrl+G (`README.md`, «The keys
that stand in until v0.0.12»).

**Lo esperable** sería que cada una de estas teclas llegase con un valor propio, distinto de
`0d0`. Cómo se escribe ese valor lo decide el autor. Las flechas ya llegan como glifos
(`↑ ↓ ← →`), y ese es el precedente más cercano dentro del propio lenguaje.

**CORREGIDO (2026-11-22, v0.0.12): glifos, como las flechas (D-13).** En los cuatro motores y en
`--keys`: Inicio `⇱`, Fin `⇲`, RePág `⇞`, AvPág `⇟`, Supr `⌦`, Shift+Tab `⇤` (con `m = 1`),
F1–F12 `①`–`⑫`. El guion de `--keys` gana `HOME`, `END`, `PGUP`, `PGDN`, `DEL`, `BACKTAB` y
`F1`…`F12`. La regla vive una sola vez para Rust, en `zymbol_common::keys`, y la usan el
tree-walker, la VM y el guion. Antes, `map_key_code` estaba copiado en los dos motores. Para el
navegador, la regla gemela está en `web/src/zymbol/keys.js`. Una tecla sin nombre en el
lenguaje (Insert, una tecla multimedia) sigue llegando como `'\0'`.

**Su «después»:** `hypotheses/keys/check.py` da `FIXED` en los tres, con los dos motores de
Rust de acuerdo (`evidence/2026-11-22.txt`). Desde esa fecha el programa lee `<<| t, m` y cada
tecla se juzga por el par (código, m). Antes no había forma de leer el modificador, y D-14 es
la que la dio. La pregunta vive ahora también en `zyquality/tui/keys_mods.zy`, con golden, y el
guion de `--keys` en `zyquality/corpus/output/teclas_modificadores.zy`. Los dos motores del
navegador quedan atados a ese mismo golden por `web/tests/test_keys.mjs`, dentro de la puerta.

**Lo que queda:** ZyEdit todavía usa sus teclas Ctrl provisionales (Ctrl+D, Ctrl+U, Ctrl+E,
Ctrl+P, Ctrl+L). Cambiarlas por Supr, Inicio, Fin, RePág y AvPág es trabajo de la aplicación,
no del lenguaje.

**Hecho en la aplicación (2026-12-08):** las cinco teclas provisionales se borraron y sus letras
quedan libres. Supr (`⌦`), Inicio (`⇱`), Fin (`⇲`), RePág (`⇞`) y AvPág (`⇟`) hacen su trabajo, y
con Ctrl, Inicio y Fin van al principio y al final del texto. F3 busca la siguiente coincidencia.
Una tecla con glifo que el editor no usa (`①`–`⑫`, `⇤`) ya no se escribe en el texto ni en las
preguntas: antes, F1 escribía `①`. `tests/screen/keys` lo recorre todo bajo `--keys` en los dos
motores de Rust, y los guiones que usaban las provisionales (`edit`, `tabs`, `crlf`, `indent`,
`select`) dan el mismo golden con las teclas de verdad.

---

## DIS-ZYE-002

**Un modificador sobre una tecla que no es letra se pierde: Shift+→ y Ctrl+→ llegan como →.**

`map_key_code` solo mira los modificadores cuando la tecla es una letra con Control. En el
resto los descarta. Shift+→ llega como →, y lo mismo Ctrl+→ y, por la misma rama, Alt+→,
Shift+↑ y cualquier otra combinación con flecha.

Esto es peor que no llegar. Un editor tipo GUI selecciona con Shift+flecha y salta por palabras
con Ctrl+flecha. En ZyEdit, hoy, Shift+→ **movería el cursor sin seleccionar nada**: el usuario
pide una cosa y obtiene otra, sin aviso. Es la misma clase que BUG-ZYB-006: la tecla llega
disfrazada de otra.

La selección es el corazón de la etapa 2 (copiar, cortar, pegar), así que este hallazgo la
habría bloqueado entera.

**Lo que ZyEdit hace mientras tanto** (2026-10-27, rojo): Ctrl+B empieza y termina una
selección, y mientras está activa las flechas la extienden, en lugar de Shift+flecha. Mover el
cursor por palabras y buscar hacia atrás no tienen tecla, y esperan a Ctrl+flecha.

**Lo esperable** sería poder preguntar por el modificador. Un carácter por tecla no basta para
eso: las flechas son cuatro, los modificadores tres, y sus combinaciones no caben en una tabla
de glifos razonable. La forma de la respuesta, incluido si `<<|` debe devolver algo más que un
carácter, es una decisión de diseño del autor.

**CORREGIDO (2026-11-22, v0.0.12): una segunda variable, `<<| k, m` (D-14).** También `<<|? k, m`.
`m` es un Int: Shift = 1, Alt = 2, Ctrl = 4, sumados. Shift+→ llega como `→` con `m = 1`, y Ctrl+→
como `→` con `m = 4`. `<<| k` no cambia. Shift no se informa sobre texto (D-15): una `'A'` llega con
`m = 0`, con Bloq Mayús o sin él, porque el carácter ya lo dice, y Ctrl+Alt sobre un carácter
imprimible es AltGr, también con `m = 0`. La VM lo ejecuta con una instrucción nueva,
`ReadKeyMods`, puesta delante de `Halt` para no renumerar ninguna otra. El guion de `--keys`
gana los prefijos `SHIFT+`, `ALT+` y `CTRL+`, en cualquier orden y sobre cualquier tecla.

**Su «después»:** `hypotheses/keys/check.py` da `FIXED` en los tres, con los dos motores de
Rust de acuerdo (`evidence/2026-11-22.txt`). Desde esa fecha el programa lee `<<| t, m` y cada
tecla se juzga por el par (código, m). Antes no había forma de leer el modificador, y D-14 es
la que la dio. La pregunta vive ahora también en `zyquality/tui/keys_mods.zy`, con golden, y el
guion de `--keys` en `zyquality/corpus/output/teclas_modificadores.zy`. Los dos motores del
navegador quedan atados a ese mismo golden por `web/tests/test_keys.mjs`, dentro de la puerta.

**Lo que queda:** ZyEdit todavía selecciona con Ctrl+B y no salta por palabras. Pasar a
Shift+flecha y Ctrl+flecha es trabajo de la aplicación.

**Hecho en la aplicación (2026-12-08):** Ctrl+B se borró. Shift con cualquier movimiento (flechas,
Inicio, Fin, RePág, AvPág) extiende la selección desde donde estaba el cursor, y un movimiento sin
Shift la quita. Ctrl+←/→ salta por palabras (`b::word_left`, `b::word_right`): una palabra es lo
que no es espacio ni puntuación, así que vale en cualquier escritura, y la puntuación seguida es
una parada propia. Shift+F3 busca hacia atrás (`b::find_prev`) desde el principio de la
selección. `tests/buffer.zy` prueba las tres funciones en los tres motores, también sobre griego,
y `tests/pty/check.py` selecciona con el Shift+→ que manda xterm (`ESC [1;2C`).

---

## DIS-ZYE-003

**Tres combinaciones llegan disfrazadas de una tecla imprimible.**

| combinación | el terminal manda | crossterm la entrega como | `<<\|` devuelve |
|---|---|---|---|
| Ctrl+/ | `1f` | `Char('7')` + Control | `7` |
| Ctrl+Espacio | `00` | `Char(' ')` + Control | espacio |
| Alt+x | `1b 78` | `Char('x')` + Alt | `x` |

En los tres casos `map_key_code` ve un `Char` cuyo modificador no es «Control sobre una letra»,
lo descarta y devuelve el carácter. Para un editor eso significa **escribir texto**:
- Ctrl+/, el atajo de comentar una línea en VS Code, insertaría un `7`;
- Ctrl+Espacio, el de pedir sugerencias (que importará en la etapa 4), insertaría un espacio;
- cualquier atajo con Alt insertaría su letra.

Es exactamente el fallo que BUG-ZYB-006 describió para Ctrl+letra: *«llega, disfrazada de otra
tecla, que es peor — un atajo `Ctrl+X` se dispararía al escribir una `x` en un campo de texto»*.
Aquí ocurre al revés: el atajo escribe la letra.

Que Ctrl+/ salga como `7` lo decide la tabla de crossterm, no Zymbol: `1f` es también lo que
manda Ctrl+7 en muchos terminales. Que llegue como un `7` imprimible sí es de Zymbol.

**Lo esperable**, como mínimo, es que una combinación con modificador no llegue nunca como un
carácter imprimible que el programa vaya a insertar. Lo más probable es que el arreglo sea el
mismo que el de DIS-ZYE-002.

**CORREGIDO CON RESTO (2026-11-22, v0.0.12): el mismo arreglo que DIS-ZYE-002 (D-14).** Con
`<<| k, m`, las tres llegan con su modificador: Ctrl+/ como `7` con `m = 4`, Ctrl+Espacio como
espacio con `m = 4` y Alt+x como `x` con `m = 2`. Un programa que pregunta por `m` ya no las
confunde con texto.

**Su «después»:** `hypotheses/keys/check.py` da `FIXED` en los tres, con los dos motores de
Rust de acuerdo (`evidence/2026-11-22.txt`). Desde esa fecha el programa lee `<<| t, m` y cada
tecla se juzga por el par (código, m). Antes no había forma de leer el modificador, y D-14 es
la que la dio. La pregunta vive ahora también en `zyquality/tui/keys_mods.zy`, con golden, y el
guion de `--keys` en `zyquality/corpus/output/teclas_modificadores.zy`. Los dos motores del
navegador quedan atados a ese mismo golden por `web/tests/test_keys.mjs`, dentro de la puerta.

**Lo que queda**, y por eso es «con resto»:

1. **Con `<<| k` a secas siguen llegando como `7`, espacio y `x`.** D-14 lo decidió así:
   `<<| k` no cambia. Un editor que inserta todo carácter imprimible tiene que leer `m` y
   descartar lo que lleve Ctrl o Alt.
2. **Ctrl+/ es `7` en un terminal y `/` en el navegador**, en los dos casos con `m = 4`. El byte
   `1f` lo mandan igual Ctrl+/, Ctrl+_ y Ctrl+7, y crossterm lo lee como Ctrl+7. El navegador sí
   sabe qué tecla se pulsó. Lo mismo pasa con `1c`–`1e` (Ctrl+\\, Ctrl+], Ctrl+^, que llegan como
   `4`, `5` y `6`). La puerta no lo ve, porque ningún caso del corpus pasa por los dos lados a la
   vez. Arreglarlo en un terminal pide el protocolo de teclado de kitty
   (`DISAMBIGUATE_ESCAPE_CODES` en crossterm), que sólo entienden algunos terminales. Es una
   decisión del autor y no se ha tomado.

**Hecho en la aplicación (2026-12-08), el punto 1:** ZyEdit lee `<<| k, m` y no escribe nada que
llegue con Ctrl o Alt; Ctrl+/ ya no escribe un `7`, ni Alt+x una `x` (`tests/screen/keys`). Shift
no cuenta, porque sobre texto no se informa (D-15) y Shift+Enter debe partir la línea. El punto 2
sigue como estaba.

**El punto 2, cerrado sin cambiar nada (2026-12-08, D-33).** El autor decidió no pedir al
terminal el protocolo de teclado de kitty en la v0.0.12. Con `m` ningún programa confunde ya la
combinación con texto; lo que falta es poder usar Ctrl+/ como atajo, y eso no se consigue en
todos los terminales: el protocolo lo entienden sólo algunos emuladores, pide una consulta al
arrancar que en un pty puede quedarse sin respuesta, y hay que deshacerlo al salir también
después de un fallo. El byte `1f` es del terminal, como el de Ctrl+I y Tab, así que el resto
pasa a [Lo que impone el terminal](#lo-que-impone-el-terminal-y-no-es-un-hallazgo). Pedir el
protocolo cuando el terminal lo anuncie queda como alternativa para la v0.0.13.

---

## DIS-ZYE-004

**Dentro de `>>|` el cursor del terminal está oculto, y nada en el lenguaje lo muestra ni lo
coloca.**

Los dos motores ejecutan `cursor::Hide` al entrar en `>>|` (`zymbol-host/src/lib.rs`,
`zymbol-interpreter/src/io.rs`). Solo lo vuelven a mostrar mientras dura una lectura de línea
`<<` dentro del bloque, y al salir. `>>~` coloca la *salida*, no el cursor visible, y
`GUIDE.md` § 3b no tiene ninguna primitiva para el cursor.

Para un juego es lo correcto: ningún juego quiere un cursor parpadeando sobre el tablero. Para
un editor no lo es. El cursor es el sitio donde va a caer la siguiente letra, y el terminal sabe
dibujarlo con la forma, el parpadeo y el color que el usuario configuró.

Sin él, ZyEdit tiene que **dibujar su propio caret**, una celda pintada con color de fondo
mediante `>>~`. Funciona y se puede escribir hoy, pero:
- no parpadea ni respeta la forma que el usuario eligió (barra, bloque o subrayado);
- obliga a redibujar dos celdas en cada movimiento;
- un lector de pantalla, que sigue el cursor del terminal, no sabe dónde está el usuario.

Que el caret dibujado se pueda escribir hace que este hallazgo no bloquee la etapa 1. Por eso
queda como `DIS` y no como incapacidad. Escribir a mano la secuencia de escape (`ESC [ ? 25 h`)
con `>>` sería salir del lenguaje y contaría como rojo (decálogo, punto 4); no se hace.

**Lo que ZyEdit hace mientras tanto** (2026-10-26): dibujar el caret. `render` pinta con colores
invertidos el clúster que hay bajo el cursor, o un espacio al final de la línea, y
`tests/pty/check.py` comprueba en un terminal de verdad que se dibuja así.

**Lo esperable** sería poder decir, dentro de `>>|`, «muestra el cursor aquí».

**CORREGIDO (2026-11-23, v0.0.12): `>>~ (fila, col)` sin nada que imprimir (D-16).** Muestra el
cursor del terminal en ese sitio, y `>>~ (0, 0)` lo oculta. `>>|` sigue empezando con él oculto,
que es lo que quiere un juego. El cursor se queda donde se puso hasta que el programa lo mueve u
oculta: cada fotograma termina con él devuelto a ese sitio aunque se haya dibujado en otro, y
`>>!` no lo oculta. Es el cursor del propio terminal, así que parpadea, tiene la forma que el
usuario eligió y un lector de pantalla lo sigue. Sólo acepta una posición (`>>~ (1, 6, 1)` es
error de sintaxis), una posición fuera de la numeración es `##Range`, y fuera de `>>|` es error.
En los cuatro motores; la VM lo ejecuta con una instrucción nueva, `ShowCursor`, y el playground
pinta un bloque que parpadea sobre la celda. En `--keys`, un fotograma con el cursor visible
termina con una línea `[cursor f,c]`.

**Su «después»:** `hypotheses/cursor/check.py` da `FIXED`, con los dos motores de Rust de
acuerdo (`evidence/2026-11-23.txt`). Desde esa fecha `cursor.zy` escribe `>>~ (1, 6)` donde
estaba el comentario, y la comprobación exige además que el último movimiento antes de mostrar
el cursor lleve a la fila 1, columna 6. La pregunta vive ahora en `zyquality/tui/cursor_show.zy`,
con golden de los bytes, y en `zyquality/corpus/output/cursor_pantalla.zy` bajo `--keys`. Los
dos motores del navegador quedan atados a ese golden por `web/tests/test_keys.mjs`. ZyEdit
todavía pinta su propio caret: pasarse al cursor del terminal es trabajo de la aplicación.

**Hecho en la aplicación (2026-12-07):** el caret es el cursor del terminal. `render` termina con
`>>~ (fila, col)` sobre la celda del cursor y ya no pinta nada invertido para él; la selección sí
sigue invertida. Las preguntas de la última fila ponen el cursor tras su texto, y la pantalla de
ayuda lo oculta con `>>~ (0, 0)`. Moverse por una línea ya no redibuja ninguna fila de texto,
sólo la barra de estado. `tests/pty/check.py` lo comprueba en un terminal de verdad en los dos
motores de Rust (el cursor visible y sobre el carácter que toca, antes y después de moverse, y
nada invertido para el caret), y los goldens de `--keys` ganan su línea `[cursor f,c]` en cada
fotograma.

---

## DIS-ZYE-005

**Las comprobaciones de las hipótesis no se pueden escribir en Zymbol.**

`hypotheses/keys/check.py` y `hypotheses/cursor/check.py` son Python, y no por comodidad. Hacen
cuatro cosas, y ninguna tiene equivalente en el lenguaje:

1. **Arrancar otro programa con un terminal propio** (`pty.fork`). Lo único que arranca algo
   en Zymbol es `<\ cmd \>`, que ejecuta una orden del sistema hasta el final y devuelve su
   salida, y `</ app.zy />`, que ejecuta un programa Zymbol y captura lo que imprime. Ninguno
   de los dos le da un terminal, así que el programa hijo no puede entrar en `>>|`.
2. **Darle un tamaño a ese terminal** (`TIOCSWINSZ`), para que `>>?` conteste algo real.
3. **Escribirle bytes mientras corre**, intercalados con la lectura: una tecla, esperar lo que
   dibuja, la siguiente.
4. **Leer lo que escribe sin bloquearse para siempre**, con un plazo (`select`).

Leer las secuencias de escape que vuelven (`ESC [ fila ; col H`, `ESC [ ? 25 h`) sí se podría
escribir en Zymbol. Lo que falta es todo lo anterior.

**No es el primer hallazgo de esta familia.**
[GAP-GOL-009](../GoL/HALLAZGOS.md#gap-gol-009) decía lo mismo desde el otro lado: *«an
interactive Zymbol program cannot be tested from Zymbol»*. Se cerró el 2026-09-30 con
`zymbol run --keys`, la pantalla virtual. Esa solución resolvió lo que GoL necesitaba: probar
lo que su editor *dibuja*. Por diseño dejó fuera la decodificación real del terminal, y la
resolución lo dice: *«`zyquality/tui/`'s pty driver stays: it tests the real terminal path —
how crossterm decodes an arrow — which a virtual screen by design does not touch»*. Los
hallazgos 001 a 003 están exactamente en ese camino, así que sus pruebas no pueden usar
`--keys` y tienen que salir del lenguaje. Su tercer punto (*«nothing in the language or in
`std/*` starts another process at all, let alone one with a terminal attached»*) sigue tal
cual.

**Por qué importa más allá de las pruebas.** Lo que hacen estos dos `check.py` es, en pequeño,
lo que tendrá que hacer ZyEdit:
- **la etapa 5** (un panel de terminal al estilo de VS Code) necesita los cuatro puntos:
  arrancar un shell en un pty, darle tamaño, mandarle las teclas del usuario y leer lo que
  dibuja sin congelar el editor;
- **la etapa 4** (el cliente de `zymbol lsp`) necesita el 1, el 3 y el 4, sin pty: un proceso
  vivo con el que se habla por su entrada y su salida.

Así que este hallazgo aparece tres veces: en las pruebas de hoy y en dos etapas del editor. Si
se aceptara solo como «las pruebas de terminal se quedan en Python», como en GAP-GOL-009, las
etapas 4 y 5 lo reabrirían.

**Lo esperable** sería que un programa Zymbol pudiera arrancar otro, hablar con él mientras
corre y, cuando haga falta, darle un terminal. Si eso es un módulo de `std/`, un símbolo o nada
en absoluto lo decide el autor, y un símbolo nuevo pasaría primero por
`zymbol-design/SYMBOLS.md` § 17, las reglas de diseño de operadores nuevos.

**Su «después»** es uno de los dos `check.py` reescrito en Zymbol, con el mismo veredicto que el
de Python.

**Estado, 2026-12-25 (v0.0.13): los puntos 3 y 4 están, el 1 a medias y el 2 no.** `std/proc`
arranca otro programa, le escribe mientras corre y lee con un plazo (`p::start`, `p::write`,
`p::read`). Con eso basta para la etapa 4: el ejemplo de `PROCESSES.md` § 4 habla con
`zymbol lsp` y recibe su respuesta en los dos motores Rust. El proceso tiene tuberías y no un
terminal, así que los `check.py` y la etapa 5 siguen esperando a la fase 2 (`start_tty`,
`resize`), y el hallazgo sigue abierto.


**2026-12-07: el diseño, sin decidir.** `zymbol-design/PROCESSES.md` plantea las siete preguntas
que el autor tiene que contestar (P-1 a P-7), con opciones, ejemplos y una recomendación:
- un módulo `std/proc`;
- un proceso nombrado por el programa, como `std/db` nombra una conexión;
- una lectura con plazo que contesta `""` cuando no llegó nada;
- bytes;
- el efecto `shell`;
- primero tuberías y después el terminal;
- todo termina con el programa.

Se plantea decidirlo en v0.0.12 y construirlo en v0.0.13 (D-04). ~~**Sigue abierto.**~~

**DECIDIDO (2026-12-08, D-32).** El autor eligió la opción A en las siete preguntas y en una
octava añadida ese mismo día. La P-8 decide adónde va lo que el proceso hijo escribe en su
salida de errores, y la respuesta es un tercer flujo que se lee con `p::read_err`. Las
alternativas fallaban: heredada, pinta sobre la pantalla de `>>|`; mezclada con la salida,
rompe las respuestas de `zymbol lsp`; y si nadie la lee, el hijo se para cuando se llena la
tubería. `PROCESSES.md` recoge además que escribir nunca espera: un hilo del anfitrión le pasa
los datos al hijo, y el lenguaje sigue sin hilos. **Se construye en la v0.0.13**; hasta entonces
el hallazgo sigue sin su «después», que es el mismo de arriba.

---

## GAP-ZYE-006

**CORREGIDO (2026-12-07): ZyEdit abre como Latin-1 lo que no es UTF-8.** El autor eligió el
2026-12-07, entre abrirlo como Latin-1, abrirlo sólo para leer o dejarlo como estaba, la primera:
`load` lee con `io::read_bytes` y prueba `tx::from_utf8` (D-29, del mismo día); si los bytes no son
UTF-8, son ya el texto Latin-1, porque cada byte es el carácter de su código (`b::decode`). La barra
dice `latin-1`; Ctrl+S escribe con `io::write_bytes` los bytes como estaban y se niega, diciendo
cuál, si hay un carácter mayor que `0xFF` (`b::not_latin1`); Guardar como escribe UTF-8. Sólo un
fichero que no se puede leer en absoluto (un directorio) sigue sin escribirse encima. Lo sujetan
`tests/screen/latin1` (comprueba los bytes de los dos ficheros guardados), `tests/screen/locked`
(ahora sobre un directorio) y los viajes de ida y vuelta `latin1` (con CRLF) y `broken` (UTF-8
cortado a la mitad de un carácter), en los dos motores.

~~**CORREGIDO CON RESTO (2026-11-24, v0.0.12): un byte es un `Char` de `0x00` a `0xFF` (D-22).** Al estilo
de ZyBF, que resolvió así su cinta (GAP-BF-001, GLB-109): el lenguaje ya escribía un byte como el carácter
de su código (`0x01`, `##'n`, `##!c`), así que no hace falta un tipo nuevo. `io::read_bytes(ruta)` da un
String con un carácter por byte y `io::write_bytes(ruta, bytes)` escribe cada uno de vuelta como ese byte:
el viaje de vuelta devuelve el fichero como era. Un carácter mayor que `0xFF` es `##Range` y el fichero no
se toca. `io::read` sigue fallando cerrado, como pedía este hallazgo. Los cuatro motores dan lo mismo,
también el sistema de ficheros por ejecución del playground: `zyquality/corpus/stdlib/stdlib_io_bytes.zy`
(los 256 bytes de ida y vuelta, `bad \xff\xfe utf8`, la `é` como `C3 A9`) y
`corpus/errors/runtime/io_bytes_not_a_byte.zy`. **Queda:** ZyEdit todavía no lo usa: sigue marcando ese
fichero como no guardable. Abrirlo con `io::read_bytes` y decidir cómo se muestran los bytes que no son
UTF-8 es trabajo de la aplicación.~~

**Un fichero que no es UTF-8 válido no se puede abrir, ni leer como bytes.**

Salió al escribir la etapa 1 (2026-10-26), con `tests/roundtrip.zy` (abre y guarda sin tocar) sobre
cinco ficheros. Cuatro vuelven byte a byte iguales en los dos motores: CRLF, sin salto final,
con marca BOM y con tabuladores y líneas vacías al final. El quinto, `bad \xff\xfe utf8\n`:

```
txt = io::read("bad.txt")      // ##IO(stream did not contain valid UTF-8)
```

Es un error suave, no corrompe nada, y eso está bien: **fallar cerrado es lo correcto**. Pero un
editor que sólo abre texto UTF-8 válido no puede abrir un Latin-1 antiguo, un binario ni un log
con una línea rota, y la promesa de ZyEdit era *devolver los bytes que recibió*. No existe en
`std/io` una lectura de bytes (ni una lectura con sustitución, que perdería los originales).

**Lo que ZyEdit hace mientras tanto** (2026-10-27): no abre ese fichero como un buffer vacío, que
Ctrl+S habría escrito encima del original; lo marca como no guardable, lo dice en la barra y
ofrece guardar en otro nombre (`tests/screen/locked.keys`; `tests/run.sh` comprueba además que el
original queda intacto). Se puede escribir en ese buffer vacío y guardarlo con otro nombre, pero
el contenido del fichero no se ve.

**Lo esperable:** una forma de leer y escribir bytes sin interpretarlos, y que lo que se lea con
ella sobreviva al viaje de vuelta. Si es una función de `std/io`, una variante de `read` o nada
(ZyEdit rechazaría esos ficheros con un mensaje) lo decide el autor.

---

## GAP-ZYE-007

**El lenguaje no segmenta en clústeres de grafemas, y un editor lo necesita en cada tecla.**

Salió al escribir el movimiento del cursor (2026-10-26). `"é"` escrito como `e` + U+0301 tiene
`$#` = 2, ancho 1, y el caret debe saltarlo de una vez; igual la familia 👨‍👩‍👧 (5 puntos de código,
ancho 2). `Char` es un punto de código a propósito (`##!` da ese número), así que nada del
lenguaje dice dónde acaba un clúster.

**El apaño, que cuenta como rojo** (decálogo, punto 4): `buffer.zy` (`continues`) decide que un
`Char` continúa al anterior si `t::width(c) == 0` (marca combinante o unión) o si el anterior es
U+200D. Con él, `tests/buffer.zy` mueve y borra por clústeres y los tres motores
coinciden en esos casos. Pero es una aproximación y falla donde el ancho no basta: pares de indicadores regionales (🇪🇸 son
dos puntos de código de ancho 2 cada uno), secuencias de jamo de hangul y modificadores de
tono de piel (que tienen ancho 2). Un clúster correcto es la regla UAX #29 y no está en el
lenguaje.

**Lo esperable:** una forma de recorrer o medir una cadena por clústeres (un operador, una
función de `std/term` o una variante de `$#` y de `$[..]`). Lo decide el autor; el módulo
`std/term` ya mide en el mismo sentido (columnas), así que sería su sitio natural.

**Su «después»:** `continues` desaparece de `buffer.zy`, y los mismos casos de `tests/buffer.zy`
más uno de banderas y otro de tono de piel dan el mismo golden.

**CORREGIDO (2026-11-23, v0.0.12): `tx::graphemes(s)` en `std/text` (D-19).** Corta un texto en sus
clústeres de grafemas extendidos (UAX #29) y los da como un Array de Strings, uno en cada elemento:
contar es `$#` del array, el clúster i es `[i]`, y mover o borrar es operar sobre sus elementos. El
`Char` sigue siendo un punto de código. Los motores Rust cortan con `unicode-segmentation` (Unicode
17), el mismo crate con el que mide `std/term`; los del navegador, con tablas generadas de esa misma
versión, que pasan los 766 casos de `GraphemeBreakTest.txt`, y `web/tests/test_graphemes.mjs` los
compara con el binario Rust en 4 000 textos. La pregunta vive en
`zyquality/corpus/stdlib/stdlib_text_graphemes.zy`, con banderas, tono de piel, jamo y un conjunto
devanagari. **Queda:** `continues` sigue en `buffer.zy`; cambiarlo por `tx::graphemes` es trabajo de
la aplicación. Y al medir esos clústeres salió **ZYJS-075**: en el navegador, `t::width` de una
familia con ZWJ da 6 columnas y no 2 (`ZyDDT/HALLAZGOS/zyjs.md`).

**Hecho en la aplicación (2026-12-07):** `continues` se borró. `snap` y `next_boundary` recorren
`tx::graphemes(línea)` sumando el largo de cada clúster, y la columna del cursor sigue contando
`Char`, así que nada más del editor cambia. `tests/buffer.zy` gana el caso que pedía el «después»:
en `a🇪🇸👍🏽각z` (el `각` escrito con tres jamo) el cursor avanza `1 3 5 8 9`, igual en los tres
motores, y los casos anteriores dan el mismo golden. ZYJS-075, el ancho de esos clústeres en el
navegador, está corregido desde el mismo día.

---

## GAP-ZYE-008

> **CORREGIDO el mismo día (2026-10-26), y el enunciado era falso.** El lenguaje **sí** convierte
> un texto en número: `#|texto|` devuelve el Int, el Float o el texto intacto si no lo es.
> Lo ejecuta `corpus/casts/cifra_de_cualquier_escritura.zy`. Lo señaló el autor al preguntar si
> otro proyecto no lo había resuelto ya.
>
> ```zymbol
> #|"42"| → 42     #|"4.5"| → 4.5     #|"1x"| → "1x"     #|"-3"| → -3
> ```
>
> Es otro caso de lo que anota `GAP-ZYB-012`: se probó el operador contiguo al que respondía la
> pregunta. Aquí `###` y `##.`, que son *casts* de **números**, en vez de `#|…|`, la lectura.
> El hallazgo se queda, y no como una nota al pie, porque **que quien lo probó llegara a esa
> conclusión es evidencia de que la forma no se encuentra**.

**Lo que decía:** que no hay manera de convertir un texto en un número.

Salió con «Ir a línea» (Ctrl+G, 2026-10-26): el número llega tecleado, como texto. Se probó lo que
sugiere la forma de los casts hermanos:

```
###"42"      // Runtime error: ### requires a numeric value, got String
##."42"      // Runtime error: ##. requires a numeric value, got String
"12" + 1     // + is arithmetic only — use juxtaposition to concatenate strings
```

Con eso se escribió `to_number` sumando los dígitos a mano (`##!ch - 48`), un apaño rojo.

**Lo que pasa de verdad:** la conversión existe, y `to_number` es hoy una línea: `n = #|text|` y
un `? (n#?)[1] <> "###"` para aceptar sólo enteros. El apaño desapareció.

**Lo que sigue abierto**, y es de descubribilidad: los tres errores de arriba dicen *qué* falló y
ninguno dice *qué escribir*. Un cast con tres formas hermanas (`###`, `##.`, `##!`) y una cuarta
con otra sintaxis (`#|…|`) es un sitio donde buscar y no encontrar es lo esperable. Lo esperable,
de menos a más, a elegir por el autor:
1. **Un error que diga cómo se escribe**, como el `help:` de rustc o de clippy. Cuando `###` o
   `##.` reciben un String que no es un número: `= help: to read a text as a number, write
   #|texto|`. El mismo `help` en `"12" + 1`. No cambia el lenguaje.
2. **Un aviso estático** en `zymbol check` cuando el operando es un String conocido (un
   literal o una variable inferida), antes de ejecutar, con la misma ayuda.
3. **Reevaluar la forma**: que `###"42"` convierta, y `#|…|` quede como la variante segura que
   no falla. Es un cambio de lenguaje; se anota sólo como alternativa.

**Su «después»:** la sonda de arriba da un error con la línea de ayuda, y un caso en `zyquality/`
(o una celda de ZyDDT sobre mensajes) la sujeta.

**CORREGIDO (2026-12-08, v0.0.12, D-34): las opciones 1 y 2, sin cambiar el lenguaje.** En los
cuatro motores, `###`, `##.` y `##!` sobre un String, y `+` entre un texto y un número, añaden la
ayuda en la línea siguiente; entre dos textos `+` sólo habla de yuxtaponer, porque no puede haber
querido otra cosa. Y `zymbol check` (el de Rust y el del navegador) rechaza el cast antes de
ejecutar cuando sabe que el operando es un String, igual que rechaza `##!` sobre un Char desde la
D-25:

```
x = ###"42"
error: '###' requires a numeric value, got String
  = help: to read a text as a number, write #|text|

"12" + 1     // en ejecución
Runtime error: + is arithmetic only — use juxtaposition to concatenate strings: "a" b "c"
help: to read a text as a number, write #|text|
```

**Su «después»:** la sonda de arriba da el error con la línea de ayuda en los cuatro motores, y
lo sujetan `zyquality/corpus/errors/runtime/cast_on_text_caught.zy` (los tres casts y `+`,
atrapados, con un texto que los analizadores no conocen) y `corpus/errors/semantic/cast_on_text.zy`
(el rechazo estático).

---

## BUG-ZYE-009

> **CORREGIDO EN PARTE el 2026-10-27, al volver a ejecutarlo.** La primera línea del enunciado
> era falsa: `lines$-[r1 + 1..r2]` se parsea y da lo esperado en los tres motores, y es la forma
> que usa `buffer.zy` (`delete_range`) desde el principio. Lo que se sostiene es el bucle, y con
> un dato que entonces no se miró: zyjs **acepta** `@ i:r1 + 1..r2 - 1` y cuenta `2 3`, de modo
> que los tres motores no coinciden en qué programa es válido. La puerta no lo ve porque ningún
> caso del corpus escribe esa forma.
>
> ```zymbol
> r1 = 1
> r2 = 4
> @ i:r1 + 1..r2 - 1 { >> i " " }   // zyvm, zytw: error: ranges can only be used in for-each loops
> >> ¶                             // zyjs: 2 3
> ```

**Lo que decía:** que un rango con aritmética en el extremo izquierdo no se parsea, ni en un
`$-[…]` ni en un bucle:

```
lines = lines$-[r1 + 1..r2]        // decía: ranges can only be used in for-each loops
@ i:r1 + 1..r2 - 1 { }             // idem
@ i:(r1 + 1)..(r2 - 1) { }         // bien
```

**Lo que pasa de verdad:** sólo falla el bucle, y sólo en los dos motores de Rust. Allí
`r1 + 1..r2 - 1` se lee como `r1 + (1..r2) - 1`, y el mensaje, que habla de bucles, se da
precisamente dentro de uno, lo que lo hace más difícil de entender. Con paréntesis funciona en
los tres.

**Su «después»:** la línea sin paréntesis compila en los dos motores de Rust, como ya hace en
zyjs, o los tres la rechazan con un mensaje que diga que hay que parentizar los extremos. Lo
decide el autor; las dos salidas cierran la divergencia.


**CORREGIDO (2026-12-07, v0.0.12): D-31.** El autor eligió aceptar la forma: `..` se agrupa más
flojo que `+ - * / ^` y más fuerte que la comparación, y cada extremo y el paso son una suma,
como ya los leían zyjs y `$-[r1 + 1..r2]`. El cambio está en el parser de Rust (`parse_range`,
ahora entre la comparación y la suma) y en las dos copias de la gramática (`zymbol-lang.ebnf`,
`IMPLEMENTATION.md`). El programa de arriba da `2 3` en los cuatro motores. Lo sujetan
`zyquality/corpus/loops/17_range_arithmetic_ends.zy`, con golden, y dos celdas de ZyDDT en
`runtime-loops-ranges`: `range-ends-are-additions` contra Python y
`range-with-arithmetic-ends-still-not-a-value`, porque un rango sigue siendo sólo iterable.
**Queda:** ZyEdit sigue escribiendo los extremos entre paréntesis donde los necesitaba; quitarlos
es trabajo de la aplicación. Al probarlo salieron dos diferencias de **redacción** que no vienen
de este cambio: `>> 1..3` da *«expected expression, found '..'»* en Rust y *«ranges can only be
used in for-each loops»* en zyjs, y `? 1 < 2..3 { … }` da en zyjs *«expected '{' to start
block»*.
**Hecho en la aplicación (2026-12-07):** los tres bucles de `buffer.zy` que los llevaban se
escriben ya sin paréntesis (`@ i:r1 + 1..r2 - 1`, `@ i:1..lines$# - 1`, `@ i:2..n - 1`), y
`tests/run.sh` sigue en verde en los dos motores.

**Las dos diferencias de redacción, resueltas (2026-12-08):** los cuatro motores dicen *«ranges
can only be used in for-each loops»*, con su ayuda, en `>> 1..3` y en `? 1 < 2..3 { … }`. En Rust
lo dice ahora el parser al encontrarse un `..` donde empieza una expresión; en zyjs y zyjsvm, la
comparación al encontrarlo tras su operando derecho. Lo sujetan
`zyquality/corpus/errors/parser/range_in_output.zy` y `corpus/errors/semantic/range_compared.zy`.

---

## GAP-ZYE-010

**No hay conversión de mayúsculas a minúsculas, y «buscar sin distinguir mayúsculas» la necesita.**

Salió al escribir el comando `case` de la búsqueda (2026-10-27). Se buscó en `GUIDE.md`,
`REFERENCE.md`, `SYMBOLS.md`, la tabla de `std/` (`math`, `random`, `json`, `io`, `net`, `db`,
`term`, `time`) y el corpus, y no apareció ninguna forma de pasar `"CAT"` a `"cat"`. **Si existe y
no se encontró, este hallazgo se corrige como se corrigió el 008**: la búsqueda fue esa, y la
descubribilidad sería lo que queda.

**El apaño** (rojo): `fold` en `buffer.zy` recorre el texto y suma 32 a los códigos 65–90 con
`##'(n + 32)`. Sólo ASCII: `À` no pasa a `à`, y el plegado de mayúsculas de Unicode no es una
resta (`ß`, `İ`, la sigma final). Conserva la longitud, lo que permite usar las mismas posiciones
en el texto original.

**Lo esperable:** una función de `std/` o un operador que convierta caso, con la regla de Unicode,
y una versión que pliegue para comparar. Lo decide el autor.

**CORREGIDO (2026-11-23, v0.0.12): un módulo nuevo, `std/text` (D-18).** `upper` y `lower` son las
correspondencias completas de Unicode, sin idioma (`ß` → `SS`, sigma final), y `fold` es el plegado
simple, punto a punto: **conserva la longitud**, como el apaño, así que una posición encontrada en el
texto plegado sirve en el original. Es la variante que este hallazgo necesitaba para resaltar, y por
eso `ß` no coincide con `ss`. Los cuatro motores dan lo mismo en todos los puntos de código:
`web/tests/test_casemap.mjs` lo comprueba contra el binario de Rust, y
`zyquality/corpus/stdlib/stdlib_text.zy` lo sujeta con golden. **Queda:** `fold` en `buffer.zy` sigue
siendo el apaño ASCII; pasarlo a `tx::fold` es trabajo de la aplicación.
**Hecho en la aplicación (2026-12-07):** `fold` y `has_upper` se borraron de `buffer.zy`;
`find_next` y `matches` llaman a `tx::fold`, y el comando `case` ya no distingue mayúsculas en
ningún alfabeto. `tests/buffer.zy` lo comprueba con `matches("ÀàΣσ", "àσ", #1)` → `[1]`, igual en
los tres motores.

---

## BUG-ZYE-011

**La VM mantiene compartido el array de una tupla cuyo hueco se ha reemplazado.**

Salió al medir el coste de cambiar de buffer (`--count`, 2026-10-27): con dos ficheros, la primera
edición del buffer activo copia sus n líneas (`copied=5002` con 5 000), con uno no copia nada, y
en el tree-walker tampoco. El programa mínimo está en
[`hypotheses/replaced_tuple/`](hypotheses/replaced_tuple/):

```
bufs = [(big, 1), ([""], 0)]
(lines, k) = bufs[1]
bufs[1]$~ ([""], 0)            // la tupla vieja ya no está en bufs
lines[500]$~ "edited"          // VM: copia las 1 000 líneas · tree-walker: ninguna
```

Con un array de arrays en vez de tuplas, los dos motores copian 0 (`control_arrays.zy`), y
reasignar `bufs` entero tampoco copia (`control_reassign.zy`): lo que retiene la referencia es
el hueco reemplazado con `$~` cuando contenía una tupla. `through_function.zy` es el mismo fallo
con la forma que tiene en el editor, el cambio de buffer a través de una función. No es una divergencia de salida (el gate no la ve) sino de coste: la misma que
`HLZ-012` y `HLZ-014` fueron en el tree-walker.

**Efecto en ZyEdit:** una copia de n punteros una vez por sesión, no por tecla. Se acepta; no se
rodea con arrays paralelos porque taparía la prueba.

**Su «después»:** `hypotheses/replaced_tuple/check.sh` da `FIXED` (`probe.zy` y
`through_function.zy` en 0, con los dos controles en 0), y un caso de `zyquality/cost/` lo sujeta.


**CORREGIDO (2026-12-07, v0.0.12).** Eran **dos** segundos dueños, y ninguno era el hueco
reemplazado:

1. **Un literal construido en un temporal.** `[(big, 1), …]` construye la tupla en un registro
   temporal y mete en el array otra referencia a ella; el temporal la seguía guardando, y con
   ella el array de dentro, hasta que otra sentencia reutilizaba el registro. Con el array de
   arrays el registro se reutilizó antes por casualidad, y por eso el control daba 0.
   `ZYMBOL_POISON_TEMPS=1`, que pisa los temporales al acabar la sentencia, hacía desaparecer la
   copia: así se encontró. Ahora el compilador vacía al acabar la sentencia el temporal en que
   escribió `NewArray`, `MakeTuple` o `MakeNamedTuple`, como ya hacía con el resultado de una
   llamada (ZYVM-022).
2. **La ranura de una variable del fichero.** En `through_function.zy`, `bufs` tenía, además de
   su registro, una ranura global, porque el cuerpo de `take` *menciona* `bufs`, aunque ese
   `bufs` es su propio parámetro. La escritura que vuelve por `<~` llegaba al registro y no a la
   ranura: la ranura seguía con el array viejo, éste con la tupla vieja y ésta con las 1 000
   líneas. Ahora un parámetro que tapa la variable ya no le da ranura, y una escritura por `<~`
   llega también a la ranura, cuando la hay.

La segunda era además **una divergencia de salida**, que la puerta no veía: una función que
llama a la lambda guardada en una variable del fichero llamaba a la de antes de `swap(f<~)`.

```zymbol
f = (x) -> x + 1
swap(g<~) {
    g = (x) -> x * 100
    <~ 0
}
use(v) { <~ f(v) }
_r = swap(f<~)
>> use(2) ¶      // zyvm y zyjsvm: 3 · zytw y zyjs: 200
```

Las dos VM tenían los dos fallos: `zymbol_vm.js` es un port del compilador de Rust y se corrigió
igual. `hypotheses/replaced_tuple/check.sh` da `FIXED` (`evidence/2026-12-07.txt`). Lo sujetan
`zyquality/corpus/functions/output_param_reaches_captured_file_var.zy`, con golden, en los
cuatro motores, y el caso `growth/tuple-buffer-swap` de `zyquality/cost/`: n cambios de buffer
a través de `take`. Con el binario anterior, la VM copiaba 4 004 000 valores con n = 2 000 y
64 016 000 con n = 8 000, una curva cuadrática; ahora copia 0.

---

## GAP-ZYE-012

**Un cambio de tamaño de la ventana no llega al programa que espera una tecla.**

Era la hipótesis «Resizing» del README, sin comprobar desde el 2026-10-20. Se comprobó el
2026-10-27 con un pty de verdad (`tests/pty/check.py`, `hypotheses/resize/`). `>>?` contesta el
tamaño nuevo en cuanto se le pregunta, en los dos motores, así que **el dato existe**. Lo que
falta es enterarse: `<<|` sigue bloqueado y nada más lo despierta, de modo que el editor deja la
pantalla dibujada para el tamaño viejo hasta que se pulse una tecla.

**El apaño** (rojo): `wait_key` en `zyedit.zy` no usa `<<|`; sondea con `<<|?` cada 40 ms
(`@~ 40`), compara `>>?` con el tamaño anterior y, si cambió, vuelve para redibujar. Funciona
(`tests/pty/check.py` lo comprueba en ambos motores), pero cuesta una espera activa que `<<|` no
tiene, y un guion de `--keys` agotado ya no falla con «ran out» sino que sondea para siempre,
por lo que `tests/run.sh` corre con `--timeout`.

**Lo esperable:** que `<<|` pueda devolver «la ventana cambió» (un valor propio, no `'\0'`, que
ya significa «sin tecla»), o que haya una forma de preguntar si cambió. Lo decide el autor.

**Su «después»:** `hypotheses/resize/check.py` da `FIXED`, y `wait_key` vuelve a ser `<<| k`.

**CORREGIDO (2026-11-23, v0.0.12): un glifo, `⤢` (D-17).** Cuando la ventana cambia de tamaño,
`<<|` y `<<|?` devuelven `'⤢'` (U+2922) con `m = 0`, como las teclas con nombre de D-13. No es
una tecla: es el aviso para volver a preguntar `>>?` y redibujar. Antes de leerlo, la pantalla
ya tiene el tamaño nuevo: lo dibujado conserva su sitio y lo que no cabe se corta. El
playground lo manda al cambiar el tamaño del panel, uno aunque lleguen varios sin leer. El
guion de `--keys` gana `RESIZE filas cols`. Lo aceptado en contra: un «pulsa cualquier tecla»
también avanza al redimensionar.

`hypotheses/resize/check.py` da `FIXED` con los dos motores de Rust de acuerdo
(`evidence/2026-11-23.txt`), y desde esa fecha exige además que lo que despierta al programa
sea `⤢` y que `>>?` conteste el tamaño nuevo, 12x60. La pregunta vive ahora en
`zyquality/tui/resize_key.zy` (pty real, dos cambios de tamaño sin ninguna tecla, con golden)
y en `zyquality/corpus/output/redimensionar.zy` bajo `--keys`; los dos motores del navegador
quedan atados a ese golden por `web/tests/test_keys.mjs`. **Queda:** `wait_key` en
`zyedit.zy` sigue sondeando con `<<|?`. Volver a `<<| k` es trabajo de la aplicación.
**Hecho en la aplicación (2026-12-07):** `wait_key` se borró. El bucle principal lee `<<| k` y,
si `k == '⤢'`, vuelve a dibujar; ya no hay espera activa. `tests/pty/check.py` sigue dando verde en
los dos motores de Rust, con el redimensionado sin tecla incluido, y un guion de `--keys` agotado
vuelve a terminar con «ran out» en vez de sondear para siempre.

---

## BUG-ZYE-013

**zyjs lee `"\r"` dentro de una cadena como la letra `r`.**

Salió al pasar los módulos puros por los tres motores, como pide la decisión 3 del README
(2026-10-27). `history.zy` coincide en los tres; `buffer.zy` diverge sólo en las dos líneas que
dibujan un `\r`. El programa mínimo está en [`hypotheses/string_cr/`](hypotheses/string_cr/):

```zymbol
s = "a\rb"
>> s$# " " ##!s[2] ¶      // zyvm, zytw: 3 13    zyjs: 3 114
c = '\r'
>> ##!c ¶                 // los tres: 13
>> ("x\r" $? '\r') ¶      // zyvm, zytw: #1      zyjs: #0
```

La causa está en el lexer de zyjs (`web/src/zymbol/zymbol.js`, la lectura de cadenas): su tabla
de escapes tiene `\n` y `\t`, y cualquier otro carácter detrás de la barra queda tal cual, así
que `\r` da `r`. La de los literales de carácter, unas líneas más abajo, sí tiene `\r` y `\0`.
El lexer de Rust tiene `\r` en los dos. Ningún `.zy` del corpus escribe `\r` dentro de una
cadena, y por eso la puerta no lo ve.

Al lado, sin registrar: en los motores de Rust una cadena acepta un escape que no conoce y lo
deja como la letra (`"\0"` da `0`), mientras que un literal de carácter lo rechaza con *invalid
escape sequence*. No es una divergencia, pero sí una asimetría entre los dos literales.

**Lo que hace ZyEdit:** nada en el editor, que no corre en el navegador. `tests/run.sh` pasa
`buffer.zy` por zyjs y compara con `tests/buffer.zyjs.known`, la salida de hoy: `KNOWN`
mientras sea esa, y un fallo en cuanto coincida con el golden, para que alguien cierre el
hallazgo.

**Su «después»:** `hypotheses/string_cr/check.sh` da `FIXED`, `buffer.zyjs.known` desaparece y
un caso de `zyquality/corpus/` con `\r` dentro de una cadena lo sujeta.

**CORREGIDO (2026-10-30, v0.0.11).** El lexer de zyjs lee `\r` dentro de una cadena como el
retorno de carro. Lo encontró de nuevo, sin saber de esta ficha, el adaptador de AST de
`zymbol_vm.js` al leer `src/buffer.zy`, y se corrigió en `web/src/zymbol/zymbol.js`, que desde
ese día es el de los dos motores del playground (`web/zymbol_vm/HALLAZGOS.md`, § BUG-VMJS-003).
Comprobado el mismo día: `hypotheses/string_cr/check.sh` da `FIXED`; `tests/run.sh` decía
*«agrees now: close BUG-ZYE-013»*, y ya pasa sin el `.known`, que se borró; lo sujeta
`zyquality/corpus/strings/cr_escape_in_text.zy`, en los cuatro motores.

La asimetría de al lado (`"\0"` es la letra `0` en una cadena y un error en un carácter) sigue
sin registrar.

---

## BUG-ZYE-014

**Insertar en una posición y quitar un rango cuestan el array entero, aunque tenga un solo
dueño.**

Salió al convertir `tests/cost.sh` en un veredicto y medir también el tree-walker
(2026-10-27). Un carácter tecleado en medio de un buffer de 10 000 líneas cuesta lo mismo que en
uno de 100, en los dos motores; un Enter no. El programa mínimo está en
[`hypotheses/mid_array/`](hypotheses/mid_array/): edita una vez y dos veces en medio de un array
de 10 000 cadenas, y la diferencia es lo que cuesta una edición.

| edición | forma | zyvm, bytes | zytw, valores copiados |
|---|---|---|---|
| quitar uno | `lines$-[50]` | 0 | 0 |
| reemplazar uno | `lines[50]$~ "Z"` | 0 | 0 |
| insertar uno | `lines$+[50] "Z"` | 480 088 | 10 001 |
| quitar un rango | `lines$-[50..51]` | 160 008 | 9 998 |

Las cuatro están escritas en la forma descartada, la que modifica en vez de construir
(`zymbol-design/COLLECTIONS.md`), y el array no tiene otro dueño. Aun así insertar y quitar un
rango cuestan n. El tree-walker copia los n valores. La VM, cuyo `copied` se queda en 0, reserva
del orden de 48 bytes por elemento al insertar y 16 al quitar el rango, en **cada** edición y no
una vez amortizada: con 1, 2, 4 y 8 inserciones crece en línea recta. La forma con el resultado
usado (`lines = lines$+[50] "Z"`) cuesta lo mismo, y un rango de un solo elemento
(`lines$-[50..50]`) también.

Mover n huecos es lo que cuesta insertar en medio de un array en cualquier lenguaje (el
`list.insert` de Python también es O(n)). Lo que no es inevitable es reservar un array nuevo en
cada inserción, como hace la VM, ni copiar los n valores, como hace el tree-walker.

**Efecto en ZyEdit:** cada Enter y cada pegado de varias líneas inserta líneas con `$+[…]`, y
cada unión de dos líneas (Retroceso al principio de una línea, Ctrl+D al final) las quita con
`$-[r1 + 1..r2]`, un rango aunque sea de una. Todas cuestan el buffer entero. `tests/cost.sh` lo
da como `KNOWN` en los dos motores. No se rodea: partir el buffer en bloques para esquivarlo
mediría el apaño y no el editor, como dice la decisión 1.

**Su «después»:** `hypotheses/mid_array/check.sh` da `FIXED`, `tests/cost.sh` falla con *«close
BUG-ZYE-014»* hasta que se cierre la ficha, y un caso de `zyquality/cost/` lo sujeta.


**CORREGIDO (2026-12-07, v0.0.12), en los cuatro motores.** `$+[i]` y `$-[a..b]` / `$-[a:n]`
tienen ahora la vía que ya tenían `$-[i]` y `[i]$~`: cuando la variable es la única dueña, la
edición se hace donde está el array, y sólo se mueve la cola.

- En el **tree-walker**, la asignación sobre sí misma ganó `assign_insert` y
  `assign_remove_range`. Las dos mantienen el orden de evaluación y los mensajes de la vía
  general.
- En la **VM**, el compilador escribía una copia del receptor en un temporal y editaba el
  temporal. Además, `ArrayInsert`, `ArrayRemoveRange` y `ArrayRemoveCount` clonaban el array
  entero antes de tocarlo. Ahora el receptor se edita en su registro, con `make_mut`.
- En los **dos motores del navegador** pasaba lo mismo, y se corrigió igual: `zymbol_vm.js`
  usa `mutAt`, y zyjs aplica el dueño único de ZYJS-014 a las tres formas. zyjs era cuadrático
  incluso a 4 000 elementos.

`hypotheses/mid_array/check.sh` da `FIXED` (`evidence/2026-12-07.txt`). `tests/cost.sh`
falló con *«close BUG-ZYE-014»*, como estaba previsto, y desde hoy exige al Enter lo mismo que
al carácter: los dos dan `ok` en los dos motores.

Lo sujeta el caso `growth/array-edit-near-the-end` de `zyquality/cost/`. Inserta y quita junto
al final de un array que crece, donde una edición en su sitio mueve uno o dos huecos y una
copia cuesta el array entero.
- Con el binario anterior, de n = 2 000 a n = 8 000: el tree-walker pasaba de 38 a 608 millones
  de valores copiados, y la VM de 1 059 a 16 901 MB reservados.
- Ahora no copia nada y crece en línea recta.

---

## GAP-ZYE-015

**No hay fotograma: cada `>>~` llega al terminal por separado, y un repintado se ve mientras
se dibuja.**

Salió de usar el editor (2026-10-27): el autor describió la pantalla como *estroboscópica* al
moverse por el texto sin desplazarlo. Tenía dos causas, una del editor y otra del lenguaje.

**La del editor, corregida el mismo día.** `render` empezaba cada fotograma con `>>!` y volvía a
dibujar las 24 filas, aunque sólo se hubiera movido el caret. Ahora hace lo que hacen serpiente
(`dibujo.zy`, «renderizado delta») y GO (`升描画` sobre las dos casillas que cambian al mover el
cursor): guarda una clave por fila de pantalla y sólo dibuja las filas cuya clave cambió, cada
una entera y rellenada hasta el ancho, sin borrar la pantalla. Medido por un pty con
`/proc/<pid>/io`, igual en los dos motores, sobre un fichero de 60 líneas:

| tecla | antes: escrituras · bytes · borrados | ahora |
|---|---|---|
| → | 147 · 2 252 · 1 | 14 · 260 · 0 |
| ↓ | 147 · 2 252 · 1 | 20 · 376 · 0 |
| una letra | 147 · 2 253 · 1 | 14 · 260 · 0 |
| Ctrl+L (una página) | 147 · 2 254 · 1 | 146 · 2 841 · 0 |

Ninguno de los 51 goldens cambió: lo que queda en pantalla en cada `SHOW` es lo mismo que con el
repintado completo. Los goldens sí atraparon un fallo del primer intento: una línea vacía y una
fila más allá del final del texto tenían la misma clave.

**La del lenguaje, abierta.** Dentro de `>>|`, los dos motores hacen un `execute!` de crossterm por
cada pieza de un `>>~` (mover el cursor, el color de letra, el de fondo, el reinicio del estilo)
y además vacían la salida al final. Cada `execute!` vacía la salida, así que un `>>~` con
colores son unas cuatro escrituras, y `>>!` es otra. Ningún programa puede decir «esto es una
pantalla: enséñala entera». El terminal es libre de pintar cada estado intermedio, y lo hace:
en un repintado completo, el primero es la pantalla en blanco. El programa mínimo está en
[`hypotheses/frame/`](hypotheses/frame/):

```zymbol
>>| {
    @ {
        <<| k
        ? k == 'q' { @! }
        code = ##!k
        >>!
        @ i:1..23 { >>~ (i, 1, 0, 244, 0) > "row {i} after key {code}" }
    }
}
```

Un borrado y 23 `>>~` llegan al terminal en **93 escrituras**, en los dos motores. El dibujo por
diferencias del editor lo reduce, pero no lo quita: al pasar de página cambian todas las filas.
Ya no hay pantalla en blanco, pero sí 146 escrituras y una pantalla a medio dibujar.

**Lo que no sirve sin más: vaciar la salida sólo cuando el programa espera.** Sería invisible
para el lenguaje y haría de cada fotograma una sola escritura, pero GO pinta «考慮中» y la piedra
recién puesta y se pone a pensar sin esperar ninguna tecla (`対局.zy`, líneas 518–519 y
585–586), y Chaturanga hace lo mismo con «thinking…» (`क्रीडा.zy`, líneas 277–279). Con esa
regla, el aviso y la jugada aparecerían cuando la máquina ya hubiera terminado.

**Lo esperable**, de menos a más, a elegir por el autor:
1. **Una escritura por `>>~` y por `>>!`** en los dos motores: `queue!` en lugar de `execute!`, y un
   solo vaciado al final. No cambia nada de lo que se ve ni de lo que un programa puede decir;
   la sonda pasa de 93 escrituras a 24 y la página del editor, de 146 a unas 48. Es un arreglo
   de implementación, no de lenguaje.
2. **Fotograma implícito, con una forma de decir «enséñalo ya».** Dentro de `>>|` la salida se
   acumula y se vacía al esperar (`<<|`, `<<|?`, `@~`, `<<`) y al salir, envuelta en la
   actualización sincronizada que entienden los terminales modernos (`ESC [ ? 2026 h` … `l`:
   kitty, WezTerm o foot pintan el fotograma de una vez; los demás la ignoran). Cada programa
   gana sin tocarlo, salvo los que dibujan y luego calculan sin esperar: GO y Chaturanga
   tendrían que escribir el «enséñalo ya» antes de pensar. Cambio de lenguaje.
3. **Fotograma explícito**: el programa marca dónde empieza y dónde acaba una pantalla, y todo
   lo demás sigue como hoy. Cambio de lenguaje, y sólo lo gana quien lo escribe.

Un símbolo nuevo pasaría antes por `zymbol-design/SYMBOLS.md` § 17; una función de `std/term`,
no.

**Decisión del autor (2026-10-27): la 1 ahora, en la v0.0.11, y la 2 en la v0.0.12.** La forma
del «enséñalo ya» queda por decidir.

**La 1, hecha el mismo día** en los dos motores (`emit_positioned` en el tree-walker,
`print_at` en `zymbol-host`): los mismos bytes, en una escritura por `>>~`. El tree-walker
evalúa ahora los elementos de un `>>~` antes de escribir nada, como siempre hizo la VM. Con los
dos motores reconstruidos (`hypotheses/frame/evidence/2026-10-27-one-write.txt`):

| | antes | con la 1 |
|---|---|---|
| la sonda: un borrado y 23 `>>~` | 93 escrituras | 24 |
| ZyEdit, → o una letra | 14 | 4 |
| ZyEdit, ↓ | 20 | 6 |
| ZyEdit, una página | 146 | 48 |
| ZyEdit antes del dibujo por diferencias, cualquier tecla | 147 | 49 |

La última fila es la que dice que la 1 la gana cualquier programa sin tocarlo. Los bytes
coinciden en todas: 260, 376, 2 841 y 2 252.

**Su «después»:** `hypotheses/frame/check.py` da `FIXED` (un fotograma, una escritura) con la
salida 2. Con la 1 baja de 93 a 24, y el hallazgo sigue en pie.

**CORREGIDO (2026-11-22, v0.0.12): la 2, con `@~ 0` como «enséñalo ya» (D-09).** En los cuatro
motores. Dentro de `>>|`, `>>`, `¶`, `>>!` y `>>~` se acumulan en un fotograma, y el fotograma
llega al terminal cuando el programa espera (`<<|`, `<<|?`, `@~`, `<<`) y cuando el bloque acaba,
por cualquier camino. Va en una sola escritura entre `ESC [ ? 2026 h` y `ESC [ ? 2026 l`. «Enséñalo ya» no
es una forma nueva: es `@~ 0`, una espera de cero milisegundos. Lo decidió el autor el
2026-11-22 (D-09 en `interpreter/ROADMAP_V0012_ES.md`).

- **Los dos motores de Rust** guardan el fotograma en un `Vec<u8>` propio: el `NativeTerminal` de
  `zymbol-host` y el `Interpreter` del tree-walker. Lo escriben con una sola función,
  `zymbol_common::screen::show`, que pasa por encima del `LineWriter` de `stdout`: ese búfer
  escribe hasta el último salto de línea y deja el resto para una segunda escritura. Si un
  fotograma pasa de 1 MiB, se enseña sin esperar. Es una guarda de memoria contra un bucle que
  dibuja y nunca espera, no una regla que un programa note.
- **Los dos del navegador** comparten el `BrowserTUI` del playground. El programa dibuja en un
  canvas fuera de pantalla, y `show()` lo copia al visible en cada espera. Hacía falta: el
  intérprete cede el turno a la página cada 16 ms mientras calcula, y la página pintaba lo que
  hubiera en ese momento.
- **GO y Chaturanga** escriben `@~ 0` antes de pensar: GO en `対局.zy`, en los tres sitios
  donde pinta «考慮中», y Chaturanga en `क्रीडा.zy` tras «thinking…». El modo espectador de GO
  no lo necesita, porque consulta el teclado con `<<|?` en cada vuelta.

| | antes | después |
|---|---|---|
| `hypotheses/frame/check.py`: un borrado y 23 `>>~` | 24 escrituras | **1** · `FIXED` |
| «thinking», `@~ 0` y 0,1 s de cálculo (VM, pty) | — | «thinking» a los 0,006 s, el resultado a los 0,107 s |
| lo mismo sin `@~ 0` | — | los dos a los 0,121 s |
| playground, filas 1, 3 y 5 del canvas visible mientras calcula | `100 → 110 → 111` | `100 → 111` |

La última fila se midió en Chrome sin interfaz, en los dos motores del navegador. Antes del
cambio, la fila 3 ya se veía mientras el programa seguía calculando la 5: una pantalla a medio
dibujar.

**Lo que destapó: ZYVM-033.** Para llevar `>>` y `¶` al mismo búfer que `>>~` hubo que mirar qué
bytes escribe cada motor dentro de `>>|`. La VM escribía `¶` como LF y no como CR LF, así que
`>> … ¶` se dibujaba en escalera en el motor por defecto desde la v0.0.11. Está en
`ZyDDT/HALLAZGOS/zyvm.md`.

**Qué lo sujeta:** `zyquality/tui/frame_newline.zy`, con golden. Por un pty de verdad comprueba los
tres fotogramas (en el primer `<<|`, en `@~ 0` y en el segundo `<<|`), el CR LF de `¶` y los
corchetes de 2026 alrededor de cada fotograma. `keys_control.expected` cambió por lo mismo: cada
`<<|` enseña lo que se escribió antes. La evidencia está en
`hypotheses/frame/evidence/2026-11-22-frame.txt`.

---

## Lo que impone el terminal, y no es un hallazgo

Se apunta aquí para que nadie lo archive como fallo del lenguaje. Son límites del protocolo de
teclado de los terminales, iguales para cualquier programa en cualquier lenguaje:

- **Ctrl+Shift+letra es el mismo byte que Ctrl+letra.** Ctrl+Shift+S no se distingue de Ctrl+S.
  Por eso ZyEdit rehará con **Ctrl+Y**, no con Ctrl+Shift+Z.
- **Ctrl+I es Tab, Ctrl+M es Enter y Ctrl+[ es Esc**: el terminal manda el mismo byte. Ninguno de
  los tres puede ser un atajo propio.
- **El emulador se queda algunas combinaciones antes de que lleguen**: Ctrl+Shift+C/V (copiar y
  pegar del propio emulador), Ctrl+RePág/AvPág y Ctrl+Tab (sus pestañas), F11 (pantalla
  completa). Cuáles depende del emulador; ZyEdit no debe depender de ninguna de ellas.
- **El portapapeles del sistema no es del terminal.** Pegar desde fuera llega como teclas
  escritas, y copiar hacia fuera necesita OSC 52, que no todos los emuladores aceptan. La etapa 2
  empieza con un portapapeles interno.

- **Ctrl+/ es el mismo byte que Ctrl+7 y Ctrl+_** (`1f`), y crossterm lo lee como Ctrl+7:
  `<<| k, m` da `7` con `m = 4`. Lo mismo Ctrl+\\, Ctrl+] y Ctrl+^, que llegan como `4`, `5` y
  `6`. En el navegador sí llega `/`. Es el resto de [DIS-ZYE-003](#dis-zye-003); ZyEdit no
  escribe nada que llegue con Ctrl, y Ctrl+/ no puede ser un atajo en un terminal.

El protocolo de teclado de kitty, que ya aceptan varios emuladores, resuelve las dos primeras y la
última (distingue Ctrl+Shift+S, Ctrl+I de Tab y Ctrl+/ de Ctrl+7). Pedírselo al terminal sería un
cambio del lenguaje, no de ZyEdit. El autor decidió el 2026-12-08 no hacerlo en la v0.0.12 (D-33):
sólo lo entienden algunos emuladores, y un mismo programa respondería distinto según el terminal.
