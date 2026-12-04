# Seguridad de Lockbay Portable

Este documento explica cómo protege Lockbay tus datos y qué no puede proteger. Se refiere a la versión 1.0.0.

## Informar de un fallo de seguridad

No abras una incidencia pública. Usa **«Report a vulnerability»** en la pestaña *Security* de este repositorio (aviso privado de GitHub). Incluye la versión, los pasos para reproducirlo y su impacto. **No envíes nunca tu bóveda ni contraseñas reales**; usa una bóveda de prueba.

## Modelo de amenazas

Lockbay protege frente a:

- alguien que copie o robe el archivo `lockbay.vault` (o el USB entero);
- la modificación del archivo para engañar al programa;
- alguien que use el PC cuando te levantas y dejas la sesión abierta;
- la fuga de contraseñas por el portapapeles, las capturas de pantalla o el historial del sistema.

No protege frente a un equipo ya comprometido (malware, keylogger o alguien con control del sistema mientras la bóveda está abierta).

## Formato del archivo

- Los datos se cifran con una **clave de datos aleatoria** de 256 bits.
- Esa clave se guarda envuelta con una clave derivada por **Argon2id** a partir de la contraseña maestra y, si se usa, de la huella SHA-256 del archivo de llave.
  - Nivel normal: 64 MiB de memoria, 3 pasadas y 4 hilos.
  - Nivel «Alto»: 256 MiB.
  - Los dos superan el mínimo recomendado por OWASP (19 MiB y 2 pasadas).
- Cifrado **XChaCha20-Poly1305** con un nonce aleatorio de 24 bytes nuevo en cada guardado. La versión, los parámetros de Argon2 y la ranura van como datos autenticados: si se modifica la cabecera, la bóveda no abre.
- El archivo tiene siempre **dos ranuras** del mismo aspecto: la bóveda real y la bóveda señuelo o, si no existe, relleno aleatorio indistinguible. Al abrir se prueban siempre las dos, para que el tiempo no delate cuál se ha abierto.
- La **recuperación por fragmentos** reparte una clave de recuperación con Shamir en GF(256). Con menos fragmentos de los necesarios no se obtiene ningún dato.
- Toda la aleatoriedad sale del generador del sistema operativo.

## Qué protege y cómo

| Riesgo | Medida |
|---|---|
| Robo del archivo | Argon2id; con archivo de llave, además hace falta ese archivo |
| Manipulación del archivo | XChaCha20-Poly1305 autentica los datos y la cabecera. Los parámetros de Argon2 se acotan al abrir y al importar |
| Contraseña maestra débil | Mínimo 10 caracteres y fuerza «Fuerte» según zxcvbn con un diccionario español. Al crearla se puede comprobar que no aparece en filtraciones |
| Fuerza bruta desde el programa | Tras 5 fallos seguidos, esperas de 30 s, 1 min, 5 min y 15 min. El contador sobrevive a cerrar el programa |
| Secretos en la interfaz | El cifrado y el guardado viven en Rust. La interfaz recibe una vista **sin secretos**; cada contraseña, código o nota se pide al mostrarla o copiarla. Opcionalmente, ver o copiar pide la maestra |
| Claves en memoria | Se borran al bloquear (`zeroize`); las comparaciones son en tiempo constante |
| Portapapeles | Fuera del historial de Windows (Win+V) y de la sincronización en la nube. Se vacía pasado un tiempo, al bloquear y al cerrar |
| Alguien en el PC | Bloqueo por inactividad, al bloquear Windows, al suspender, al minimizar y con Ctrl+L |
| Capturas de pantalla | La ventana sale en negro en capturas, grabaciones y videollamadas (activado por defecto) |
| Cortes al guardar | Escritura atómica con `fsync` y copia `.bak` de la versión anterior, recuperable desde la pantalla de inicio |
| Archivos importados maliciosos | Todo el texto se escapa antes de mostrarse; la política de contenido (CSP) bloquea scripts en línea y externos |
| Superficie de ataque | La interfaz solo puede llamar a una lista cerrada de comandos. Sin acceso a la consola ni a archivos desde la interfaz: las rutas las decide Rust |
| Red | Solo la comprobación de filtraciones, si se activa: HTTPS a `api.pwnedpasswords.com` con k-anonimato (5 caracteres del hash SHA-1 y relleno) |
| Exportaciones sin cifrar | Las `.json` se borran solas a los 10 minutos y al cerrar; mientras existen, Seguridad lo avisa. Exportar pide siempre la maestra |

## Límites conocidos

- **La contraseña maestra no se puede recuperar** sin fragmentos. Si pierdes el archivo de llave y no tienes fragmentos, la bóveda no se puede abrir.
- **El contador de fallos frena el uso del programa, no a quien copie el archivo.** Frente a eso, la defensa es Argon2id con una maestra fuerte (y el archivo de llave, si se usa).
- **La bóveda señuelo protege frente a quien mira el archivo**, no frente a quien explora el programa con calma. Hay que llenarla con datos creíbles.
- **Los fragmentos siguen sirviendo aunque cambies la maestra**, porque recuperan la clave de datos. Si sospechas que alguien los ha reunido, crea fragmentos nuevos.
- **Con la comprobación de filtraciones activada, Have I Been Pwned ve tu IP** y los prefijos consultados. Que una contraseña no aparezca no garantiza que sea buena.
- **Guardar la clave 2FA junto a la contraseña** reúne los dos factores. Para las cuentas más importantes conviene una app de autenticación aparte.
- **Los datos que se muestran están en memoria** mientras la bóveda está abierta, como en cualquier gestor.
- **El ejecutable aún no está firmado.** Comprueba su SHA-256 antes de usarlo (ver README).
