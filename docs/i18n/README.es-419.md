<a id="aviso-versao-0-12-1"></a>

> [!WARNING]
> ⚠️ **Aviso sobre la versión 0.12.1** — estamos investigando un problema en la 0.12.1. No descargues ni uses la 0.12.1 por ahora. Las descargas de la **[0.11.0](https://github.com/dovalexyz/NyxCord/releases/latest/download/NyxCord-Setup.exe) y versiones anteriores están de vuelta**. Después de instalar la 0.11.0, desactiva las actualizaciones automáticas en **Ajustes > Acerca de**, apagando **Actualizar automáticamente**.

<div align="center">

[Português (Brasil)](../../README.md) · [English (US)](../../README.en-US.md) · [English (UK)](README.en-GB.md) · [Español (España)](README.es-ES.md) · **Español (Latinoamérica)** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [Български](README.bg.md) · [Čeština](README.cs.md) · [Dansk](README.da.md) · [Ελληνικά](README.el.md) · [Suomi](README.fi.md) · [हिन्दी](README.hi.md) · [Hrvatski](README.hr.md) · [Magyar](README.hu.md) · [Bahasa Indonesia](README.id.md) · [Lietuvių](README.lt.md) · [Norsk](README.no.md) · [Română](README.ro.md) · [Svenska](README.sv-SE.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md)

</div>
<div align="center">

<img src="../../assets/logo.png" alt="Logo de NyxCord" width="180">

# NyxCord

**Discord a tu manera: cápsulas de vidrio, neón morado y animación en todo — ligero de verdad.**

[![Versión 0.11.0](https://img.shields.io/badge/versi%C3%B3n-0.11.0-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licencia PolyForm Noncommercial](https://img.shields.io/badge/licencia-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](../../LICENSE)
[![Windows 10/11](https://img.shields.io/badge/Windows%2010%2F11-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM ligera](https://img.shields.io/badge/RAM-decenas%20de%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![🌐 Website](https://img.shields.io/badge/%F0%9F%8C%90%20Website-8B3DFF?style=for-the-badge)](https://dovalexyz.github.io/NyxCord-Website/)
[![💬 Discord](https://img.shields.io/badge/%F0%9F%92%AC%20Discord-3D00A8?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/cRHD6FtTdC)
</div>

> [!NOTE]
> **⚠️ Aviso sobre el rendimiento**
>
> La versión actual de NyxCord puede pesar un poco más por los efectos de vidrio real de **rust-glass**, pero sigue siendo más liviana que el Discord original. Pronto —y no va a tardar mucho— lanzaremos **NyxCord Lite**, una versión optimizada al máximo para quienes priorizan el rendimiento. Será menos bonita y estilosa, pero estará hecha para funcionar lo más liviana posible.

## 📸 Vistas previas

🎨 **Personalízalo a tu manera: el tema, los colores y la interfaz los eliges tú.**

<div align="center">

<h3>Pantalla de inicio</h3>

<img src="../../assets/preview/tela-inicial.png" alt="NyxCord — Pantalla de inicio" width="100%">

<h3>Servidor</h3>

<img src="../../assets/preview/servidor.png" alt="NyxCord — Servidor" width="100%">

<h3>Configuración</h3>

<img src="../../assets/preview/configuracoes.png" alt="NyxCord — Configuración" width="100%">

<h3>Planeta 3D</h3>

<p><em>🌍 Tus servidores orbitando un planeta 3D que giras con el mouse: haz clic en un servidor y mira los canales con mensajes nuevos.</em></p>

<img src="../../assets/preview/planeta-3d.png" alt="NyxCord — Planeta 3D" width="100%">

<h3>Tienda de temas</h3>

<p><em>🎨 Tienda de temas: elige un aspecto y aplícalo al instante, con un clic: todo NyxCord cambia de cara.</em></p>

<img src="../../assets/preview/loja-de-temas.png" alt="NyxCord — Tienda de temas" width="100%">

<h3>Ejemplo de tema predeterminado</h3>

<img src="../../assets/preview/tema-padrao.png" alt="NyxCord — Ejemplo de tema predeterminado" width="100%">

</div>

---


Cliente nativo de Discord escrito en Rust, ligero, rápido y con diseño propio:
cápsulas de vidrio, esquinas redondeadas, neón personalizable y animación en
todo, sin volverse una carga para la computadora. En reposo, NyxCord casi no consume
procesador y se mantiene en decenas de MB de RAM.

> El código fuente se publicará en este repositorio muy pronto. Por ahora,
> esta página documenta lo que NyxCord ya tiene.

> 🪟 **Windows 10/11 for now**

## Aviso importante

NyxCord es un cliente **no oficial** y no tiene ninguna relación con
Discord Inc. Usar clientes no oficiales puede violar los Términos de Servicio de
Discord y puede resultar en restricción o baneo de la cuenta. Úsalo bajo tu
propia responsabilidad.

El proyecto es gratuito y sin fines comerciales (mira la [licencia](../../LICENSE)).
Las funciones pagadas de Discord, como Nitro, las sigue vendiendo
Discord: cualquier botón de compra lleva al sitio oficial, no se cobra nada
dentro de NyxCord.

## Qué tiene NyxCord

### Diseño y personalización

- Interfaz propia en **cápsulas de vidrio** con blur, servidores en
  horizontal arriba y **pestañas estilo navegador** (ícono, título y X en cada
  pestaña, con botón "+" para abrir una nueva).
- **Estilo iOS 28**: la opción de vidrio de la interfaz, separada del diseño.
- Temas blanco, gris, oscuro, Onyx y Violet aplicados en todo el cliente,
  temas de colores y **creador de temas personalizados** con hasta 10 colores en
  circulitos, degradado con dirección diagonal, vertical u horizontal y color
  máximo de verdad (el negro es `#000` de verdad).
- **Imagen de fondo** separada para Configuración y para la pantalla de inicio
  (acepta hasta 8K, con aviso de máximo recomendado de 4K).
- Color de las cápsulas automático según el tema o manual, **neón en los bordes** con color, modo RGB e intensidad de 0 a 200 %, y transparencia y desenfoque simplificados: solo tres controles — Transparencia, Desenfoque del fondo y Margen de las cápsulas.
- Unas 10 formas de ícono de servidor y **66 variantes de ícono de la
  aplicación** (predeterminado, colores, banderas de países, emojis y más).
- **Fuentes personalizadas**: fuentes de Windows e importación de archivo de
  fuente, además de color personalizado de los textos.
- Pop-ups en cápsula de vidrio, barra de desplazamiento según el tema, caja de
  texto muy redonda y contraste claro entre canal leído y no leído.
- Inicio de sesión con visual propio morado oscuro sobre la página oficial de inicio de sesión de
  Discord (formulario, QR, captcha y MFA intactos).
- Guardar y cargar apariencia y diseño en un archivo, para llevar tu estilo
  a otra PC.

### Editor de diseños ("Mover diseños")

- Selecciona cualquier cápsula o tarjeta y mueve, redimensiona y cambia el color de
  esa pieza en vivo, con panel de edición en el centro de la pantalla.
- Mover desplaza el dibujo **y** el área clicable juntas; la pieza queda anclada en la
  proporción correcta y no desaparece al cambiar zoom o margen.
- Sirve para pantalla de inicio, Configuración, perfil, servidor y pop-ups
  principales. Atajo: `Ctrl+Shift+L`.

### Movimiento y animación

- Efecto **wobbly** estilo compiz en ventanas y cápsulas, con interruptor propio.
- Animaciones suaves al cambiar de pantalla, pestaña y cuenta, que siguen fluidas
  incluso con clics rápidos.
- Opción de quitar todas las animaciones para quien prefiera todo seco.

### Funciones del día a día

- **Favoritos sin límite** (opción "Romper límite de favoritos", solo local):
  fija personas, canales y llamadas; un DM fijado puede subir y bajar en la lista.
- **Cambio rápido de cuenta** en su propia cápsula, incluso haciendo scroll
  sobre ella, con tarjeta de notificación de DM y menciones de las otras cuentas.
- Mensajes enviados **a la derecha**, estilo mensajero, con foto, apodo, etiqueta de
  servidor y hora alineados (interruptor en Apariencia).
- La flecha hacia abajo en el chat recupera el último mensaje que enviaste.
- Silenciar un servidor con un clic, Configuración del servidor directo con
  clic izquierdo y bandeja de entrada con el diseño NyxCord.
- Sonido "bloop" al hacer clic, con importar sonido personalizado.
- **Visor de procesos** rediseñado, con Modo simple y Modo nerd.
- Modo de prueba de aplicaciones en Desarrollador (pega el ID y confirma).
- Easter eggs escondidos para quien haga clic de más en el logo o escriba la
  palabra correcta.

### Voz y mensajes

- **Fake Voice nativo**: Fake Mute y Fake Deafen juntos y sincronizados en los
  pop-ups del micrófono y de los audífonos, con tutorial en Configuración y atajo
  opcional.
- **Fake Message**: edita la apariencia de un mensaje solo en tu pantalla, sin
  enviar nada a Discord.

### Idiomas

- Las funciones nuevas nacen traducidas a **todos los idiomas de la aplicación**
  en la misma versión, siguiendo el idioma configurado en la cuenta. El portugués
  brasileño es el idioma de origen del proyecto.

## Historial de versiones

- **0.2** — Nace NyxCord: nombre, logo y ejecutable propios, pestañas estilo
  navegador, servidores en horizontal, tema Violet e insignias locales.
- **0.3** — Vidrio en Configuración y diseño NyxCord en cápsulas.
- **0.4** — Temas, imagen de fondo, blur y neón regulables, caja de texto en
  píldora, pop-ups en cápsula y creador de temas de colores.
- **0.5** — Fondos separados, margen predeterminado de 14px, Amigos en tres cápsulas,
  color y degradado de las cápsulas, formas de ícono de servidor, neón RGB, cambio
  rápido de cuenta y favoritos locales sin límite.
- **0.6** — Editor de diseños, color completo en el tema personalizado, botón
  Pegar, bandeja de entrada, encabezados redondeados, contraste de canal leído y
  visor de procesos.
- **0.7** — Fake Voice nativo, Fake Message, fuentes personalizadas, color
  personalizado de textos, 66 variantes de ícono de la aplicación, intensidad del
  neón de 0 a 200 % y transparencias separadas de Card y Pop-Up.
- **0.8** — Neón RGB en todos los neones, circulito de notificación delante del
  neón, encabezado de servidor redondeado, Music Workspace con YouTube, bloop
  al hacer clic, guardar/cargar apariencia y diseño, mensajes a la derecha,
  notificaciones de otras cuentas, íconos de banderas de 202 países y
  territorios, vidrio renombrado a "Estilo iOS 28" y animación wobbly.
- **0.9.1** — Interfaz completamente nueva, panel de Rich Presence, actualizaciones dentro de la aplicación e instalador en 32 idiomas.
- **0.10.0** — Music Workspace eliminado por completo (la música pasa a la aplicación separada **NyxSong**, próximamente); el chat ya no salta hacia arriba ni se congela; las personalizaciones ahora se guardan bien; las ventanas emergentes de novedades aparecen solo una vez; transparencia y desenfoque simplificados (tres controles); actualizaciones automáticas opcionales que descargan el ejecutable suelto (interruptor en Acerca de); iniciar con Windows.
- **0.12.1** — Reproductor de música de la actividad (buscar, siguiente/anterior, pausar y copiar enlace); burbuja **Importante** para menciones; línea de tiempo y medios de la conversación; **Planeta 3D** con tus servidores en órbita; **tienda de temas** con aplicación inmediata; editor de fotos en adjuntos; actividad personalizada con logo oficial y modo Prueba sin ID; guardar diseño solo con el nombre elegido; chat vacío, cierre al responder, morado fijo en temas y silencio directo permanente corregidos; la cápsula se convirtió en tarjeta.
- **0.11.0** — Reproductor de música de la actividad (buscar, siguiente/anterior, pausar y copiar enlace); burbuja **Importante** para menciones; línea de tiempo y medios de la conversación; **Planeta 3D** con tus servidores en órbita; **tienda de temas** con aplicación inmediata; editor de fotos en adjuntos; actividad personalizada con logo oficial y modo Prueba sin ID; guardar diseño solo con el nombre elegido; chat vacío, cierre al responder, morado fijo en temas y silencio directo permanente corregidos; la cápsula se convirtió en tarjeta.

## Licencia

Distribuido bajo la **PolyForm Noncommercial License 1.0.0**: uso, modificación y
distribución permitidos con fines no comerciales, manteniendo los avisos de la
[licencia](../../LICENSE). Venderlo o usarlo para ganar dinero no está permitido.

## Enlaces

- **🌐 Website** — https://dovalexyz.github.io/NyxCord-Website/
- **💬 Discord** — https://discord.gg/cRHD6FtTdC