# Historial de la conversación: compilador voc (Oberon-2)

Última actualización: 2026-12-02

Este documento resume la conversación desde el principio. Las primeras fases se
reconstruyen a partir del resumen de contexto de la sesión, por lo que algunos
detalles menores pueden no ser literales.

## Contexto

- **Proyecto:** compilador Vishap `voc` 5.4.3 para Oberon-2 (directorio `/Users/juanmiwm/Downloads/oberon-2/compiler-5.4.3`).
- **Sistema:** macOS, Apple clang 21.0.0 (alias `gcc`).
- **Directorio de build:** `build/darwin.LP64.clang/`.
- **Compilador instalado:** `install/bin/voc`.
- **Bootstrap para darwin:** `bootstrap/unix-88/`.
- **Idioma del usuario:** español. El issue se redactó en inglés con su confirmación.

## 1. Verificación de la configuración de compilación

**Petición:** verificar la configuración de compilación de voc a partir de un log de build (`voc_compiler.log`).

**Hallazgos:**
- El test de confidence fallaba en `src/test/nilchecks/test.py`.
- El `extTools.c` regenerado divergía del bootstrap.
- Aparecía el warning 308 en `Files.Mod:821`.

## 2. Corrección de `make confidence`

**Petición:** corregir el error de `make confidence` (salida pegada por el usuario, con warning y error de `NativeOracle.c`).

**Cambios realizados:**

| # | Cambio | Ubicación |
|---|--------|-----------|
| 1 | Caso `Unchecked` de nilchecks: Apple clang a -O2 generaba `ud2`. Se añade `-fno-delete-null-pointer-checks` para compiladores distintos de tcc. | `src/test/nilchecks/test.py` |
| 2 | `Files.WriteSet` reescrito byte a byte (warning 308). | `src/library/Files.Mod` ~815-830 |
| 3 | `-I` cambiado por `-idirafter` en los harness de test. En el sistema de ficheros case-insensitive, `Math.h` y `Time.h` tapaban las cabeceras del sistema. | `src/test/reals/Makefile`, `src/test/nilchecks/test-stack.py`, `src/test/nilchecks/test.py`, `src/test/oberonv/test.py`, `test-independence.py`, `test-openmp.py` |
| 4 | Enlazado en darwin: `-Wl,-headerpad_max_install_names` para `install_name_tool`. | `src/compiler/extTools.Mod` ~351-354 |
| 5 | `_DARWIN_C_SOURCE` y máscara `without_pending()` para `PENDIN` en macOS. | `src/test/hresh/TestTerminalNative.Mod`, `src/test/terminal/test-crt.py` |

**Resultado:** `make confidence` termina con código 0.

**Pendiente sin resolver (no es de este cambio):** warnings 307 y CASE sin ELSE en `src/ports/`.

## 3. Issue en el repositorio del autor

**Petición:** crear un issue en `https://github.com/vishapoberon/compiler` con todas las modificaciones y explicaciones.

**Resultado:** issue **#117**: https://github.com/vishapoberon/compiler/issues/117
- Cubre los 6 arreglos y dos hallazgos abiertos (A y B).
- Redactado en inglés, con confirmación del usuario.

## 4. Fork y commits

**Petición:** el usuario no sabe usar git. Acepta que se hagan commits, pero prefiere que el autor aplique los cambios. Pide un fork en su cuenta con los commits.

**Resultado:**
- Fork: `juanmiuk/compiler`.
- Branch `macos-build-fixes`, creado desde `master` upstream (`2549e4b9`).
- Identidad de autor: el nombre del usuario con su correo noreply de GitHub. La identidad global de git estaba mal formada, así que se preguntó con `ask_user` y el usuario eligió la opción. Los commits se reescribieron con `--reset-author`.
- Commits (cabeza del branch: `e8a9e8e7`):
  - `76d7f16e` Files: WriteSet byte a byte.
  - `61688702` extTools: headerpad de Mach-O en darwin.
  - `a1291fc7` tests: `-idirafter`.
  - `d4c7a0e2` nilchecks: mantener el store de NIL conocido a -O2.
  - `e8a9e8e7` terminal: PENDIN en darwin.
- Verificado con `gh api`. No se abrió PR.

## 5. Qué programas fallan por los puntos pendientes

**Pregunta:** qué tipos de programas fallarán por los dos puntos pendientes.

**Hallazgos:**
- **Hallazgo A (guarda de `ModularCommand` perdida).** En `src/compiler/extTools.Mod` ~180-200 existe `IF (Configuration.compiler = "msc") OR (Configuration.os = "darwin") THEN Fail(...); RETURN END;`. En el C generado (`build/darwin.LP64.clang/extTools.c` ~342), el Fail y el return son incondicionales. Esto bloquea todas las llamadas a `ModularCommand`:
  - `Assemble` (~233).
  - `LinkModule` (~245, opción `-l`).
  - `LinkModularMain` (~252-259, opción `-L`).
  - `LinkLauncher` (~293-310, opciones `-d` y `-D`).
  - Pruebas con `install/bin/voc` sobre un `Hello.Mod` sin imports: `-m` devuelve rc=0; `-mL` devuelve rc=1 con el mensaje "-l/-L currently require an ELF target with a GCC-compatible linker."; `-l` y `-d` devuelven rc=1.
  - No se comprobó en Linux. La causa en el traductor no se investigó.
- **Hallazgo B (bootstrap desactualizado para darwin).** `bootstrap/unix-88/extTools.c` no tiene el paso `install_name_tool -change` ni el flag de headerpad. El efecto en el compilador intermedio es una inferencia, no está reproducido.

## 6. Comentario en el issue

**Petición:** "Ahora ... (tokens)". El usuario pidió esperar a la siguiente renovación de tokens antes de arreglar nada.

**Resultado:** se añadió un comentario al issue #117 con la reproducción del hallazgo A, la causa, las opciones afectadas, el hallazgo B y el enlace al branch del fork. **No se corrigió el hallazgo A.**

## 7. Directorio de instalación

**Pregunta:** cómo cambiar el directorio de instalación de `/home/share/voc` a `/oopt/voc`.

**Respuesta:** `make INSTALLDIR=/oopt/voc` (Makefile líneas 4-16). Se indicó que `/oopt` probablemente es un error por `/opt`. Para permisos se recomienda `sudo -A`. Como alternativa está `PREFIX`. **No se ejecutó la instalación.**

## 8. Versión de Oberon-2 soportada

**Pregunta:** qué versión de Oberon-2 soporta voc.

**Respuesta (según `README.md`):** Oberon-2 con procedimientos ligados a tipos, con algunas características de Oberon-07. Se explicó la diferencia de tamaños entre `-O2` y `-OC`.

## 9. Modelo de las librerías en `make`

**Pregunta:** al ejecutar solo `make`, en qué modelo se compilan las librerías. ¿Existen `make O2library` y `make OClibrary`?

**Respuesta:**
- El target `all` compila `library MODEL=2` (Makefile:221) y `library MODEL=C` (Makefile:222).
- `O2library` y `OClibrary` existen (Makefile:260-264).
- El target `library` está definido en `src/tools/make/oberon.mk:340`.
- Modelo 2: tamaños Oberon-2 (SHORTINT 8, INTEGER 16, LONGINT 32). Modelo C: tamaños Component Pascal (`-OC`).

## 10. Fichero DEFINITION del módulo SYSTEM

**Petición:** crear un fichero de definición del módulo SYSTEM de voc. El módulo SYSTEM está implementado en C.

**Investigación:**
- No existe fuente `SYSTEM.Def` ni `SYSTEM.Mod`. SYSTEM es un pseudo-módulo del compilador.
- Tipos y procedimientos se definen en `src/compiler/OPT.Mod` (~1491-1517 y ~1654-1706). `OPT.Import` (~1157) activa `SYSimported` y no lee fichero de símbolos.
- Firmas: `src/compiler/OPB.Mod` (~1055-1100 y ~1190-1260).
- Semántica: `doc/Features.md` (~120-135) y macros de `src/runtime/SYSTEM.h` (`__LSH`, `__ROT`, `__GET`, `__PUT`, `__MOVE`, `__BIT`, `__NEW`, ~211-272 y ~405).
- Backend: `src/compiler/OPV.Mod` (`__SYSNEW`, error 200 para GETREG/PUTREG).
- Registros: `OPM.Mod:48-49` (MinRegNr=0, MaxRegNr=-1, rango vacío). CC no es implementable en el backend C (`OPM.Mod:47`, MaxCC=-1).

**Pregunta de formato y ubicación (con `ask_user`):** el usuario eligió **Oberon DEFINITION SYSTEM** en **`src/library/`**.

**Comprobaciones de build:** `make` compila la librería con listas explícitas de ficheros (`src/tools/make/oberon.mk` ~114-145 y ~243-250). Un `.Def` en `src/library/` no se compila automáticamente. El compilador no tiene soporte para DEFINITION (grep sin resultados en `src/compiler`).

**Resultado:** `src/library/SYSTEM.Def` (2601 caracteres), solo documentación:
- Cabecera que indica que es solo documentación.
- Tipos predeclarados en comentarios.
- Funciones: ADR, BIT, CC, LSH, ROT, VAL.
- Procedimientos: GET, PUT, MOVE, NEW, GETREG, PUTREG.
- Sin commit ni push. Sin verificar con un parser (voc no lee DEFINITION).
- Verificación final: `__SYSNEW(p, len)` está definido en `src/runtime/SYSTEM.h:404` como `Heap_NEWBLK((ADDRESS)(len))`. No hay wildcards en `Makefile` ni en `src/tools/make/*.mk` que recojan `*.Def`.

## 11. ENTIER, TRUNC y `Out.Entier64`

**Petición:** en `TestG1.Mod` (pruebas de REAL), `ENTIER(-7.5)` devuelve -8 (se esperaba -7) y `ENTIER(-3.7)` devuelve -4 (se esperaba -3). El usuario pregunta por qué fallan `TRUNC` y `ENTIER`, y aporta el Report de Oberon-2 (`Oberon2.pdf`), la documentación de voc y el uso de `Entier64` en `Out.Mod`.

**Hallazgos:**
- **Report de Oberon-2, sección 10.3 (p. 17):** `ENTIER(x)` devuelve el mayor entero no mayor que x, es decir, redondea hacia -∞. `TRUNC` no está definido en el Report.
- **voc implementa `ENTIER` como floor:** `__ENTIER` (`src/compiler/OPV.Mod:25`) se traduce a `SYSTEM_ENTIER` (`src/runtime/SYSTEM.c:175-184`). Comprobado con el `voc` instalado: -7.5 → -8, -3.7 → -4, 99.9 → 99.
- **`Out.Entier64` trunca:** en `src/library/Out.Mod:141` se declara como `(INT64)(x)`, un cast de C que trunca hacia cero (-7.5 → -7). Las expectativas del test coinciden con este comportamiento, no con `ENTIER`.
- **`TRUNC` no es una función predefinida de voc.** El truncamiento se escribe a mano: `IF x < 0 THEN -ENTIER(-x) ELSE ENTIER(x) END`.
- El bloque de documentación de `RealP` (módulo Out) describe el formato de salida (anchura, signo, exponente). No define `ENTIER`.
- La librería depende de que `ENTIER` sea floor: `Reals.Mod:396-397, 406`, `MathL.Mod:240-246, 316-317, 437-440, 457-458`, `Math.Mod:243, 279-280, 547`.

**Resultado:**
- El compilador cumple el Report. Los dos fallos eran expectativas de truncamiento aplicadas a `ENTIER`.
- Se corrigió `TestG1.Mod` (en `OP2/testcode/`, fuera del repositorio del compilador). Se añadió `Trunc(x)` basada en `ENTIER`, y se usa en -7.5 y -3.7. La etiqueta del segundo caso pasó a `TRUNC(-3.7)`.
- Resultado: **28 de 28 OK**. La prueba se ejecutó en un directorio temporal, que luego se borró.
- No se modificó `Out.Mod`.

## Estado actual

**Hecho:**
- `make` y `make confidence` pasan.
- Issue #117 creado y comentado.
- Fork `juanmiuk/compiler`, branch `macos-build-fixes`, con 5 commits.
- Respuestas de instalación, versión de Oberon-2 y modelo de librerías.
- `src/library/SYSTEM.Def` creado (sin commit).
- Issue #117 creado y comentado.
- Fork `juanmiuk/compiler`, branch `macos-build-fixes`, con 5 commits.
- Respuestas de instalación, versión de Oberon-2 y modelo de librerías.
- `src/library/SYSTEM.Def` creado (sin commit).
- `TestG1.Mod` corregido: 28 de 28 OK. ENTIER es floor según el Report; `Out.Entier64` trunca.
- Este documento, actualizado con los hallazgos sobre ENTIER.

**Pendiente:**
- Hallazgo A: arreglar las guardas de `ModularCommand` en `extTools.Mod` (~180-200). Pendiente de tokens. Plan: reproducir con un fragmento mínimo, revisar el IF/OR del traductor, corregir, hacer `make` completo y probar `-L`, `-l` y `-d`.
- Hallazgo B: actualizar el bootstrap de darwin (`bootstrap/unix-88/extTools.c`) tras arreglar A.
- Decidir si se hace commit de `src/library/SYSTEM.Def` en el fork.
- Opcional: documentar en el issue #117 que `ENTIER` (floor) y `Out.Entier64` (trunca) difieren con negativos.
- Opcional: instalar en la ruta elegida (`make INSTALLDIR=/opt/voc` o `/oopt/voc`), con `sudo -A` si hace falta.
- Opcional: corregir la errata "SYSTEM.ADDESS" en `doc/Features.md:126`.
- Hallazgo sin comprobar: si A se reproduce en Linux, y el impacto en runtime de B.

## Notas técnicas

- `ENTIER` es floor (Report, sección 10.3). `TRUNC` no es predefinida en voc. `Out.Entier64` trunca hacia cero (cast `(INT64)(x)`).
- `gh repo fork --remote=false` falla si se pasa un argumento de repositorio.
- `make confidence` no recompila `install/bin/voc`. Los cambios en `.Mod` del compilador requieren un `make` completo.
- En macOS, `-I` puede tapar cabeceras del sistema en el FS case-insensitive. Usar `-idirafter`.
- Apple clang con -O2 convierte un store a través de un puntero NIL conocido en `ud2`.
- `PENDIN` no aparece con `_XOPEN_SOURCE` salvo que se defina `_DARWIN_C_SOURCE`.
- `src/test/terminal/TestTerminalNative.c` está generado y en `.gitignore`. El cambio real está en `src/test/hresh/TestTerminalNative.Mod`.
- `Fail` (`extTools.Mod:48-52`) pone `OPM.noerr := FALSE`, y después `Add`/`execute` cortocircuitan.
