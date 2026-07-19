# Guía: emular una cámara HomeKit en macOS con video en bucle

Guía paso a paso para replicar este setup desde cero en un Mac.
Resultado: un `video_h264.mp4` en bucle se ve como cámara en la app Casa (Home) del iPhone, en la misma red Wi-Fi.

```mermaid
flowchart LR
    subgraph Docker[Docker Desktop]
        F["ffmpeg loop<br/>video_h264.mp4"] -->|"H264 720p30 + AAC"| M["mediamtx<br/>RTSP server"]
    end
    subgraph MacNative[macOS native]
        S["Scrypted server<br/>https://localhost:10443"] -->|"rtsp://localhost:8554/fakecam"| M
        S -->|"@scrypted/rtsp camera 'FakeCam'"| HKP["@scrypted/homekit<br/>bridge plugin"]
    end
    HKP -->|"mDNS _hap._tcp 'Scrypted E967'<br/>SRTP video + OPUS audio over UDP"| IP["iPhone Home app"]
```

## Por qué esta arquitectura

- **Scrypted corre nativo, no en Docker**: Docker Desktop en macOS no propaga mDNS/multicast a la LAN y el video SRTP (UDP) del contenedor no llega al iPhone. El bridge HomeKit debe ser nativo.
- **mediamtx + ffmpeg sí van en Docker**: el bridge nativo los consume por `localhost:<puerto>`, que sí funciona con port forwarding de Docker.
- **Scrypted** maneja SPS/PPS, SRTP y timestamps RTP correctamente out of the box (homebridge-camera-ffmpeg no, y por eso fallaba).

## Requisitos

- macOS (testeado en Apple Silicon, darwin-arm64).
- Docker Desktop.
- Node.js v22 (via nvm recomendado).
- Homebrew con `ffmpeg` (tiene `libopus`; no hace falta `libfdk_aac` porque HomeKit negocia OPUS en esta LAN).
- Un iPhone en la misma Wi-Fi.
- Un archivo `video_h264.mp4` (H264 720p30 + AAC).

Verifica Node y ffmpeg:

```bash
node --version        # v22.x
which ffmpeg          # /opt/homebrew/bin/ffmpeg
ffmpeg -hide_banner -encoders 2>/dev/null | grep -iE 'opus|aac'
```

## 1. Preparar el directorio del proyecto

```bash
mkdir -p ~/Code/fakecam && cd ~/Code/fakecam
```

Coloca `video_h264.mp4` en la raíz del proyecto. Si lo vas a tomar del release de GitHub:

```bash
# con gh CLI
gh release download v0.1 --repo dinoesau/poc-apple-homekit-over-scrypted --pattern video_h264.mp4

# o con curl
curl -L -o video_h264.mp4 \
  https://github.com/dinoesau/poc-apple-homekit-over-scrypted/releases/download/v0.1/video_h264.mp4
```

El video debe ser H264 720p30 + AAC. Si tienes tu propio archivo, simplemente cópialo aquí como `video_h264.mp4`.

## 2. Levantar mediamtx + ffmpeg en Docker

Crea `docker-compose.yml`:

```yaml
services:
  mediamtx:
    image: bluenviron/mediamtx:latest
    container_name: mediamtx
    restart: unless-stopped
    ports:
      - "8554:8554"   # RTSP
      - "1935:1935"   # RTMP
      - "8888:8888"   # HLS
    # Sin config montado: mediamtx usa sus defaults internos
    # (RTSP en :8554, permite publishers en cualquier path, sin auth).

  ffmpeg:
    image: jrottenberg/ffmpeg:7-alpine
    container_name: ffmpeg
    restart: unless-stopped
    command: >
      -re -stream_loop -1 -i /video.mp4
      -c copy -f rtsp rtsp://mediamtx:8554/fakecam
    volumes:
      - ./video_h264.mp4:/video.mp4:ro
    depends_on:
      - mediamtx
```

Notas:
- **No montes un `mediamtx.yml` propio** salvo que sepas el formato v1.x. El config viejo (`rtspAddress`, `webrtc: no`, `srt: no`) rompe mediamtx >= 1.0 con `json: cannot unmarshal string into Go value of type bool`. Los defaults internos ya sirven RTSP en :8554 y permiten publishers en cualquier path sin auth.
- `depends_on` solo ordena el arranque; ffmpeg reintentará grâce a `restart: unless-stopped` hasta que mediamtx acepte la conexión.

Levanta:

```bash
docker compose up -d
sleep 8
docker ps --format 'table {{.Names}}\t{{.Status}}'
docker logs mediamtx 2>&1 | tail -5
# Debe verse: [path fakecam] stream is available and online, 2 tracks (H264, MPEG-4 Audio)
```

Verifica el stream:

```bash
nc -z localhost 8554 && echo "RTSP OK"
curl -sI --connect-timeout 5 rtsp://localhost:8554/fakecam | head -3
# RTSP/1.0 200 OK
```

## 3. Instalar Scrypted nativo

Desde el directorio del proyecto:

```bash
npm install @scrypted/server
```

Lanza Scrypted en background (log a archivo del proyecto):

```bash
nohup npx scrypted-serve > scrypted.log 2>&1 &
echo $! > scrypted.pid
```

Espera ~20s y verifica:

```bash
tail -20 scrypted.log
# Scrypted Server (Local): https://localhost:10443/
nc -z localhost 10443 && echo "Scrypted OK"
```

## 4. Configuración por la UI

Abre `https://localhost:10443` (cert autofirmado, acepta el warning).

### 4.1 Crear la cuenta admin

En la primera ejecución no hay usuarios. El formulario te pedirá un usuario y contraseña. Crea por ejemplo `admin` / `scrypted-admin-26` (o los que prefieras). Luego te logueas con ellos.

### 4.2 Instalar los plugins

En **Plugins** ( sección "Plugin Market" o "Install Plugin"), instala:
- **HomeKit** (`@scrypted/homekit`)
- **RTSP Camera** (`@scrypted/rtsp`) — trae como dependencias **Snapshot Plugin** y **Rebroadcast Plugin**.

Espera a que cada plugin muestre estado "Running" / "Loaded".

### 4.3 Crear la cámara RTSP

1. En **Devices** busca **RTSP Camera Plugin**.
2. Usa su **Device Creator** (botón "+" o "Add Camera") y ponle el nombre `FakeCam`.
3. Abre la nueva cámara `FakeCam` → **Settings**.
4. En **RTSP Stream URL** pon: `rtsp://localhost:8554/fakecam` (es un campo multiple, añade uno).
5. Guarda.

### 4.4 Añadir el Snapshot Plugin (para el preview)

La cámara RTSP sola no genera snapshots. Sin esto, la app Casa no muestra preview y Scrypted loguea `Camera does not provide native snapshots. Please install the Snapshot Plugin.`

1. Abre `FakeCam` → **Extensions** (o Settings → Mixins).
2. Activa **Snapshot Plugin**.
3. Guarda.

### 4.5 Activar HomeKit

1. En `FakeCam` → **Extensions**, activa **HomeKit**.
2. Guarda. El plugin HomeKit se reinicia y añade la cámara al bridge.

### 4.6 Obtener pincode y QR

1. Abre el device **HomeKit** → **Settings**.
2. Lee **Manual Pairing Code** (ej. `016-12-711`) y/o escanea el **Pairing QR Code**.
3. Anota también **Bridge Port** (ej. `41145`).
