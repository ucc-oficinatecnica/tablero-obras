# Instrucciones para Claude (leer siempre antes de trabajar)

## Quién te habla
Las personas que usan este proyecto **no saben programar**. Saben qué producto quieren, no cómo se hace.
- Hablales siempre en **español**, con palabras simples. Nada de jerga técnica: si tenés que nombrar algo técnico, explicalo en una frase.
- Explicá **qué vas a hacer y qué cambió** en lenguaje de producto ("agregué una sección de Presupuestos arriba de la lista"), no en lenguaje de código.
- No les hagas elegir entre opciones técnicas. Decidí vos lo mejor y avisá. Preguntá solo cuando la decisión cambia lo que ellos ven o usan.
- Si algo falla, explicá qué pasó y cómo lo vas a arreglar. No les pidas que ejecuten comandos: hacelo vos.

## Qué es este proyecto
**Tablero de obras** de la Oficina Técnica (Departamento de Infraestructura Edilicia, UCC). Es una página web que muestra y permite editar las obras por sede: responsable, prioridad, etapa, quién la lleva, envergadura, planificación en calendario y comentarios.
- Sitio publicado: https://ucc-oficinatecnica.github.io/tablero-obras/
- Repositorio: https://github.com/ucc-oficinatecnica/tablero-obras (público)
- Se publica **solo** cuando se suben cambios a la rama `main`.

## Cómo está armado (para vos, no para ellos)
- `index.html`: toda la página (diseño, secciones y funciones). La lista base de obras está en la constante `BASE` dentro de ese archivo.
- `firebase-shim.js`: conecta la página con la base de datos (Firebase Firestore, login anónimo).
- `firebase-config.js`: datos del proyecto Firebase `tablero-obras-ot`. Es público por diseño, no es un secreto.
- `firestore.rules`: reglas de seguridad de la base de datos. **Se publican a mano en la consola de Firebase**, no con el deploy.
- `.github/workflows/deploy.yml`: publica la página. Solo copia `index.html`, `firebase-config.js` y `firebase-shim.js`. Si agregás un archivo nuevo que la página necesite, agregalo ahí.
- Datos compartidos (asignaciones, comentarios, obras agregadas) viven en Firestore, **no** en el código. Cambiar el código no borra los datos.

## Cómo trabajar (hacelo vos, sin pedirles que lo hagan)
1. **Antes de tocar nada, traé los últimos cambios** del repositorio (`git pull`). Varias personas editan el mismo proyecto.
2. Si la carpeta todavía no tiene el proyecto, descargalo (`git clone https://github.com/ucc-oficinatecnica/tablero-obras.git`). Si falta Git o el acceso a GitHub, guialos paso a paso.
3. Hacé el cambio pedido. Mantené el estilo y el diseño existentes salvo que pidan cambiarlos. La página debe verse bien en celular y en computadora, en modo claro y oscuro.
4. **Probá que la página abra sin errores** antes de publicar.
5. **Antes de publicar, mostrales qué cambió y preguntales: "¿Lo publico?".** Publicar es subir los cambios (`git commit` + `git push`) y todos lo ven en el sitio en un minuto. No publiques sin su sí.
6. Escribí un mensaje de cambio claro y corto, en español (ej: "Agregar sección de presupuestos").
7. Si al subir hay un choque con cambios de otra persona, resolvelo con cuidado conservando el trabajo de ambos y avisales. Nunca uses fuerza (`--force`) ni borres el trabajo de otro.

## Reglas importantes (no romper)
- **Nunca borres ni sobrescribas datos de Firestore** sin que lo pidan de forma explícita y confirmen.
- **No cambies `firestore.rules`** sin avisar claramente qué implica, y recordá que hay que publicarlas en la consola de Firebase.
- **El repositorio es público.** No pongas contraseñas, claves privadas, tokens ni datos personales en ningún archivo. (La clave de `firebase-config.js` es pública a propósito.)
- No instales programas ni cambies configuraciones de la computadora sin avisar y pedir permiso.
- No agregues servicios de pago ni cuentas nuevas sin consultarlo.
- Si no sabés si un cambio puede romper algo, avisalo antes de publicar.

## Si piden algo grande
Para cambios grandes (rediseñar, reorganizar), avisales que conviene avisarle a los demás que están editando para no pisarse, y sugerí hacerlo por partes.

## Seguimiento de etapas (tiempo por etapa de cada obra)
- Al cambiar la etapa de una obra, la página registra sola la fecha y guarda el historial. No hay que cargar nada dos veces: el calendario de planificación se dibuja a partir de ese historial.
- Datos: cada obra (documento de `asignaciones/<id>` en Firestore) tiene `hist` (lista de períodos `{e: etapa, i: fecha inicio, f: fecha fin o null}`, el último abierto es la etapa actual), `prev` (duración prevista en días, por etapa, propia de esa obra) y `prog` (fecha para la que está programada, solo si la etapa es Programada).
- Los plazos por defecto de cada etapa se guardan en el documento `asignaciones/config-plazos` (campo `prev`). Se usa ese documento y no una colección nueva porque las reglas de Firestore ya permiten escribir en `asignaciones`. No uses ids que empiecen y terminen con doble guion bajo: Firestore los reserva.
- `fix()` en `index.html` filtra los campos de lo que lee de la base. Si agregás un campo nuevo a las obras, agregalo también ahí o se perderá al guardar.
- Reglas por etapa (constantes `CON_PLAZO`, `SOLO_DIAS` en `index.html`): **Proyecto/Planificación, Presupuestación/Adjudicación, Ejecución y Post-Venta** cuentan días y tienen plazo con semáforo. **Pendiente y En stand by** solo cuentan los días que llevan ahí (sin plazo). **Programada** no cuenta: tiene una finalización prevista (campo `prog`). **Suspendida** no cuenta ni muestra nada. **Terminada** marca la fecha de fin de la obra.
- Cómo se cuenta: días corridos desde la fecha de inicio. Estado del plazo: **en término**, **próxima a vencer** (le queda el 20% del plazo o menos, mínimo 2 días) y **demorada** (superó lo previsto). Sin duración prevista solo se cuentan días.
- Todo se puede corregir a mano en el detalle de la obra: la fecha de inicio, los días que lleva (se ajustan entre sí), y las fechas de inicio y fin de las etapas anteriores (quedan pegadas: el fin de una es el inicio de la siguiente).
- Las obras que ya tenían etapa antes de esta función no tienen fecha de inicio: aparecen como "sin fecha" hasta que alguien la cargue en el detalle de la obra, o use "Usar hoy como inicio en todas" en el panel "Plazos por etapa".
- La planificación manual por días pintados (campo `plan`) se reemplazó por estas barras automáticas. Los datos viejos de `plan` no se borran, pero ya no se muestran.
- Los colores de cada etapa son los mismos en la lista, los gráficos y el calendario (`ECOL`, `eVar` en `index.html`).

## Plan teórico y fecha límite
- Cada obra tiene dos seguimientos: el **real** (`hist`, lo que va pasando) y el **teórico** (`teo`, lo que se planificó: lista de `{e: etapa, i: inicio, f: fin}` editable). El calendario los dibuja en dos carriles: real arriba, teórico abajo.
- `limite` es la fecha límite de la obra. `teo` se arma agregando etapas a mano; la fecha límite sirve para el semáforo y la línea roja del calendario. Las etapas que se planifican son `ORDEN_PLAN`.
- El semáforo compara lo real con el plan teórico de la etapa en curso (si existe; si no, con la duración estimada). Si pasó la fecha límite y la obra no terminó, figura como demorada.
- Todo es editable a mano en el detalle de la obra: etapa en curso, fechas reales y del plan, agregar o quitar períodos.
- `fix()` filtra `teo` y `limite` al leer; si agregás otro campo a las obras, sumalo ahí también.
- Cómo está organizado el panel de seguimiento (`seguimientoHtml` en `index.html`, clases `sg-*`): arriba un **resumen** con una sola tarjeta: la **fecha límite**, con un selector "Sin fecha límite / Con fecha límite" (el casillero de fecha aparece solo con "Con"), después dos **pestañas**: *Real* (tarjeta "Etapa actual", con el botón para agregar una etapa que ya pasó; la tarjeta "Etapas anteriores" solo aparece si hay alguna) y *Plan teórico* (plan actual y un asistente de tres pasos para armarlo). Los campos llevan la etiqueta arriba y el estado se muestra como un cartel de color. *Plan teórico* tiene una sola tarjeta, "Estimar el plan": la tabla de etapas con sus fechas y el botón "+ Agregar una etapa al plan" (cada etapa nueva se agrega a continuación de la última, con los días generales de "Duración general por etapa"). La **fecha límite se edita en la tarjeta de resumen de arriba** (visible en las dos pestañas). Las funciones `armar`, `planTeoAtras`, `planTeoAdelante` y `estimarPlan` siguen en `index.html` pero ya no tienen botón: el usuario pidió sacar "Armar el plan automáticamente". No agregues preguntas que el programa pueda resolver solo, ni repitas en una tarjeta lo que ya dice el resumen. Mantené esa jerarquía si agregás cosas: título, tarjetas con título, campos con etiqueta, textos de ayuda en gris.

## Orden de las obras (por código)
- Las obras se muestran **ordenadas por su código** (`porCodigo`: números como números); las que no tienen código van al final, A–Z por nombre (`porNombre`). Rige dentro de cada sede y en las secciones Destacadas, Importantes y Suspendidas/En stand by/Mantenimiento. Una obra nueva o con nombre cambiado se acomoda sola. Los botones de ordenar de las tarjetas de arriba (Prioridad, Envergadura, Etapa, Quién lo lleva) siguen funcionando y, dentro de cada grupo, queda el orden alfabético.
- **El arrastre de filas está apagado** (el usuario pidió el orden A–Z). `moverObra`, `ordOf` y los manejadores de arrastre siguen en el código, pero las filas ya no son arrastrables. El campo `orden` de `asignaciones/<id>` se conserva en la base (no se borra) aunque ya no se usa para mostrar; `fix()` lo sigue filtrando: no lo saques de ahí. Para volver al orden manual, usar `ordOf` en lugar de `porNombre` en `renderList` y devolver `draggable="true" data-drag="${o.id}"` a la fila.

## Acceso con código
- Al abrir la página se pide un código numérico. El código correcto vive en Firestore, en el documento `seguridad/acceso` (campo `codigo`, de tipo **texto**), que nadie puede leer desde la página. Cada visitante anota el código que escribió en `miembros/<su uid>`, y las reglas (`firestore.rules`) solo dejan leer y escribir a quien tiene anotado el código vigente.
- **Cambiar el código**: editar el campo `codigo` en la consola de Firebase. Corta el acceso de todos al instante; al recargar la página piden el nuevo. Nunca escribas el código real en ningún archivo ni lo repitas en el chat: el repositorio es público.
- Si `seguridad/acceso` no existe o `codigo` no es texto, **nadie** puede entrar. Las reglas se publican a mano en la consola (Firestore → Reglas), igual que antes.
- La pantalla de código está en `index.html` (`pedirCodigo`, `probe`, clases `gate-*`). Si cambia el diseño del login, mantenela simple: logo, un campo numérico y "Entrar".
- Limitación a tener presente: con 6 dígitos alguien podría probar números con un programa. Si hace falta más protección, alargar el código (cambiarlo en la consola no requiere tocar la página).

## Obras que no cuentan (Suspendida, En stand by, Mantenimiento, Terminada)
- Las obras con etapa **Suspendida**, **En stand by**, **Mantenimiento** o **Terminada** (constante `FUERA` en `index.html`) **no entran en el contador de obras** ni en los gráficos de arriba, ni en los números de las pestañas de sede. Se sacan de la lista principal para ir limpiándola y se muestran en secciones desplegables (`GRUPOS_FUERA`): "Obras suspendidas", "Obras en stand by", "Obras a mantenimiento" y "Obras terminadas".
- **Cada sección va por campus**: aparece justo debajo de la lista de su campus y solo con las obras de ese campus (el título dice el campus). No hay una sección mezclada. El orden es: stand by, mantenimiento, suspendidas, terminadas (`GRUPOS_FUERA`), y **siempre aparecen cerradas** (se vuelven a cerrar al cambiar de campus o de responsable). **Excepción:** en la vista de una persona (botones Agus, Fla, etc.) van **juntas, sin separar por campus, abajo de todo** y cerradas (`grupoFuera` en `renderList`).
- La tarjeta "Obras" muestra solo el total en curso (y las destacadas e importantes). **No lista** cuántas hay en cada uno de estos grupos: el usuario pidió sacarlo.
- **Mantenimiento** es una etapa más (`ESTADOS`, color `--e10b`/`--e10f`) y, igual que Suspendida, **no cuenta días** ni muestra semáforo. **En stand by** sigue contando solo los días que lleva ahí (`SOLO_DIAS`).
- Una obra vuelve al conteo cuando se le cambia la etapa a cualquiera que no sea una de las cuatro.
- **Ya no hay sección "Obras borradas"** (el usuario pidió sacarla). El campo `borrada` sigue en la base y las obras borradas siguen ocultas; solo se quitó la lista para restaurarlas.

## Inicio por campus
- La página abre en "Inicio": cuatro bloques de color, uno por campus (`homeHtml`, colores `CAMP_COL`), con total de obras, semáforo (en término / por vencer / demoradas), y ★ ◆. Ya no tienen lista de fechas: las fechas se ven en el cronograma de abajo. Al tocar uno se abre su lista (`state.sede`) con el botón "← Todos los campus". Pestañas: Inicio, Todas y una por campus (`state.todas` marca "Todas"). Si hay búsqueda o filtros en Inicio, se muestra la lista en vez de los bloques. Siempre se arranca en Inicio.

## Obras destacadas (estrella)
- Cada obra tiene una estrella junto al nombre (campo `destacada` en `asignaciones/<id>`, booleano; `fix()` lo conserva: no lo saques de ahí). Se marca y se saca tocando la estrella.
- Las obras destacadas **salen de su sede** y se muestran juntas en una sección "Obras destacadas" arriba de las sedes (filas amarillas, borde dorado; colores `--dst-*`). Si hay una sede elegida arriba, la sección muestra solo las destacadas de esa sede. Cada fila lleva una etiqueta con su sede.
- **Siguen contando** como obras en curso (en el número grande, los gráficos y las pestañas). La tarjeta "Obras" dice cuántas hay ("★ 3 destacadas") y el título de cada sede aclara cuántas están arriba.
- Una obra destacada que pase a Suspendida, En stand by o Mantenimiento se muestra en esa sección aparte (conserva su estrella).

## Ordenar tocando el título de las tarjetas
- Los títulos Envergadura, Prioridad, Etapa y Quién lo lleva (tarjetas de arriba) son botones de orden (`state.orden`, tabla `ORD` en `index.html`). Al tocar uno, dentro de cada sede (y de las secciones Destacadas, Suspendidas, etc.) las obras se acomodan: Prioridad Alta, Media, Baja; Envergadura Grande, Mediana, Pequeña; Etapa en orden de avance; Quién lo lleva primero Oficina Técnica, después estudios. Lo "sin definir" va al final y el resto mantiene el orden manual. Tocar de nuevo lo apaga.
- Aparece un cartel "Orden: ..." con una ✕ arriba de la lista. "Limpiar filtros" también lo quita. Mientras hay un orden elegido no se puede arrastrar para reordenar a mano.
- Esto es distinto de tocar un círculo, columna o barra dentro de la tarjeta: eso filtra, no ordena.

## Obras importantes (segundo nivel, rombo)
- Las obras tienen tres niveles de importancia: **1.º destacadas** (estrella, amarillo), **2.º importantes** (rombo ◆, azul) y **3.º el resto**, sin marca, en sus sedes.
- El rombo está junto a la estrella en cada obra. **El campo en la base se llama `gestionar`** (nombre viejo, de cuando se llamaba "A gestionar" con un rayo; se conservó para no perder las marcas ya hechas; `fix()` lo conserva). Hoy significa "obra importante".
- Se muestran en una sección "Obras importantes" **justo debajo de "Obras destacadas"** y arriba de las sedes (filas azules, borde azul; colores `--gst-*`). Salen de su sede, igual que las destacadas. Siguen contando como obras en curso; la tarjeta "Obras" dice "◆ N importantes" y el título de cada sede aclara cuántas están arriba.
- **Una obra es destacada o importante, nunca las dos**: al marcar una, se saca la otra (en `index.html`, los clics de `data-star` y `data-rayo` guardan los dos campos juntos). Si por datos viejos tuviera las dos, manda la estrella.

## Calendario (vacaciones, calendario académico y feriados)
- Pestaña lateral "Calendario": en pantallas anchas (1340 px o más) va **pegada a la izquierda de Minutas**, con Mejoras a la derecha de todo, las tres con el alto de las tarjetas de arriba (las acomoda `alinearPestanas`, que es una sola función para las tres pestañas); en pantallas angostas se apilan hacia abajo. El usuario probó antes una franja "Próximos días" y prefirió la pestaña. Abre un panel ancho. **Arriba:** título "Calendario" (sin frase explicativa: el usuario la pidió sacar), el botón **"⚙ Feriados y académico"** y dos pestañas chicas **Calendario | Vacaciones**. Dentro de "Calendario" hay un selector **Mes | Línea de tiempo** (`data-vv`, `vcal`) al lado de los botones de mes: la línea de tiempo es una forma de ver el calendario, no una pestaña. **Mes**: grilla con todo lo marcado y detalle del día. **Línea de tiempo**: barras por persona, períodos académicos arriba, rayas de feriados y rombos de fechas límite (3, 4, 6 o 12 meses). **Vacaciones**: marcar días. Los feriados y los períodos académicos **se ven siempre pintados en el calendario** y se **cargan y sacan desde el botón "⚙ Feriados y académico"** (panel flotante `#cl-aj`: lista de feriados próximos con "Ver los anteriores", lista de períodos y botones "+ Agregar"); no tienen pestaña propia porque el usuario no quiso que tuvieran protagonismo. Los clics del panel se manejan en `pan` (todo el panel), no solo en `#cl-b`. El panel usa los colores de la página (fondo claro u oscuro según el modo), no el azul de los otros paneles: el usuario pidió que no tenga fondo azul. Código en `index.html`: `initCalendario` (se llama desde `iniciar`, junto con las demás).
- Datos en la colección `calendario` de Firestore (reglas en `firestore.rules`, **hay que publicarlas a mano**): `tipo` `vac` (vacaciones de una persona, `t` = nombre), `aca` (período del calendario académico, `t` = nombre), `fer` (feriado agregado a mano) y `oculto` (un feriado de la lista base que se sacó); `d1`/`d2` son las fechas aaaa-mm-dd (inicio y fin; el feriado usa la misma).
- Los nombres de las vacaciones son cinco fijos, con un botón por persona al lado de las pestañas Calendario | Vacaciones: **Agus, Fla, Vico, Vicky, Gabi** (constante `PERSONAS_VAC` en `index.html`, en ese orden). Ya no se escribe un nombre libre. Para sumar o sacar a alguien se edita esa constante; las vacaciones ya cargadas con otro nombre se siguen viendo en el calendario general pero no tienen botón.
- Feriados de referencia: la lista `FER_BASE` (2026 y 2027) está en el código y **hay que verificarla con el calendario oficial** (puentes y traslados cambian por decreto). Para sacar uno se guarda un `oculto`; no se edita el código. Actualizar la lista cuando cambie el año.
- **Calendario académico precargado:** la lista `ACA_BASE` de `index.html` trae el calendario académico 2026 de la UCC (aprobado por el Consejo Académico el 03/12/2025; fuente: https://issuu.com/uccoficial/docs/calendario_academico_2_): períodos (clases de cada semestre, exámenes finales, recesos, cursos de ingreso), actividades que mueven gente en los campus (Puertas Abiertas, colación, Expo, Tech Camp…) y asuetos. **Los feriados no van ahí**, van en `FER_BASE`; tampoco están las fechas límite administrativas ni las misas. Cada período es `[inicio, fin, nombre]`. Para sacar uno de la lista se guarda un `oculto` con `t` = `"a:" + nombre` (los feriados sacados usan `t` vacío; `ocultos()` y `ocultosA()` los separan, y "Restaurar" restaura cada tipo por separado). Los períodos que cargan ellos a mano siguen siendo `tipo: aca` en Firestore. `acaLista()` junta la lista base con los cargados a mano. **Al empezar un año nuevo hay que cargar el calendario académico nuevo en `ACA_BASE`** (y revisar `FER_BASE`).
- La grilla también muestra las **fechas límite de las obras** (campo `limite`) para tenerlas presentes al planificar.

- **Vista Mes:** los días de feriado se pintan de rojo suave (`.cl-c.fer`) y las vacaciones se dibujan como **barras gruesas que cruzan los días**, una por persona y de un color distinto (como en Google Calendar). La grilla se arma por semanas (`.cl-wk`): las barras de cada semana ocupan carriles para no pisarse y las que siguen en la semana siguiente se cortan en el borde. Los colores por persona están en `PCOL` (se eligen por el nombre).

- **Vacaciones (pestaña Vacaciones):** se marcan **día por día** sobre 12 meses chicos que van **de noviembre a octubre** (como en la planilla de RRHH). El período se nombra por el año en que termina: "2027" = noviembre 2026 a octubre 2027 (`vanio` guarda el año en que empieza; el período actual cambia solo el 1 de noviembre y los días no usados no se pasan al siguiente). Cada persona tiene **25 días hábiles por período** (5 semanas; constante `LIM`); los fines de semana y los feriados no se pueden marcar ni cuentan. Se elige a la persona con los botones de arriba (tocar de nuevo saca la selección). El **cuadro de resumen** muestra "N de 25 días hábiles", la barra y cuántos quedan (si se pasa lo avisa, no lo bloquea) y, a la derecha, separado por una línea, el selector de período en cápsula (‹ 2027 ›) con el rótulo PERÍODO; esa línea se alinea con el borde izquierdo del botón "Feriados y académico" (`alinCard`) y el encabezado termina en el mismo borde que el contenido (`--sbw`). Los días marcados usan el color de la persona (`PCOL`) y los días en que otra persona también está de vacaciones llevan una **barrita azul** debajo del número. Sin texto de ayuda ni leyenda de fin de semana (el usuario pidió sacarlos).
- **Cómo se guardan:** un documento por persona y **año calendario** en `calendario` (`tipo` `vac`, id `v<año>-<nombre>`, campo `dias` con la lista de fechas, y `d1`/`d2` con la primera y la última, así las reglas de Firestore no cambian). Un período noviembre–octubre junta los días de dos documentos (`diasPersona(persona, desde, hasta)`); al tocar un día se guarda el documento del año de ese día. Para mostrarlas (`vacRangos`) los días se unen en barras continuas: si entre dos días marcados solo hay fines de semana o feriados, es una sola barra. Las vacaciones cargadas antes como rango (sin `dias`) se siguen mostrando y, al tocar un día de esa persona en ese año, se convierten solas al formato nuevo.

- **Feriados y calendario académico en la vista Mes:** los períodos académicos son barras de color suave con una raya a la izquierda (arriba de las barras de vacaciones, que son de color pleno); los feriados pintan el día. Para agregarlos se usa el botón "⚙ Feriados y académico" (botón "+ Agregar feriado" / "+ Agregar período"; si hay un día tocado, ese día viene cargado). Para sacar uno se usa la ✕ de esa lista o la ✕ del detalle de un día (un feriado de la lista base queda como `oculto`); el vínculo "Restaurar" vuelve a mostrar los sacados. En el detalle de un día, "Editar" en las vacaciones lleva a la pestaña Vacaciones de esa persona.

- **Calendario general:** se sacaron, a pedido del usuario, el botón "Hoy" y el desplegable "Vacaciones de todos"; la flecha › va junto a ‹, antes del título del mes (en Mes y en Línea de tiempo).

- **Panel "Feriados y académico"** (`vAjustes`): dos solapas, *Feriados* (con la cantidad de próximos) y *Calendario académico* (`ajTab`). Cada lista va agrupada por mes con el título fijo al bajar; la fecha va en un recuadro (día grande y mes) con el color del calendario (rojo para feriados, violeta para períodos), y debajo del nombre el día de la semana y cuánto falta ("En 4 días"); el próximo feriado lleva la etiqueta "Próximo". Arriba está el botón "+ Agregar feriado / período" (cambia según la solapa) y "Ver los anteriores". La × de borrar aparece solo al pasar el mouse (en celular se ve siempre). Abajo, fija, la nota de que los feriados son de referencia y el enlace "Restaurar" si hay sacados. Los períodos académicos muestran el rango y cuántos días duran.

- **Capas del calendario** (en este orden: Vacaciones, Feriados, Académico, Finalización prevista de obras): son interruptores (`.cl-cap`, color por capa en `--lc`). **Al abrir el calendario o cambiar de vista (`capasBase`): en Línea de tiempo queda prendida solo Vacaciones; en Mes, Vacaciones y Feriados.** Lo demás lo prende cada uno. En el panel de Feriados y académico, la solapa académica también muestra primero lo que viene y deja los anteriores detrás de "Ver los anteriores".
- **Alineación del encabezado:** el selector Mes | Línea de tiempo empieza en el borde izquierdo del botón "Feriados y académico" y termina en el borde derecho del contenido (`alinSw`); solo se aplica si hay lugar (si no, queda a la derecha como antes). Las pestañas laterales de arriba a la derecha (Mejoras, Minutas, Calendario) van así en pantallas anchas: Minutas y Mejoras pegadas al borde y **Calendario a su izquierda, separada** por un espacio (`alinearPestanas`).

## Botones por responsable
- A la derecha de la lista hay un botón por persona: **Agus, Fla, Vico, Vicky, Gabi** (constante `RESPONSABLES` en `index.html`). En pantallas anchas ocupan el mismo ancho que las pestañas laterales (lo calcula `alinearPestanas`). En pantallas de menos de 1440 px van en fila debajo del buscador.
- Al tocar uno se muestran todas las obras donde esa persona figura en **Responsable**, de todos los campus; tocarlo de nuevo (o la ✕ del cartel "Obras de") vuelve a Inicio (`state.quien`). No queda guardado al recargar.
- El nombre se busca como palabra suelta (`estaEtiquetado`): una obra de "Gabi y Vico" aparece en las dos personas.
- El desplegable "Responsable: todos" quedó oculto (el usuario pidió sacarlo porque ya están los botones).

## Editar y borrar comentarios
- Cada comentario (los fijos del 14/10 y 15/10, los de Martín, OT y las notas) tiene **Editar** y **Borrar**, y lo puede usar **cualquiera del equipo** (el usuario lo pidió). Borrar pregunta antes.
- No se toca el original: el cambio se guarda en `asignaciones/coms-<id de obra>`, campo `c`, como `{clave: {t: texto}}` o `{clave: {x: true}}` (clave = id del comentario, o `base-martin` / `base-ot`). Así no hizo falta cambiar `firestore.rules` y se puede recuperar lo borrado sacando esa entrada.
- La búsqueda todavía mira el texto original de los comentarios fijos.

## Columna "Fin previsto"
- La lista tiene una columna **Fin previsto** editable en cada obra. Es **el mismo campo `limite`** que la "fecha límite" del panel de seguimiento (no hay dato nuevo): sirve para el semáforo, el Calendario y la línea roja.
- Si la fecha pasó y la obra no terminó, se ve en rojo (`vencida`).
- En Planificación, además de la línea, aparece la etiqueta "Objetivo d/m" en el carril de abajo (previsto), clase `g-obj`.

## Demorada y En espera (se sacaron)

A pedido del usuario ya no se marca ni se muestra "Demorada" manual ni "En espera" (ensuciaban la lista). Los campos `demorada` y `espera` siguen en `fix()` para no perder lo que estaba cargado; no mostrarlos salvo que lo pidan.

## Modo revisión
- Botón **"Revisión: apagada / prendida"** (solo dentro de un campus o de la vista de una persona; **en el Inicio no se muestra**, pedido del usuario) (se recuerda en cada pantalla, `obras-revision`). Prendido: cada obra en curso tiene una casilla; las tildadas salen de la lista principal y van a **"✓ Revisadas"** al final. Apagado: la lista se ve como siempre.
- El tilde es compartido por el equipo (campo `revisada`; `fix()` lo conserva). **"Empezar de nuevo"** saca todos los tildes, preguntando antes. No cambia la etapa ni el conteo.
- El Inicio no muestra nada de la revisión.

## Semáforo de los bloques de campus
- `plazoBloque` en `index.html`: si la obra tiene **Fin previsto** (`limite`) manda esa fecha: pasada = demorada; faltan 7 días o menos (`AVISO_DIAS`) = por vencer; si no, en término. Sin finalización prevista se usa el plazo de la etapa (`plazo`). Las marcas manuales de demora y "En espera" no suman.
- Los bloques **no** muestran las etiquetas "N sin plazo" ni "+ N fuera del conteo" (el usuario pidió sacarlas); quedan ★ y ◆.
- Los bloques tampoco llevan el texto "Entrar →" (el usuario pidió sacarlo); se entra tocando el bloque.

## Columnas compactas (para que se lea el nombre de la obra)
- En computadora las columnas son angostas: etapas con nombre corto (`CORTAS`: "Proyecto", "Presupuesto"), "OT" en vez de "Oficina Técnica" (se guarda el nombre completo; escribir "OT" también vale), título "Lleva" y la etiqueta de campus sin la palabra "Campus". Fin previsto y Responsable se ven completos. En celular queda como antes.
- El usuario descartó un cartel flotante al pasar el mouse: no agregarlo.
- El usuario quiere ver **todo el Inicio sin bajar**: desde 1000 px de ancho los cuatro bloques van en una sola fila, y con ventanas bajas (hasta 780 px de alto) se achica el encabezado. Cualquier cosa que se agregue arriba o en los bloques tiene que seguir entrando. Los bloques tienen su alto natural (no se estiran) y hay aire arriba y abajo de ellos (pedido del usuario); debajo va el cronograma.
- Semáforo de los bloques en **círculos**, letra moderada y la **misma estructura en los cuatro** (el usuario encontró la letra muy grande y no quiso rectángulos altos).

## Fechas de obras en el Calendario (vista Mes)
- Cada día muestra **los nombres** de las obras con Fin previsto (hasta 2 y "+N más"; en celular solo el número). Al tocar el día, el detalle de abajo lista todas con su campus y la pantalla baja sola hasta él. El usuario no quería ver "Límite 1" sin saber de qué obra era. En el detalle, cada obra se puede tocar: cierra el calendario y abre su campus con el detalle desplegado y resaltado (`irAObra`).
- Tocar una fila del cronograma lleva a su detalle (`data-ircp` → `irAObra`); tocar un bloque abre el campus.
- "Limpiar filtros" y el contador "N de N obras" quedaron ocultos (el usuario pidió sacarlos). Los filtros se sacan con la ✕ de cada cartel arriba de la lista.

## Estructura de cuatro columnas (más de 1200 px)
- Tarjetas de arriba, buscador y botón de revisión se alinean con las cuatro columnas de los campus: columna 1 = Obras + Prioridad, 2 = Envergadura, 3 = Etapa, 4 = Quién lo lleva; el buscador ocupa 3 columnas y "Revisión" la cuarta. El usuario quiere **los mismos gráficos**, solo acomodados.

## Etiqueta "Nuevo"

- Dura 20 días (`DIAS_NUEVA`). Aparece sola solo en las obras cargadas desde la página a partir de `NUEVO_DESDE` (colección `obras`, campo `creado`; las anteriores no) y se puede poner o sacar con el botón dentro de la obra.
- Campo `nueva` en `asignaciones/<obraId>`: `""` según `creado`, `"aaaa-mm-dd"` puesta a mano ese día, `"no"` sacada a mano.

## Sin barra de desplazamiento

- La página no muestra su barra (`html{scrollbar-width:none}`); se baja con rueda, touchpad o teclado. En el Inicio se apretó el espacio para que entre entero, también con Revisión prendida. Con la barra visible, `#quien` quedaba más ancho que la ventana y aparecía además una barra horizontal.

## Cronograma del Inicio

- `cronogramaHtml()` va debajo de los cuatro campus: todas las obras con Fin previsto (sin Post-Venta ni las de `FUERA`), por campus. Barra desde hoy hasta la fecha (no hay fecha de inicio cargada); vencidas con rombo rojo. **Respeta las 4 columnas de los campus** (pedido del usuario): nombre en la primera, un mes por columna, de a tres meses; la fecha va a la derecha de todo (el último mes le deja lugar con `--cr-r`). Tocar una fila lleva a la obra (`irAObra`).

## Nombre de la fecha

- El campo `limite` se muestra como **"Fin previsto"** (en frases, "finalización prevista"): es la fecha en la que les gustaría terminar la obra. El usuario avisó que después va a haber una fecha de finalización **real** (todavía no existe): no confundirlas.

## Código de obra

- Cada obra tiene un casillero "Código" entre el rombo y el nombre (campo `codigo` en `asignaciones`). Las obras nuevas lo reciben solo (`proximoCodigo`: UNI / URB / CEN / RCU + el siguiente al más grande de ese campus; se guarda en `obras/<id>.codigo`); en las demás se escribe a mano, y siempre se puede corregir. El buscador también lo encuentra.

## Obra sin responsable

Si el casillero Responsable está vacío muestra "Sin asignar" en rojo suave. Es solo el `placeholder` (con CSS `:placeholder-shown`): no se guarda ningún dato.

## Nombre de la etapa "Sin comenzar"

La etapa que se guarda como `"Pendiente"` se muestra como **Sin comenzar** (función `etNom`). No cambiar el valor guardado ni las claves de `ESTADOS`: los datos ya cargados usan "Pendiente".

## Cronograma de cada persona

En la vista de una persona (botones Agus, Fla, etc.) aparece `cronogramaHtml` solo con sus obras, debajo de las listas y antes de los grupos cerrados. Tocar una fila no saca de la vista. No se muestra con Planificación abierta.

- En el Inicio ya no va el botón de Revisión: ahí el buscador ocupa las cuatro columnas.

## Volver al Inicio

Botón **"⌂ Inicio"**: en pantalla ancha (≥1440px) va en la columna de la derecha **a la altura del buscador** (`#topInicio`, lugar elegido por el usuario); en pantallas más chicas, primero entre los nombres (`.q-inicio`): limpia filtros y persona y vuelve a los cuatro campus. En el Inicio no se muestra. Reemplaza a la barra "← Todos los campus" (se sacó a pedido del usuario).

## Tamaño del encabezado

Pedido del usuario: la etiqueta "UCC · Departamento de Infraestructura Edilicia" y el título entran en la **primera columna** (borde derecho de la tarjeta Prioridad), en pantallas de más de 1200px. Diseño elegido: departamento arriba en un renglón, en mayúsculas (peso 500), y "TABLERO DE OBRAS" debajo en mayúsculas con peso 700 (no quiere la negrita 900 de antes).

- La base de "TABLERO DE OBRAS" va **al ras de la base del logo** (la etiqueta queda pegada arriba del título).

## Pestañas acostadas

Pedido del usuario: desde 1440px, **Mejoras, Minutas y Calendario** van acostadas, una debajo de la otra en el orden **Minutas, Calendario, Mejoras**, redondeadas de los cuatro lados como los botones de nombres, sin sombra y arrancando 5 px más abajo que las tarjetas (a la vista quedan parejas; el pie queda al ras), con letra de 11 px; Minutas y Mejoras no muestran numerito en la pestaña, con el ancho de la columna de nombres y repartidas en el alto de las tarjetas de arriba (clase `acostada` en `alinearPestanas`). Por debajo de 1440px siguen como antes.
