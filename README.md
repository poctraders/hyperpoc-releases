# hyperpoc — Hyperliquid para NinjaTrader 8

Opera tu cuenta de **Hyperliquid** desde los gráficos de **NinjaTrader 8**: sus mercados en el
buscador de instrumentos, sus velas en los gráficos y tus órdenes reales desde el Chart Trader.

**Descargar la última versión → [Releases](https://github.com/poctraders/hyperpoc-releases/releases/latest)**

Esta página es solo de descargas. El código fuente no está aquí: es privado.

---

## Qué te llevas

| Archivo | Qué es |
|---|---|
| `hyperpoc 0.4.7.exe` | El instalador. Sirve para **instalar, reparar y desinstalar**. Es lo único que hay que ejecutar. |
| `hyperpoc 0.4.7 - Manual.pdf` | El manual completo, 73 páginas con capturas. |
| `hyperpoc 0.4.7.zip` | Los dos anteriores juntos, más un README con las instrucciones. |

**SHA256 del instalador**

```
A31035AD4E958F81F169D88F0355D88B24DD92F3E6AF0733A6FADAE3A905860F
```

Compruébalo antes de ejecutarlo, en una ventana de comandos y en la carpeta donde lo hayas
dejado:

```
certutil -hashfile "hyperpoc 0.4.7.exe" SHA256
```

Tiene que dar exactamente ese número. Si no coincide, el archivo no es el que salió de aquí:
bórralo y vuelve a descargarlo.

---

## Antes de instalar

- Windows 10 u 11, 64 bits.
- **NinjaTrader 8** instalado y abierto al menos una vez (hasta que no lo abres no crea su
  carpeta de datos y no hay dónde instalar nada).
- Una cuenta de Hyperliquid con fondos.
- Una **API wallet** de Hyperliquid (en la web: *More → API*). Es la clave que firmará tus
  órdenes: **firma pero no puede retirar fondos**. Nunca la clave principal de tu cartera — el
  programa la detecta y se niega a guardarla.

> **Apunta la clave en el momento de crearla.** Hyperliquid la enseña una sola vez y no hay
> forma de volver a verla.

## Instalar

1. **Cierra NinjaTrader.**
2. Doble clic en `hyperpoc 0.4.7.exe`. Windows mostrará una pantalla azul porque el archivo no
   está firmado con un certificado comercial: *Más información* → *Ejecutar de todas formas*.
   Pedirá permisos de administrador **una vez**.
3. Abre NinjaTrader. Cuando pregunte si autoriza los complementos, responde **Sí**.
4. `Control Center → Hyperliquid Poctraders → Conexión → Configurar…` y mete tu cuenta.
   Pulsa **Comprobar** antes de guardar.
5. `Conexión → Conectar`.

Para **actualizar**, instala la versión nueva encima con NinjaTrader cerrado. No hay que
desinstalar nada ni volver a meter la clave.

Todo lo demás —campo por campo, ventana por ventana— está en el manual.

---

## Avisos honestos

- Esto usa **dinero real** desde el primer momento. No tiene modo de prácticas. Empieza con
  importes pequeños; Hyperliquid rechaza por debajo de 10 $.
- **No es un robot**: no decide, no entra y no sale por su cuenta.
- **No custodia tu dinero**: firma órdenes, y no puede retirar nada.
- **No deja nada corriendo.** Ni servicio, ni tarea programada, ni proceso al iniciar sesión:
  mientras no conectes, no sale ni una petición hacia Hyperliquid. A cambio no hay avisos en el
  momento — si te salta un stop de madrugada, te lo cuentan la próxima vez que conectes.
- Las API wallets de Hyperliquid **caducan**. El programa te dice cuánto les queda cada vez que
  conectas.

## Novedades de la 0.4.7

```
0.4.7 Beta  (01/12/2026)
  PROBADA CON NINJATRADER 8.1.9.1, Y TU CLAVE YA NO SE PIERDE CUANDO ACTUALIZAS NINJATRADER.

  ACTUALIZAR NINJATRADER YA NO TE OBLIGA A VOLVER A METER LA CLAVE. Las versiones 8.1.9.0 y
  8.1.9.1 de NinjaTrader se instalan RECREANDO entera su carpeta de documentos, y hyperpoc vive
  dentro: con la carpeta se iba tu configuracion, y con ella tu cuenta y tu clave de API. Habia
  que buscar la clave y volver a meterla, y si no la tenias a mano, crear una API wallet nueva.

  Ahora hyperpoc guarda una copia de tu configuracion FUERA de la carpeta de NinjaTrader, en tu
  carpeta de usuario de Windows. Despues de actualizar NinjaTrader solo tienes que volver a
  ejecutar el instalador de hyperpoc -- eso no tiene arreglo, NinjaTrader solo carga
  complementos de su propia carpeta -- y el instalador te devuelve la cuenta y la clave tal como
  estaban.

  La copia va cifrada igual que el original, y solo la puede leer tu usuario de Windows. Se hace
  sola la primera vez que esta version conecta con tu clave. Si desinstalas hyperpoc y pides que
  se borre tu configuracion, se borra tambien la copia.

  COMPROBADA CONTRA NINJATRADER 8.1.9.1. Todas las piezas de NinjaTrader de las que depende
  hyperpoc --incluidas las que no estan documentadas y que una version nueva podria cambiar sin
  avisar-- siguen en su sitio. Los 717 mercados se dan de alta con su horario de 24 horas.
```

---

© 2026 [Poctraders](https://www.poctraders.com) · [info@poctraders.com](mailto:info@poctraders.com)

NinjaTrader es una marca de NinjaTrader Group, LLC, ajena a Poctraders.

