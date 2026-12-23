# 💰 Mis finanzas

App web para llevar tus finanzas personales **sin cuentas, sin servidor y sin enviar nada a ningún lado**. Todo vive en tu propio navegador. Funciona en PC y teléfono, se puede instalar como app (PWA) y tiene un estilo sobrio con efecto *glass* en grises, con modo claro y oscuro.

<p align="center">
  <img src="./shoots/foto_1.jpg" alt="Pantalla principal" width="360">
</p>

---

## ✨ Por qué usarla

- 🔒 **Privada de verdad.** No hay cuentas, ni servidor, ni analíticas. Los datos se guardan solo en el navegador del dispositivo.
- 🔐 **PIN opcional y respaldo cifrado.** Un PIN de 4 dígitos bloquea la app, y una frase aparte cifra los respaldos (AES-GCM).
- 📴 **Funciona sin internet** una vez cargada, y se instala como app en el teléfono o la computadora.
- 🪶 **Ligera.** Un solo `index.html`, sin librerías ni dependencias.
- 🧩 **Flexible.** Tú creas tus tablas, tus conceptos y tus colores.
- 🧠 **Va más allá de anotar gastos.** Maneja deudas con tabla de pagos, inversiones con proyección, apartados para gastos fijos y un patrimonio neto que te dice cómo vas.
- 🖥️ **Todo dentro de la interfaz.** No usa `alert` ni `confirm` del navegador, así que no te saca de la pantalla completa.
- 🐣 **Fácil de empezar.** Una guía de primeros pasos, ayuda dentro de la app, letra grande y «Deshacer» al borrar.
- 🆓 **Gratis de hospedar.** Funciona en GitHub Pages.

---

## 🚀 Puesta en marcha

1. Sube estos archivos a un repositorio de GitHub:
   `index.html`, `sw.js`, `manifest.webmanifest` y los íconos (`icon.svg` y los `icon-*.png`).
2. En el repositorio entra a **Settings → Pages** y elige la rama (`main`) y la carpeta raíz (`/ (root)`).
3. Abre la dirección que te da GitHub Pages (algo como `https://tu-usuario.github.io/tu-repo/`).
4. **Instálala** (opcional, recomendado):
   - **Android / Chrome:** menú ⋮ → *Instalar aplicación* o *Agregar a pantalla de inicio*.
   - **PC / Chrome o Edge:** ícono de instalar en la barra de direcciones.

<p align="center">
  <img src="./shoots/foto_2.jpg" alt="Primeros pasos" width="320">
</p>

> ℹ️ En la carpeta del repositorio **no se guarda ningún dato personal**. Solo el código.

---

## 📖 Guía de uso

### 1. Tablas y saldo inicial

Cada **tabla** (pestaña) es una cuenta o un contexto distinto: por ejemplo «Personal», «Negocio» o «Casa». Tócala para cambiar o usa **+** para crear otra.

Con dos tablas o más aparece **⇄** para **transferir** dinero de una a otra, sin que cuente como gasto ni ingreso.

Al crear una tabla, o antes del primer movimiento, la app te pide el **saldo inicial**: con cuánto dinero arrancas en esa tabla. Cada tabla tiene el suyo.

<p align="center">
  <img src="./shoots/foto_3.jpg" alt="Pestañas y saldo inicial" width="320">
</p>

### 2. Conceptos

Los **conceptos** son las categorías de tus movimientos. Cada uno tiene un nombre, un color y un **tipo**:

| Tipo | Para qué sirve |
|------|----------------|
| **Ingreso** | Dinero que entra (sueldo, ventas…) |
| **Gasto** | Dinero que sale (renta, comida…) |
| **Ahorro** | Dinero que guardas (se comporta como una «bolsa») |
| **Apartado** | Dinero reservado para algo concreto, como la renta (también es una «bolsa») |

Se administran desde **⚙ → Conceptos**.

<p align="center">
  <img src="./shoots/foto_4.jpg" alt="Administrador de conceptos" width="320">
</p>

Cada concepto de **gasto** puede tener un **límite mensual** (opcional) que se escribe debajo de su nombre. Con límite, en Movimientos y en el Resumen aparece el presupuesto: la barra es verde, pasa a ámbar al 80% y a rojo si te pasas. Si te pasas, cuenta como punto por mejorar en el diagnóstico.

### 3. Movimientos

Toca **+** para registrar un movimiento: monto, concepto, fecha y una nota opcional. Arriba salen los conceptos que más usas, y **Guardar y otro** sirve para capturar varios seguidos. Toca cualquier movimiento de la lista para editarlo o eliminarlo. Al borrar algo aparece **Deshacer** durante 10 segundos, hasta el siguiente cambio.

Arriba puedes **filtrar por mes**. Las tarjetas de resumen cambian con el filtro:

- **Disponible**: lo que tienes libre. Con un mes seleccionado muestra el disponible al cierre de ese mes.
- **Libre tras compromisos**: tu disponible menos lo que ya tienes por pagar.
- **Te alcanza para… diarios**: lo máximo que puedes gastar por día hasta tu próximo ingreso recurrente (o fin de mes), ya descontados los pagos de aquí a esa fecha.
- **Ingresos / Gastos**: totales del periodo.
- **Ahorrado / Apartado**: saldo acumulado de tus bolsas (se pueden tocar).

<p align="center">
  <img src="./shoots/foto_5.jpg" alt="Formulario de movimiento" width="320">
  <img src="./shoots/foto_6.jpg" alt="Filtro por mes y tarjetas" width="320">
</p>

Los conceptos de gasto también se pueden marcar como **«Gasto fijo»** (renta, servicios…). Con eso, Reportes muestra cuánto del gasto fue fijo y cuánto variable, y el diagnóstico usa tus gastos fijos reales.

### 4. Bolsas: ahorro y apartados

Cada concepto de tipo **ahorro** o **apartado** funciona como una **bolsa con su propio saldo**. Si quieres bolsas separadas, crea un concepto por cada una (por ejemplo «Apartado renta» y «Fondo de emergencia»).

- **Depositar:** registra un movimiento en esa bolsa. El dinero sale de tu disponible y entra a la bolsa.
- **Retirar:** en el mismo formulario elige «Retiro». El dinero regresa a tu disponible. No te deja sacar más de lo que hay.
- **Pagar un gasto desde una bolsa:** en un gasto, elige **«Pagar desde»** y escoge la bolsa. El gasto baja el saldo de la bolsa y no tu disponible, pero sigue contando como gasto.
- **Si la bolsa no alcanza,** la app te pregunta de dónde sale el resto (tu disponible u otra bolsa) y registra un gasto por cada fuente.
- Toca las tarjetas **Ahorrado** o **Apartado** para ver el desglose por bolsa con los botones *Depositar* y *Retirar*.

<p align="center">
  <img src="./shoots/foto_7.jpg" alt="Desglose de bolsas" width="320">
  <img src="./shoots/foto_8.jpg" alt="Pagar desde una bolsa" width="320">
</p>

### 5. Pagos: préstamos, MSI, tarjetas y recurrentes

En la pestaña **Pagos** puedes llevar:

- **Préstamos** con dos métodos de cálculo:
  - *Francés*: cuota fija con tasa de interés anual.
  - *Fijo*: un interés fijo sobre el total.
- **Compras a meses sin intereses (MSI):** un préstamo con tasa 0, que puedes ligar a una tarjeta.
- **Gastos recurrentes** (renta, suscripciones, servicios…), con su frecuencia: semanal, quincenal, mensual, bimestral o anual. **+ Varios** los da de alta de un jalón.
- **Ingresos recurrentes** (sueldo semanal, mesada, aguinaldo). Aparecen como «por cobrar» y, al marcarlos cobrados, se registran como ingreso.
- **Tarjetas de crédito:** línea, día de corte y día límite de pago. Muestran tu crédito disponible, lo que debes y cuánto pagar antes de la fecha límite.
  - **Compras normales:** captúralas con **Cargar** (o en un movimiento, con «Pagar con → Tarjeta»). Cuentan como gasto en su categoría el día de la compra y todavía no bajan tu disponible.
  - **Pagar tarjeta:** liquida las cuotas de MSI que vencen antes de la fecha límite (cada una en su concepto) y lo que elijas de los cargos sin MSI. Puedes anotar intereses o recargos, la fecha y pagar desde una bolsa. El pago baja tu disponible y no se cuenta dos veces como gasto.
  - **Corte:** lo comprado hasta el día de corte se paga en la siguiente fecha límite; lo posterior queda para el otro mes. Lo que no se pague a tiempo aparece como vencido.
  - **Saldo anterior:** lo que ya debías antes de usar la app. Al pagarlo se registra como «Deudas».
- **¿Me conviene?:** antes de comprar a meses o pedir un préstamo, muestra la cuota, los intereses y cómo quedan tu flujo, tus topes y tu colchón. No guarda nada.

Cada deuda muestra su **calendario de pagos**, cuánto has pagado y cuánto falta. Marca cada pago como **pagado** con un toque.

Opciones útiles:

- **Registrar el pago como gasto** de forma automática en la tabla y concepto que elijas.
- **Pagar desde** una bolsa (por ejemplo, la renta desde «Apartado renta»).
- **Abonos extra** a un préstamo, para *acortar el plazo* o *bajar la cuota*. La app recalcula el calendario.
- **Al marcar un pago, la app pregunta el monto.** En recurrentes (luz, agua…) lo recuerda del mes anterior y lo puedes cambiar. Además hay un campo de **cargo extra** (recargo por retraso, comisión): se registra como gasto en «Gastos financieros» y no baja la deuda.
- **Estrategia:** el botón «Estrategia» ordena tus préstamos por prioridad (mayor tasa o menor saldo), muestra los intereses que te faltan por pagar y simula qué pasaría con un abono: cuántos pagos te ahorras y cuántos intereses. Es solo una simulación y no cambia tus datos.
- Deshacer un pago también quita el gasto que generó, con su cargo extra.

<p align="center">
  <img src="./shoots/foto_9.jpg" alt="Lista de deudas" width="320">
  <img src="./shoots/foto_10.jpg" alt="Calendario de pagos de un préstamo" width="320">
</p>

### 6. Compromisos (lo pendiente de pagar)

La barra **«Pendiente de pagar»** suma lo que vence en los próximos días (7, 15 o 30, configurable desde **⚙ → Compromisos**). Tócala para ver el detalle, avisar de lo vencido y marcar pagos directamente.

<p align="center">
  <img src="./shoots/foto_11.jpg" alt="Barra de compromisos abierta" width="320">
</p>

### 7. Inversiones

En la pestaña **Inversiones** registras cada inversión con sus aportaciones y retiros, y escribes el **valor actual** cuando quieras actualizarlo. La app calcula:

- **Aportaciones y retiros** que salen de tu disponible o de una bolsa (o de ninguna). No cuentan como gasto ni ingreso.
- Ganancia y rendimiento.
- **Historial de valor:** cada vez que actualizas el valor se guarda con su fecha. Ves la gráfica y la ganancia entre registros, descontando lo que aportaste o retiraste en ese lapso.
- **Rendimiento real**, descontando la inflación.
- **Proyección** a varios años con tres escenarios, aportación mensual y gráfica.

<p align="center">
  <img src="./shoots/foto_12.jpg" alt="Inversiones y proyección" width="320">
</p>

### 7.1 Metas

En la pestaña **Inversiones**, la sección **Metas** te deja fijar un objetivo y ver su avance con una barra. El avance se mide con una bolsa de ahorro o apartado, con una inversión (por ejemplo, el retiro) o con tu **colchón**, en meses de gasto (por ejemplo, 6 meses de fondo de emergencia). Puedes medir la meta en pesos o en **meses de ingreso** (por ejemplo, 120 meses para el retiro, que son 10 años de tu ingreso promedio). Si la pones en pesos y fijas fecha límite, la app calcula cuánto aportar al mes. Las metas también salen en el Resumen.

Al borrar un movimiento que pertenece a un pago, ese pago se desmarca y vuelve a aparecer pendiente. Al pagar o cobrar puedes cambiar la fecha.

La app te recuerda hacer un respaldo si pasan 7 días sin uno.

- **Buscar y filtrar:** busca por nota, concepto, tarjeta o monto, o filtra por concepto. Respeta el mes elegido.
- **Repetir:** abre un movimiento y toca **Repetir** para crear otro igual con la fecha de hoy.
- **Conciliar saldo** (⚙): escribe cuánto dinero hay en realidad y la app registra la diferencia como un ajuste, que no cuenta como ingreso ni gasto.
- **Cierre de mes** (Resumen → Cierre de mes): compara con el mes anterior, muestra qué subió y qué mejoró y propone qué revisar. Se puede imprimir o guardar en PDF.

### 8. Patrimonio neto

El número grande y metálico en la parte superior es tu **patrimonio neto**: efectivo, inversiones y bienes, menos las deudas. Su color indica qué tan sana va tu situación:

| Color | Significado |
|-------|-------------|
| 🥇 **Oro** | Flujo positivo, cubres tus compromisos y tu rendimiento real es positivo |
| 🥈 **Plata** | Neutral, o con poco historial para juzgar |
| 🥉 **Bronce** | Gastas más de lo que ingresas, o tu efectivo no cubre lo pendiente |
| 🟤 **Óxido** | Patrimonio negativo |

Tócalo para ver el **desglose** y la gráfica de su evolución mes a mes (nominal y real). Con poco historial, la app avisa que el color aún no es concluyente.

En **Me deben y dinero de terceros** (pestaña Inversiones) registras lo que te deben (suma al patrimonio) y el dinero ajeno que tienes guardado (se resta). El desglose también muestra cuántos meses de gasto y de ingreso cubre tu colchón.

En **Bienes** puedes sumar a mano lo que tienes (casa, coche, equipo…) para que cuente en el patrimonio.

<p align="center">
  <img src="./shoots/foto_13.jpg" alt="Patrimonio neto" width="320">
  <img src="./shoots/foto_14.jpg" alt="Desglose del patrimonio" width="320">
</p>

### 9. Resumen del mes

El botón **Resumen**, arriba junto al engrane, abre una carátula del mes que elijas: ingreso, gasto, cuotas de préstamos y MSI, saldo del mes, colchón y liquidez menos deuda. Debajo trae la gráfica de ingreso contra gasto de 6 meses, tus mayores gastos con su comparación, los topes y lo que viene en los próximos 30 días.

**Diagnóstico.** El Resumen incluye una lectura de tus fortalezas y puntos por mejorar, con semáforo, a partir del promedio de tus últimos 3 meses completos. Si algo está en rojo, aparece un aviso en la pantalla principal. Son referencias generales, no un consejo financiero:

| Indicador | Verde | Regular | Por mejorar |
|-----------|-------|---------|-------------|
| Tasa de ahorro | meta de ahorro (20% por defecto) o más | mitad de la meta o más | menos |
| Deuda contra ingreso | dentro del tope (30% por defecto) | hasta 30% por encima del tope | más |
| Colchón | 3 meses o más (editable) | de la mitad a la referencia | menos de la mitad |
| Uso de tarjetas | hasta 30% (editable) | hasta el doble | más |
| Gastos fijos contra ingreso | hasta 35% (editable) | hasta 30% por encima | más |
| MSI contra ingreso | hasta 10% (editable) | hasta 50% por encima | más |
| Tendencia del gasto | igual o menos | hasta 10% más | más de 10% más |

Todos los topes y umbrales se configuran en ⚙ → Topes y umbrales. El indicador de MSI solo aparece si tienes compras a meses.

El Resumen también trae **Lo que te cuestan las deudas**: los intereses pagados en el año, los cargos extra y gastos financieros, y los intereses que aún te faltan por pagar.

### 10. Reportes y calendario

Desde el menú ⚙:

- **Dónde más gastas:** en Movimientos aparece una tarjeta con tus 3 categorías de mayor gasto del mes, su porcentaje y cuánto subieron o bajaron contra el mes anterior.
- **Reportes:** ingreso contra gasto por mes (gráfica y tabla con total y promedio), gastos por categoría con porcentaje (año completo o un mes) y una tabla de detalle por mes. También los pagos fijos, préstamos y MSI mes a mes, con lo que falta del año en gris.
- **Calendario de pagos:** vista mensual con tus pagos, cobros, fechas de corte y límite de pago de tarjetas, y el total del mes. **Recordatorios en mi teléfono** descarga un archivo `.ics` con los pagos de los próximos 12 meses (sin montos) para tu calendario.

### 11. El menú ⚙

<p align="center">
  <img src="./shoots/foto_15.jpg" alt="Menú de ajustes" width="320">
</p>

| Opción | Qué hace |
|--------|----------|
| Pantalla completa | Alterna el modo de pantalla completa |
| Modo claro / oscuro | Cambia el tema |
| Letra grande | Agranda toda la app |
| Transferir entre tablas | Mueve dinero sin contarlo como gasto ni ingreso |
| Ayuda | Preguntas frecuentes y primeros pasos |
| Conceptos (categorías) | Administra tus categorías |
| Reportes | Ingreso contra gasto y gastos por categoría |
| Calendario de pagos | Pagos, cobros y fechas de tarjeta por mes |
| Topes y umbrales | Tope de deuda, meta de ahorro y umbrales del diagnóstico |
| Compromisos: próximos N días | Cambia entre 7, 15 y 30 días |
| Poner / Cambiar / Quitar PIN | Administra el PIN de acceso |
| Bloqueo automático | Minutos sin uso para volver a pedir el PIN |
| Bloquear ahora | Vuelve a pedir el PIN al momento |
| Exportar a Excel (CSV) | Descarga los movimientos de todas las tablas (sin cifrar) |
| Crear respaldo | Descarga un archivo `.json` (cifrado con tu frase) |
| Restaurar respaldo | Reemplaza los datos con los de un respaldo |
| Deshacer la restauración | Vuelve a los datos de antes de restaurar |
| Frase del respaldo | Pone o cambia la frase que cifra los respaldos |

---

## 🔐 Seguridad y privacidad

- **Los datos solo viven en tu navegador** (IndexedDB con una copia en `localStorage`). No se envían a ningún servidor.
- **PIN de acceso (opcional):** 4 dígitos. Se pide al abrir la app y tras 5 minutos sin usarla (se cambia en ⚙ a 1, 15 o nunca). A los 5 intentos fallidos hay una espera de 30 segundos, que se duplica con cada fallo hasta 15 minutos y no se reinicia al recargar.
- **Respaldo cifrado con frase:** la frase es aparte del PIN y tiene 10 caracteres o más. Cifra con AES-GCM (llave derivada con PBKDF2, 600,000 iteraciones). El PIN no viaja en el respaldo: es de cada dispositivo.
- **Respaldos anteriores:** los que se crearon con PIN se siguen abriendo con ese PIN.
- **Restaurar con red:** el archivo se revisa antes de usarse y los datos anteriores quedan guardados. ⚙ → *Deshacer la restauración* los recupera.
- **Una pestaña a la vez:** si abres la app en otra pestaña, la anterior se detiene para no pisar datos.
- **Aviso si no se puede guardar**, con opción de respaldar en ese momento.
- **Sin conexiones a otros sitios:** una política del navegador (CSP) impide que la app cargue o consulte datos de otros dominios.

<p align="center">
  <img src="./shoots/foto_16.jpg" alt="Pantalla de bloqueo" width="320">
</p>

**Alcances honestos:**

- El PIN es un **candado de pantalla para evitar curiosos**, no un cifrado de los datos guardados en el navegador. Alguien con conocimientos técnicos y acceso a un equipo desbloqueado podría verlos.
- **Si olvidas la frase, ese respaldo no se puede recuperar.** Mientras tengas la app abierta puedes poner otra y hacer un respaldo nuevo.
- Todo lo publicado en el mismo `usuario.github.io` comparte almacén del navegador. Para aislar la app, publícala en una cuenta u organización propia.

---

## 💡 Recomendaciones

- 💾 **Haz respaldos con frecuencia.** Si borras los datos del sitio o desinstalas el navegador, pierdes la información. El respaldo en `.json` es tu seguro. Guárdalo en un lugar distinto al dispositivo.
- 🔐 **Haz tus respaldos con frase** para que el archivo salga cifrado. Sin ella son texto plano.
- 🏷️ **Usa apodos, no datos reales.** Nombres como «Tarjeta azul» o «Cuenta nómina» son suficientes. Evita números de cuenta, CLABE, identificaciones o nombres completos en conceptos y notas.
- 📱 **Cada dispositivo tiene sus propios datos.** No hay sincronización. Para pasar la información de un dispositivo a otro, usa un respaldo.
- 🪣 **Un concepto por bolsa.** Si apartas para la renta, crea «Apartado renta» y vincúlalo a la deuda con «Pagar desde».
- 🗓️ **Registra el saldo inicial correcto** de cada tabla; de ahí parte todo lo demás.
- 📈 **Actualiza el valor de tus inversiones** de vez en cuando para que el patrimonio sea fiel.
- 🔁 **Después de actualizar la app,** recarga la página (o ciérrala y ábrela) para tomar la versión nueva.

---

## 🛠️ Detalles técnicos

- HTML, CSS y JavaScript sin dependencias. Los gráficos son SVG hechos a mano.
- PWA: `manifest.webmanifest` y un Service Worker (`sw.js`) con estrategia *red primero, caché como respaldo*; solo guarda en caché respuestas correctas del mismo origen.
- Almacenamiento: IndexedDB con espejo en `localStorage`.
- Cifrado: Web Crypto API (AES-GCM + PBKDF2-SHA256). Requiere HTTPS o `localhost`.

```
.
├── index.html
├── sw.js
├── manifest.webmanifest
├── icon.svg
├── icon-180.png, icon-192.png, icon-512.png, icon-mask.png
├── README.md
└── shoots/
    └── foto_1.jpg … foto_16.jpg
```

---

## ⚠️ Aviso

Esta herramienta es un apoyo para organizar tus cuentas y **no sustituye el consejo de un profesional financiero**. Las proyecciones son estimaciones basadas en los datos que tú capturas.
