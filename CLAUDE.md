# Monitor de cotizaciones del dólar

Monitor personal que sigue las cotizaciones del dólar en Argentina, avisa por
WhatsApp cuando alguna se mueve, y publica un tablero que compara el rendimiento
de una posición en pesos (FCI money market) contra dolarizarse.

Corre en GitHub Actions y se publica con GitHub Pages en
https://melchiondo.github.io/DolarMonitorWhatsapp/

**Costo: cero.** Es un requisito del proyecto, no una casualidad. Cualquier
cambio que introduzca un servicio pago hay que consultarlo antes.

## Cómo está armado

- `DolarMonitor.java` — todo el programa, un solo archivo, **sin dependencias
  externas**. Usa `java.net.http` (incluido en el JDK) y parsea JSON con
  expresiones regulares. No agregar Maven, Gradle ni librerías: la simplicidad
  de compilar con un `javac` suelto es deliberada.
- `.github/workflows/monitor.yml` — el cron y el loop.
- `ultimo_valor.json` — valor de **referencia** de cada cotización.
- `historial.json` — últimos cambios detectados.
- `serie.json` — un punto por día, alimenta el gráfico.
- `inflacion.json` — IPC mensual del INDEC, **cargado a mano**. Los meses en
  `null` usan `IPC_ESTIMADO`.
- `docs/index.html` — la página, **generada por el Java en cada corrida**.
  No editarla a mano: se pisa sola.

## Decisiones que NO hay que deshacer

Cada una está acá porque costó un bug o una medición. Si hay que cambiarlas,
que sea a propósito.

### 1. El cron es de baja frecuencia con loop interno

GitHub **no cumple** los cron de alta frecuencia. Con `*/10` medimos 9 corridas
programadas en 11 horas (deberían haber sido 66): bajo carga los retrasa o los
saltea sin ningún error visible.

Por eso cada corrida se queda viva ~50 minutos chequeando internamente cada 5
(`ITERACIONES` × `INTERVALO_SEG`), y alcanza con que GitHub acierte un disparo
por hora. El `concurrency` evita que dos corridas se pisen al pushear.

**No volver a un cron `*/5` o `*/10` sin loop.** Parece más simple y es peor.

Ni siquiera un disparo por hora está garantizado: entre el 26/09 y el 06/10
GitHub ejecutó 4 a 6 corridas por día de unos 30 disparos programados, con
huecos de hasta 9 horas en horario de mercado. Por eso, en días hábiles de
10 a 20 (hora AR), el último paso del workflow **encadena** la corrida
siguiente con `gh workflow run` (`workflow_dispatch` es el único evento que
el `GITHUB_TOKEN` puede disparar; requiere `actions: write`). El cron queda
como red de seguridad si la cadena se corta, y usa minutos 7/37/17 en vez
de la hora en punto, que es cuando GitHub más saltea.

### 2. Todo lo que escribe JSON o SVG usa `Locale.ROOT`

El locale argentino formatea `1234.56` como `1234,56`. Eso rompe dos cosas
distintas, y las dos ya pasaron:

- **JSON**: `{"valor": 1234,56}` es inválido y `Double.parseDouble` falla al
  releerlo. El monitor se rompe solo a la siguiente corrida.
- **Coordenadas SVG**: `cy="150,6"` no se interpreta como número y el gráfico
  no renderiza.

Para eso está el helper `coord()`. Regla: **números que lee una máquina van con
`Locale.ROOT`; números que lee una persona van con `LOCALE_AR`.** Nunca mezclar
en el mismo `String.format`.

### 3. La referencia de cada cotización solo avanza cuando ESA cotización avisó

En `ultimo_valor.json` el campo `valor` es el último valor **notificado**, no el
valor vivo. Si la referencia avanzara en cada corrida, una suba de a $0,30 nunca
acumularía hasta el umbral de $1 y el monitor quedaría ciego a los movimientos
lentos.

La página muestra los valores vivos; el archivo guarda las referencias. Que
difieran es correcto.

### 4. El `git add` del workflow lleva `|| true`

Si la API de dolarapi falla, algún archivo puede no existir y `git add` tira
`pathspec did not match`, haciendo fallar el paso entero. El `2>/dev/null || true`
deja que la corrida siga y reintente en el próximo ciclo.

Lo mismo con el `git pull --rebase`, pero ahí `|| true` **no alcanza**: si el
rebase choca, el repo queda a mitad de rebase y todos los chequeos siguientes
de esa corrida (que dura ~50 min) fallan sin subir nada. Por eso, si el pull
falla, se hace `git rebase --abort` y se reintenta en el próximo ciclo. Con el
loop corriendo muchas horas por día mientras se pushean cambios de código desde
afuera, **no sacar ese `--abort`**.

### 5. Banda muerta de 0,25 puntos en el cruce de la carrera

La alerta de "se dio vuelta la carrera" solo dispara cuando la ventaja supera
±0,25 puntos porcentuales (`BANDA_CRUCE`). Sin eso, cada oscilación alrededor
del empate mandaría un WhatsApp.

### 6. Un solo WhatsApp por corrida

Si se mueven varias cotizaciones a la vez, van todas en un mensaje. No mandar
siete mensajes seguidos.

### 7. Las alertas son simétricas

`superaUmbral()` usa `Math.abs()`: una baja de $12 avisa igual que una suba de
$12. Solo cambia la flecha (▲ / ▼). No hace falta "agregar" alertas de bajada.

### 8. Las cotizaciones nuevas no avisan

La primera vez que se ve una cotización se guarda sin notificar, para que el
primer arranque no dispare una ráfaga de siete alertas.

### 9. La inflación se prorratea por días

La fecha de referencia casi nunca cae un día 1. En `calcularReal()` cada mes
aporta `(1 + ipc) ^ (días cubiertos / días del mes)`, igual que el carry, que
también se cuenta por días. Contar meses enteros inflaría el primer y el
último mes y desalinearía las dos carreras.

### 10. WhatsApp va por la Cloud API oficial de Meta, solo con texto libre

CallMeBot pasó a un plan "demo" con cupo: agrega "I need your support" al
mensaje y, al llegar a 0, deja de entregar. Además se comía el `$1` de
`$1.567,60`. Desde 11/2026 el envío va por la WhatsApp Cloud API de Meta
(`notificarMeta()`); CallMeBot queda solo como respaldo si `WHATSAPP_TOKEN`
está vacío.

Costo cero depende de dos cosas, **no romperlas**:

- **Nunca mandar plantillas** (templates). Se cobran desde la primera. El
  texto libre es gratis dentro de la ventana de 24 h que abre un mensaje del
  dueño al bot (hasta 1.000 por mes; se mandan unos 200).
- **No cargar medio de pago en Meta.** Sin tarjeta, Meta no puede cobrar:
  pasado el límite deja de entregar.

Con la ventana cerrada Meta responde 200 igual y descarta el mensaje después
(error 131047, solo visible por webhook). Por eso el dueño tiene que escribirle
al bot una vez por día; lo ideal es automatizarlo desde su celular.

## Configuración

Todo vive en el `env:` del workflow, **no hardcodeado en el Java** (el Java solo
tiene defaults que coinciden con los valores actuales):

| Variable | Qué es |
|---|---|
| `WHATSAPP_TOKEN` | Secret. Token permanente (system user) de Meta |
| `WHATSAPP_PHONE_ID` | Secret. Phone number ID del número que envía |
| `WHATSAPP_TO` | Secret. Número del dueño, con código de país y sin `+` |
| `UMBRAL_PESOS` | Variación mínima en $ para avisar |
| `UMBRAL_PORCENTAJE` | Variación mínima en % (0 = desactivado) |
| `CAMPO` | `venta` o `compra` |
| `CASAS` | Cotizaciones a seguir (vacío = todas) |
| `CASAS_DESTACADAS` | Van primero en el WhatsApp, con 🚨 y en negrita |
| `TNA_PESOS` | TNA del FCI si `TASAS_PESOS` está vacío |
| `TASAS_PESOS` | Tramos de TNA del FCI (`dd/MM/yyyy:tna,...`). **Agregar un tramo cuando cambie la tasa** |
| `FECHA_REFERENCIA` | Fecha de entrada a la posición (dd/MM/yyyy) |
| `VALOR_REFERENCIA` | Cotización de ese día |
| `CASA_REFERENCIA` | Contra qué cotización se mide la carrera |
| `IPC_ESTIMADO` | IPC mensual (%) para los meses sin dato en `inflacion.json` |
| `DOLARIZACION_*` | Compra de dólares ya hecha: `FECHA`, `PRECIO` efectivo, `TASA_USD` y `VENCIMIENTO`. Vacío = no se muestra |

**Nunca poner montos en el repo ni en la página**: es pública. Solo tasas,
fechas y precios. Las cuentas con montos se hacen fuera del monitor.

Si el dueño pasa a dolarizar vía MEP en vez de oficial, hay que cambiar
`CASA_REFERENCIA` a `bolsa` **y** ajustar `VALOR_REFERENCIA` al MEP de la fecha
de entrada. Medir contra una cotización que no se opera da una carrera que no
es la real.

## Alcance del tablero

El tablero es un **marcador, no un pronóstico**: dice quién viene ganando la
carrera hasta hoy, no anticipa saltos. No contempla costos de entrada y salida
ni situación impositiva. La página lleva ese aviso al pie y **no hay que
sacarlo**. Tampoco convertir el proyecto en algo que emita recomendaciones de
compra o venta.

## Cómo probar un cambio

Compilar siempre antes de commitear:

```bash
javac -d build DolarMonitor.java
```

Para probar la lógica sin pegarle a la API real, reemplazar temporalmente
`obtenerCotizacionesJson()` por una lectura de archivo y correr escenarios con
JSON de prueba. Vale la pena cubrir: cotización nueva, sin cambios, suba, baja,
varias a la vez, y acumulación de variaciones chicas bajo el umbral.

Si se toca la página o el gráfico, **abrirla en un navegador y mirarla**. El bug
de las comas decimales en el SVG compilaba perfecto y pasaba todos los chequeos
de sintaxis: solo se vio al renderizar.

## Incidentes ya investigados

- **05/10/2026, corrida 37372251632 en rojo**: fue infraestructura de GitHub,
  no el código. El job nunca consiguió runner ("The job was not acquired by
  Runner of type hosted even after multiple attempts"), no ejecutó ningún paso
  y se canceló a los 15 minutos. La corrida siguiente salió verde.

## Nota sobre el trabajo en paralelo

Este proyecto se edita desde dos lugares: Claude Code en VSCode y una
conversación de Claude que escribe archivos directamente en el disco. **Leer el
estado actual del archivo antes de reescribirlo**, porque puede tener cambios
del otro lado que no conviene pisar.
