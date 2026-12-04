<p align="center">
  <img src="docs/logo.png" width="96" alt="Logo de Lockbay">
</p>

<h1 align="center">Lockbay Portable</h1>

<p align="center">
  Gestor de contraseñas, cuentas y métodos de pago para Windows.<br>
  Portable, sin conexión y sin cuentas en la nube.
</p>

<p align="center">
  <a href="https://github.com/0rw3ll14/LockBay-Portable/releases/latest"><strong>Descargar la última versión</strong></a> ·
  <a href="SECURITY.md">Seguridad</a> ·
  <a href="CHANGELOG.md">Cambios</a> ·
  <a href="#english">English</a>
</p>

![Efecto dominó: qué caería si alguien entra en un teléfono](docs/capturas/efecto-domino.png)

## Por qué Lockbay

La mayoría de gestores guardan tus contraseñas. Lockbay, además, te dice qué pasa si pierdes una.

- **Analiza tu seguridad.** Nota de 0 a 100 y siete categorías: filtradas, débiles, repetidas, vencidas, antiguas, webs sin cifrar y correos sin recuperación. Desde cada problema se abre la cuenta o se genera una contraseña nueva.
- **Efecto dominó.** Un mapa de qué cuentas dependen de cada correo, teléfono o «Continuar con Google». Pulsas un nodo y ves en cascada todo lo que caería.
- **Métodos de pago.** Tarjetas, cuentas bancarias, Bizum y PayPal, vinculados a las cuentas que los usan. Avisa antes de que caduquen, dice dónde cambiarlos y suma lo que te cobra cada suscripción.
- **Todo en local.** Un archivo cifrado junto al `.exe`. Sin registro, sin servidores y sin internet. Cabe en un USB.

## Capturas

| Seguridad | Métodos de pago |
|---|---|
| ![Página de Seguridad](docs/capturas/seguridad.png) | ![Ficha de una tarjeta](docs/capturas/metodos-de-pago.png) |
| **Generador** | **Tema Noche** |
| ![Generador](docs/capturas/generador.png) | ![Efecto dominó en tema Noche](docs/capturas/efecto-domino-noche.png) |

Las capturas usan datos de demostración: los nombres, correos y tarjetas son inventados y el teléfono `+34 600 111 222` es un número de prueba.

## Funciones

- Cuentas, correos, métodos de pago y notas seguras, con campos personalizados y perfiles (Personal, Trabajo…).
- Generador de contraseñas (5 a 64 caracteres) y de frases de contraseña. La contraseña nueva se guarda directamente en la cuenta que la va a usar y la anterior pasa a su historial.
- Fuerza real medida con zxcvbn y un diccionario español: `Barcelona2002!` sale débil.
- Comprobación de contraseñas filtradas con Have I Been Pwned (opcional y desactivada al empezar; solo salen 5 caracteres del hash).
- Códigos 2FA (TOTP) con SHA-1, SHA-256 y SHA-512.
- Cobros periódicos: cada cuánto cobra una cuenta, el próximo cobro y el importe, en 10 divisas.
- Importar desde Bitwarden, Chrome, Edge y Firefox. Exportar cifrado o compatible con Bitwarden.
- Archivo de llave, recuperación por fragmentos (Shamir) y bóveda señuelo, todo opcional.
- Bloqueo automático, borrado del portapapeles y ventana oculta en capturas y videollamadas.
- Español e inglés. Temas Acero (claro) y Noche (oscuro).

## Descargar y usar

1. Descarga `Lockbay-Portable-Windows.zip` desde [Releases](https://github.com/0rw3ll14/LockBay-Portable/releases/latest).
2. Descomprímelo donde quieras, por ejemplo en un USB. Tiene que ser una carpeta en la que se pueda escribir (no «Archivos de programa»).
3. Abre `Lockbay.exe` y crea tu contraseña maestra.

Requisitos: Windows 10 u 11 de 64 bits con WebView2 (viene instalado en Windows 11 y en Windows 10 actualizado).

> [!WARNING]
> La contraseña maestra **no se puede recuperar** salvo que actives la recuperación por fragmentos. Haz copias de seguridad de `lockbay.vault`.

### Aviso de Windows SmartScreen

El ejecutable todavía no está firmado, así que Windows puede mostrar «Windows protegió tu PC». Antes de pulsar «Más información › Ejecutar de todas formas», comprueba que el archivo es el original:

```powershell
Get-FileHash .\Lockbay.exe -Algorithm SHA256
```

El resultado tiene que coincidir con `Lockbay.exe.sha256` (dentro del zip) y con el que figura en las notas de la versión.

## Dónde se guardan tus datos

Todo vive en la carpeta del programa:

```
Lockbay.exe
WebView2Loader.dll
lockbay.vault        tu bóveda cifrada
lockbay.prefs.json   tema, idioma y ajustes de la pantalla de inicio (sin datos de la bóveda)
lockbay-data/        datos del navegador interno y contador de intentos
backups/             copias de seguridad cifradas (si las activas)
exports/             exportaciones
```

Lockbay no envía telemetría ni estadísticas. La única conexión posible es la comprobación de filtraciones, si la activas.

## Seguridad

Cifrado XChaCha20-Poly1305 con clave derivada por Argon2id (64 MiB; 256 MiB en el nivel «Alto»). La interfaz nunca recibe contraseñas salvo cuando pides verlas. Detalles, límites conocidos y cómo informar de un fallo en [SECURITY.md](SECURITY.md).

## Informar de un problema

Abre una [incidencia](https://github.com/0rw3ll14/LockBay-Portable/issues). **No incluyas nunca contraseñas, tu bóveda ni datos personales.** Los fallos de seguridad se comunican en privado, como explica [SECURITY.md](SECURITY.md).

## Licencia y créditos

De momento Lockbay Portable se publica sin licencia: puedes descargarlo y usarlo, pero el programa no es de código abierto. Todos los derechos reservados.

Lockbay incluye componentes de terceros con sus propias licencias; están en [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

---

<a id="english"></a>

## English

**Lockbay Portable** is a password, account and payment-method manager for Windows. It is portable and offline: no account, no cloud, no telemetry. Your vault is a single encrypted file next to the `.exe`, so it fits on a USB drive.

What sets it apart:

- **Security analysis**: a 0–100 score and seven categories (leaked, weak, reused, overdue, old, plain-HTTP sites and emails without recovery).
- **Domino effect**: a map of which accounts depend on each email, phone or "Sign in with Google". Click a node to see everything that would fall.
- **Payment methods**: cards, bank accounts and wallets linked to the accounts that use them, with expiry warnings and subscription totals.

Download the zip from [Releases](https://github.com/0rw3ll14/LockBay-Portable/releases/latest), unzip it to a writable folder and open `Lockbay.exe`. The app is available in English (Settings › Appearance and language, or on the lock screen). Security details are in [SECURITY.md](SECURITY.md) (Spanish).
