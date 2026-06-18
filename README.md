1. **go2rtc:** Es el "motor" invisible. Un programa súper ligero que convierte el vídeo de tus cámaras (RTSP) a un formato moderno (WebRTC) en tiempo real para que el navegador pueda mostrar 64 cámaras sin bloquearse.
2. **Un servidor web local:** Para abrir el archivo HTML. Si lo abres con doble clic (como `file://`), los navegadores modernos bloquean por seguridad el acceso a las cámaras y a la API del tiempo.

Aquí tienes el manual paso a paso, diseñado para que lo pongas en marcha en menos de 10 minutos.

---

### Paso 1: Instalar y ejecutar el motor de vídeo (`go2rtc`)

Este programa debe estar ejecutándose en segundo plano para que las cámaras se vean.

**Para Windows:**

1. Ve a la página oficial de descargas: [go2rtc Releases en GitHub](https://github.com/AlexxIT/go2rtc/releases).
2. Descarga el archivo que termina en `_windows_amd64.zip`.
3. Descomprime el archivo y haz doble clic en el ejecutable `go2rtc.exe`.
4. Aparecerá una ventana negra de consola (símbolo del sistema). *Quizás el firewall de Windows te pida permiso; dale a "Permitir"*. Déjala abierta minimizada.

**Para macOS:**

1. Abre la **Terminal**.
2. Descarga el programa ejecutando este comando:
```bash
curl -L -o go2rtc https://github.com/AlexxIT/go2rtc/releases/latest/download/go2rtc_mac_amd64

```


*(Si tienes un Mac con chip M1/M2/M3, cambia `mac_amd64` por `mac_arm64` en el enlace).*
3. Dale permisos de ejecución:
```bash
chmod +x go2rtc

```


4. Ejecútalo:
```bash
./go2rtc

```



**Para Linux (Debian, Ubuntu, Raspberry Pi):**

1. Abre la terminal y descarga el binario:
```bash
wget https://github.com/AlexxIT/go2rtc/releases/latest/download/go2rtc_linux_amd64

```


*(Si es una Raspberry Pi, usa `go2rtc_linux_arm64` o `arm` según tu sistema).*
2. Dale permisos y ejecútalo:
```bash
chmod +x go2rtc_linux_amd64
./go2rtc_linux_amd64

```



> **Verificación:** Si abres tu navegador y entras en `http://localhost:1984`, deberías ver la interfaz web básica de go2rtc. Si la ves, ¡el motor de vídeo ya está funcionando!

---

### Paso 2: Ejecutar el Panel (Servidor Web Local)

Guarda todo el código HTML que hemos creado en un archivo llamado `dashboard.html` dentro de una carpeta nueva (por ejemplo, en el Escritorio, crea una carpeta llamada `SeguridadHogar`).

Para abrirlo correctamente, necesitas un servidor web simple. Tienes dos opciones muy fáciles:

**Opción A: Usar Python (Recomendado para Mac y Linux, preinstalado en casi todos)**

1. Abre tu Terminal o Consola de comandos.
2. Navega hasta la carpeta donde guardaste el archivo:
```bash
cd Escritorio/SeguridadHogar

```


3. Inicia el servidor:
```bash
python3 -m http.server 8000

```


*(En algunas versiones antiguas de Windows o Mac, el comando es `python -m SimpleHTTPServer 8000`).*

**Opción B: Usar Visual Studio Code (Ideal para Windows si no tienes Python)**

1. Descarga e instala el editor de texto [Visual Studio Code](https://code.visualstudio.com/).
2. Abre la carpeta `SeguridadHogar` con el programa.
3. Ve a la sección de Extensiones (el icono de cuadrados a la izquierda) y busca **"Live Server"**. Instálalo.
4. Abre tu archivo `dashboard.html`, haz clic derecho sobre el código y selecciona **"Open with Live Server"**. Se abrirá en tu navegador mágicamente.

---

### Paso 3: Configurar y Guardar

Una vez tienes el `go2rtc` abierto y el servidor web corriendo:

1. Entra en tu navegador a: `http://localhost:8000/dashboard.html` (o el puerto que te haya dado Live Server).
2. Usa el **Asistente de Configuración** (barra superior) para añadir tus cámaras. Selecciona la marca, pon la IP, usuario y clave, y dale a Añadir.
3. **Paso Crítico:** Una vez tengas todas las cámaras puestas a tu gusto y la cuadrícula elegida, ve a la barra lateral izquierda, baja al menú "Sistema y Accesos" y pulsa **"Guardar .json"**.
4. Esto descargará tu configuración. La próxima vez que abras el panel, solo tienes que darle a **"Cargar .json"**, seleccionar el archivo, y todo volverá a aparecer exactamente igual.

---

### Notas Finales para el despliegue "Real":

* **Para acceder desde otros ordenadores de la casa:** En lugar de poner `localhost`, debes poner la IP del ordenador que hace de servidor (ejemplo: `http://192.168.1.50:8000/dashboard.html`). Si haces esto, asegúrate de que el archivo HTML apunta a la IP correcta del `go2rtc` y no a `localhost:1984`. Tendrías que cambiar en el código HTML `http://localhost:1984` por `http://192.168.1.50:1984`.
* **Apertura de Puerta (Relé):** En la función `openDoorRelay()` del código HTML, deberás descomentar y poner la IP real de tu relé Shelly o Sonoff.
* **Timbre (Auto-Popup):** Para que salte automáticamente la cámara del EZVIZ HP7 al tocar el timbre, necesitarás un sistema domótico avanzado como **Home Assistant** que "escuche" el timbre de EZVIZ y envíe una señal al navegador. Mientras tanto, pueden pulsarlo manualmente para maximizar la imagen de la puerta.
