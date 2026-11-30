# Server MQTT (Mosquitto) para el STC-1000

El broker corre en el server Debian de casa (Debian 13 "trixie", usuario `server`).
El ESP32 publica ahí la temperatura y la app Android la lee.

| Desde dónde | Quién | Host | Puerto | Cifrado |
|---|---|---|---|---|
| LAN de casa | ESP32, y el celular en el WiFi de casa | `IP_LAN_DEL_SERVER` (fija) | 1883 | Ninguno (solo red local) |
| Tailscale | Celular con la app Tailscale | `100.x.y.z` | 1883 | El túnel de Tailscale |
| Internet (Tailscale Funnel) | **Solo la app** (usuario `celular`) | `SERVIDOR.TU-TAILNET.ts.net` | 8443 | TLS, certificado público Let's Encrypt |

El ESP32 habla **solo por la LAN**. Desde internet se llega únicamente por Funnel, a un listener
aparte que solo conoce al usuario `celular`: la clave del ESP32 no sirve desde afuera. No se abrió
ningún puerto en el router.

Las contraseñas **no** están en este repo. Están en un archivo de credenciales guardado fuera del
repo, en la PC del usuario, y en `include/secrets.h` (ignorado por git).

## Qué hay instalado

- **Mosquitto 2.0.21** (`mosquitto` y `mosquitto-clients`), habilitado en systemd: arranca solo
  después de un corte de luz.
  - `/etc/mosquitto/conf.d/stc1000.conf` (copia en [mosquitto/stc1000.conf](mosquitto/stc1000.conf)):
    `per_listener_settings true`, `persistence true` y `autosave_interval 60`. Los retenidos
    sobreviven a un reinicio y, si se corta la luz, se pierden como mucho los últimos 60 s. Tiene dos listeners:
    - `1883` (todas las interfaces: LAN y Tailscale): sin anónimos, `/etc/mosquitto/passwd` y
      `/etc/mosquitto/acl` (copia en [mosquitto/acl](mosquitto/acl)).
    - `127.0.0.1:1884` (solo para Funnel): sin anónimos, `/etc/mosquitto/passwd-funnel` (solo
      `celular`), `/etc/mosquitto/acl-funnel` (copia en [mosquitto/acl-funnel](mosquitto/acl-funnel))
      y `max_connections 10`.
  - `/etc/mosquitto/passwd*`: usuarios y claves (hasheadas). No se copian al repo.
  - Los respaldos de las configuraciones anteriores están en `/etc/mosquitto/backup-*/`.
- **Tailscale 1.104.7** (repo oficial pkgs.tailscale.com), habilitado en systemd. Nodo `debian`, IP `100.x.y.z`.
  - **Funnel**: `tailscale funnel --bg --tls-terminated-tcp=8443 tcp://127.0.0.1:1884`. Tailscale
    presenta el certificado TLS y le pasa la conexión ya descifrada a Mosquitto. La config queda
    guardada en tailscaled y vuelve sola después de un reinicio. Se ve con `tailscale funnel status`.
- **Límite de conexiones** (`mqtt-funnel-limit.service`, habilitado): carga
  `/etc/nftables.d/mqtt-funnel.nft` (copia en [nftables/mqtt-funnel.nft](nftables/mqtt-funnel.nft)),
  que corta las conexiones nuevas a 127.0.0.1:1884 que pasen de 30 por minuto (con ráfaga de 20).
  Usa una tabla propia, así que no toca las reglas de Docker ni las de Tailscale.
- **MSS 320 para la LAN** (`mqtt-mss.service`, habilitado, copia en
  [nftables/mqtt-mss.service](nftables/mqtt-mss.service)): carga `/etc/nftables.d/mqtt-mss.nft`
  (copia en [nftables/mqtt-mss.nft](nftables/mqtt-mss.nft)). En el SYN-ACK del puerto 1883 hacia
  la LAN el server anuncia MSS 320, así el ESP32 nunca le manda segmentos TCP de más de 320 bytes (con 536 los de ~500 B todavía perdían ~9 %, con picos de 70 %).
  Con alguien entre el ESP32 y el router, las tramas de ~1,5 KB no pasan y las chicas sí: un
  segmento grande trabado frenaba todo lo que venía atrás y el broker cortaba cada 46 s. Solo vale
  para conexiones nuevas. Se ve con `sudo nft list table ip mqtt_mss` (el contador cuenta los
  SYN-ACK tocados).
- **`iw`** (paquete de Debian), para mirar el WiFi del server: `/usr/sbin/iw dev wlp0s12f0 link`
  y `station dump` (señal, tasa, reintentos). El server está en la banda de 5 GHz; el ESP32, en la
  de 2,4 GHz: no compiten por el aire.
- **Historial largo** (`stc1000-historial.service`, habilitado): ver [más abajo](#historial-largo-30-días).
- **Actualizaciones automáticas** (`unattended-upgrades`): todos los días instala las de Debian
  (seguridad y versión estable) y las de Tailscale. Docker queda afuera a propósito, porque
  actualizarlo reinicia todos los contenedores. No reinicia solo: si una actualización del kernel lo
  pide, existe `/var/run/reboot-required`. Config en `/etc/apt/apt.conf.d/20auto-upgrades` y
  `52unattended-tailscale`; log en `/var/log/unattended-upgrades/`.

### Usuarios y permisos

| Usuario | Quién | Por dónde | Puede publicar | Puede leer |
|---|---|---|---|---|
| `stc1000` | ESP32 | solo 1883 (LAN/Tailscale) | `stc1000/` + `estado`, `temperatura`, `display`, `info`, `leds` (desde v1.2.11), `firmware`, `historial`, `salidas`, `ota`, `diag`, `log`, `comando` (un retenido vacío para borrar el comando ya ejecutado); `homeassistant/#` (sin uso desde v1.2.9) | solo `stc1000/comando` |
| `celular` | App Android | 1883 y Funnel (8443) | solo `stc1000/comando` | `stc1000/#` |
| `historial` | Servicio `stc1000-historial` (en el server) | 1883 (localhost) | solo `stc1000/historial_largo` | solo `stc1000/historial` |

No se permite el acceso anónimo. Todo lo que no esté en la ACL está prohibido.

### Seguridad frente a internet

- Tailscale termina el TLS con un certificado público válido, así que la app valida el certificado
  normalmente (sin certificados autofirmados).
- Mosquitto ve todas las conexiones de Funnel como si vinieran de `127.0.0.1`. La versión 2.0 no
  soporta PROXY protocol, así que no puede saber la IP real del cliente y **fail2ban por IP no
  serviría**: bloquearía a todos a la vez. En su lugar hay:
  - una clave de 32 caracteres aleatorios para `celular`, imposible de adivinar por fuerza bruta;
  - un listener que solo conoce a `celular`, con ACL mínima;
  - un máximo de 10 conexiones simultáneas y de 30 conexiones nuevas por minuto. Si alguien
    intentara saturarlo, la app también podría tardar en conectar mientras dure el ataque.
- El puerto 1883 no es accesible desde internet: el router no lo reenvía, y en el server no hay
  ufw y el servicio `nftables` está inactivo.

## Agregar o cambiar usuarios

```bash
# Cambiar la clave de un usuario (la pide por teclado)
sudo mosquitto_passwd /etc/mosquitto/passwd celular

# Clave aleatoria
CLAVE=$(openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 32); echo "$CLAVE"
sudo mosquitto_passwd -b /etc/mosquitto/passwd nuevo_usuario "$CLAVE"

# Borrar un usuario
sudo mosquitto_passwd -D /etc/mosquitto/passwd nuevo_usuario
```

Si cambiás la clave de `celular`, copiá también la línea al archivo del listener de internet:

```bash
sudo sh -c "grep '^celular:' /etc/mosquitto/passwd > /etc/mosquitto/passwd-funnel"
```

Los permisos van en `/etc/mosquitto/acl` (y en `acl-funnel` para internet). Después hay que dejar
los archivos con el dueño que espera el broker y reiniciar:

```bash
sudo chown mosquitto:mosquitto /etc/mosquitto/passwd* /etc/mosquitto/acl*
sudo chmod 600 /etc/mosquitto/passwd* /etc/mosquitto/acl*
sudo systemctl restart mosquitto
```

`mosquitto_passwd` avisa que el dueño "no es root", y el broker avisa lo contrario si se lo cambia a root.
Es una contradicción conocida de Mosquitto 2.0: hay que dejar `mosquitto:mosquitto`, que es lo que pide el broker.

## Apagar o volver a prender el acceso por internet

```bash
sudo tailscale funnel reset                                              # apagar
sudo tailscale funnel --bg --tls-terminated-tcp=8443 tcp://127.0.0.1:1884 # prender
```

## Ver logs

```bash
sudo journalctl -u mosquitto -f                 # arranques y paradas del servicio
sudo tail -f /var/log/mosquitto/mosquitto.log   # conexiones, errores de login, etc.
tailscale funnel status                         # que el Funnel siga activo
sudo nft list table inet mqtt_funnel            # contador de conexiones cortadas por el límite
```

Los logs tienen tope, así que no llenan el disco:
- **journal de systemd**: `/etc/systemd/journald.conf.d/limite.conf` (`SystemMaxUse=300M`,
  `SystemKeepFree=2G`, `MaxFileSec=1month`). Se ve con `journalctl --disk-usage`.
- **Mosquitto**: `/etc/logrotate.d/mosquitto` (viene con el paquete). Rota al pasar 100 KB y
  guarda 7 copias comprimidas, o sea alrededor de 1 MB en total.

## Probar con mosquitto_sub / mosquitto_pub

```bash
# En el server: ver todo lo que publica el termostato (retenidos incluidos)
mosquitto_sub -h localhost -u celular -P 'CLAVE_CELULAR' -t 'stc1000/#' -v

# Mandar un comando como la app
mosquitto_pub -h localhost -u celular -P 'CLAVE_CELULAR' -t stc1000/comando -m '{"accion":"test"}'

# Probar un permiso: con -V 5 -q 1 el broker contesta "Not authorized" si no está permitido
mosquitto_pub -h localhost -u celular -P 'CLAVE_CELULAR' -V 5 -q 1 -d -t stc1000/temperatura -m 99

# Desde otra máquina de la LAN o de Tailscale
mosquitto_sub -h IP_LAN_DEL_SERVER -u celular -P 'CLAVE_CELULAR' -t 'stc1000/#' -v

# Desde internet, por Funnel (TLS)
mosquitto_sub -h SERVIDOR.TU-TAILNET.ts.net -p 8443 --capath /etc/ssl/certs \
  -u celular -P 'CLAVE_CELULAR' -t 'stc1000/#' -v
```

## Mantenimiento

- **Vencimiento de la clave de Tailscale**: en https://login.tailscale.com/admin/machines, en el
  nodo `debian`, elegí "Disable key expiry". Si no, el nodo se desloguea solo cuando vence la clave
  y se caen Funnel y Tailscale.
- **IP de LAN fija**: está reservada en el DHCP del router por la MAC del WiFi del server. El ESP32
  la tiene grabada (`MQTT_HOST`). Si alguna vez cambia, se corrige en el ESP32 por el monitor serie
  con `set mqtt_host NUEVA_IP`.

## Historial largo (30 días)

El ESP32 solo guarda 24 h. Para no depender del celular, el **server** guarda todas las muestras y
publica una ventana de 30 días.

- **Servicio**: `stc1000-historial.service` (systemd, habilitado, usuario de sistema
  `stc1000-historial`). Código en [historial/stc1000_historial.py](historial/stc1000_historial.py),
  instalado en `/opt/stc1000-historial/`; unidad en [historial/stc1000-historial.service](historial/stc1000-historial.service).
  Usa Python 3 con `python3-paho-mqtt` (paquete de Debian).
- **Entrada**: se suscribe a `stc1000/historial` (`{"paso_s":300,"fin":<epoch UTC>,"t":[...]}`, 24 h,
  que el ESP32 publica cada 5 min). Cada muestra se guarda en SQLite
  (`/var/lib/stc1000-historial/historial.db`, tabla `muestras(ts, temp)`) con
  `ts = fin - (len-1-i)*paso_s`. Los `null` no se guardan y, ante el mismo `ts`, gana el valor más nuevo.
  Si el server o el servicio estuvieron caídos, el siguiente historial del ESP32 recupera hasta 24 h.
- **Ignora los mensajes que llegan como retenidos**: así nunca entra un historial viejo o de prueba,
  como el ficticio que se publicó el 20/11/2026 para probar la app. No se pierde nada, porque el ESP32
  republica las 24 h completas cada 5 min.
- **Valida cada mensaje** y descarta lo que no cumpla: `paso_s` distinto de 300, más de 288 valores,
  `fin` que no sea entero, que esté en el futuro (más de 10 min) o que tenga más de 400 días, `NaN` o
  `Infinity`. También descarta los valores sueltos fuera de -50 a 150 °C. `historial_largo` solo
  usa muestras que no estén en el futuro.
- **No se cuelga en silencio**: ningún error dentro del callback de MQTT corta el hilo de red. Si
  igual ese hilo muere, o pasan 10 min sin broker, el proceso sale con error y systemd lo reinicia
  (`Restart=always`).
- **Salida**: publica **retenido, QoS 1** en `stc1000/historial_largo` con el mismo formato:
  `{"paso_s":300,"fin":<ts de la última muestra guardada>,"t":[...]}`. Incluye hasta 8640 valores
  (30 días), de la más vieja a la más nueva, con `null` donde falta. Se publica al arrancar, después
  de cada historial recibido y cada 5 min. Si la base está vacía, no publica nada.
- **Retención: ventana móvil de 400 días.** Cada 5 min se borra lo que tenga más de 400 días, y una
  vez por día (y al arrancar) se compacta el archivo con `VACUUM`, así no crece sin fin. Con 400
  días completos son 115 200 filas y el archivo ocupa unos 2 MB (el `VACUUM` tarda unos 0,03 s).
  `historial_largo` sigue siendo de 30 días (8640 valores, unos 42 KB).
- **Clave del broker**: usuario `historial`, con la clave en `/etc/stc1000-historial.env`
  (root:stc1000-historial, 0640). No está en el repo.

```bash
sudo journalctl -u stc1000-historial -f        # qué recibe y qué publica
sudo python3 -c "import sqlite3; print(sqlite3.connect('/var/lib/stc1000-historial/historial.db').execute('select count(*), datetime(min(ts),\"unixepoch\"), datetime(max(ts),\"unixepoch\") from muestras').fetchone())"

# Actualizar el código después de cambiar historial/stc1000_historial.py
scp server/historial/stc1000_historial.py server@IP_LAN_DEL_SERVER:/tmp/
ssh server@IP_LAN_DEL_SERVER 'sudo install -m 755 /tmp/stc1000_historial.py /opt/stc1000-historial/ && sudo systemctl restart stc1000-historial'

# Empezar de cero (borra todo el historial guardado)
sudo systemctl stop stc1000-historial && sudo rm -f /var/lib/stc1000-historial/historial.db* && sudo systemctl start stc1000-historial
```
