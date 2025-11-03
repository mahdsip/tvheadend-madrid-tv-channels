# Guía de TVHeadend, Plugin de Kodi y Raspberry Pi TV HAT

## 📺 ¿Qué es TVHeadend?

**TVHeadend** es un servidor de streaming y grabación de televisión digital (DVB-T, DVB-S, IPTV, etc.). Se ejecuta en segundo plano en sistemas Linux y permite:

- Sintonizar canales de TDT, satélite, cable o IPTV.
- Ver televisión en directo a través de red local o Internet.
- Grabar programas con soporte EPG (guía electrónica de programación).
- Servir contenido a múltiples clientes (Kodi, VLC, apps móviles).

TVHeadend se gestiona desde una **interfaz web** accesible desde un navegador:

```
http://<IP-del-servidor>:9981
```

Desde esa interfaz se configuran las fuentes de señal, redes, multiplexores, servicios y usuarios.

---

## 🔌 Plugin de TVHeadend para Kodi

Kodi no sintoniza canales directamente. En su lugar, usa un **cliente PVR (Personal Video Recorder)** para conectarse a un servidor como TVHeadend.

### Cómo usarlo:

1. Instala el addon **"TVHeadend HTSP Client"** desde el repositorio oficial de Kodi.
2. En la configuración del addon, introduce la IP y puerto del servidor TVHeadend (por defecto `9982` para HTSP).
3. Inicia sesión con las credenciales configuradas en TVHeadend (si aplica).
4. Una vez conectado, Kodi mostrará la TV en vivo, EPG y grabaciones.

Este plugin permite ver, pausar y grabar televisión directamente desde Kodi, manteniendo la configuración centralizada en el servidor TVHeadend.

---

## 📡 Raspberry Pi TV HAT – Sintonizador DVB-T2

Para que TVHeadend funcione como un sintonizador TDT en una Raspberry Pi, necesitas un dispositivo compatible con DVB-T/T2. El más usado es el **Raspberry Pi TV HAT**.

### Características del Raspberry Pi TV HAT:

- Basado en el chip **Sony CXD2880**.
- Compatible con **DVB-T** (TDT estándar) y **DVB-T2** (TDT HD).
- Se conecta a los pines GPIO de la Raspberry Pi.
- Compatible con TVHeadend y otros softwares de sintonización en Linux.

### Instalación rápida:

1. Conecta el TV HAT a tu Raspberry Pi.
2. Asegúrate de que el sistema tenga los módulos del kernel activados:
   ```bash
   sudo apt-get install dvb-apps linux-media-dvb
   ```
3. Verifica que el dispositivo se detecta:
   ```bash
   dmesg | grep dvb
   ```
4. Instala y configura TVHeadend para escanear los canales de TDT.

El principal problema de este paso es que en la distribución de tvheadend están las frecuencias de cada región pero estas cambian habitualmente, con lo que al realizar un barrido de todas las frecuencias, si en el fichero de configuración de cada canal no cuadra exactamente con la frecuencia actualizada del canal, el canal no aparecerá. Este fichero se puede editar fácilmente en la ruta 
~/.kodi/addons/service.tvheadend42/dvb-scan/dvb-t/es-Madrid para el caso de que se necesite actualizar las frecuencias de los canales de Madrid. Dejo en mi repositorio el último archivo que yo he utilizado con las frecuencias de los canales en Diciembre 2024·
   ```bash
   cd ~/.kodi/addons/service.tvheadend42/dvb-scan/dvb-t
   mv es-Madrid es-Madrid.bk
   wget  https://github.com/mahdsip/tvheadend-madrid-tv-channels/edit/main/es-Madrid
   systemctl status service.tvheadend42.service
   systemctl restart service.tvheadend42.service
   ```
Una vez reiniciado el servicio y se haya cargado la última versión del archivo, se podrá hacer de nuevo una búsqueda de canales seleccionado canales de Madrid y aperecerán todos los que estén declarados en este archivo.

5. Sintoniza los canales en TVHeadend
## 5.1. Accede a la interfaz web

Abre tu navegador e introduce la IP del servidor:

```
http://<IP-del-servidor>:9981
```

Ejemplo:
```
http://192.168.1.100:9981
```

---

## 5.2. Usa el asistente de configuración (si es la primera vez)

Si es tu primer acceso, sigue los pasos del asistente para configurar red, adaptador, y usuarios. Si ya lo hiciste, sigue con la configuración manual.

---

## 5.3. Configurar una red DVB-T para España

Ve a:

```
Configuration → DVB Inputs → Networks
```

Haz clic en **"Add"**:

- **Network Type:** DVB-T Network
- **Pre-defined Muxes:** selecciona la región de España adecuada, como:
  - `Europe / Spain / Madrid`
  - `Europe / Spain / Barcelona`
  - `Europe / Spain / Valencia`

Guarda los cambios.

---

## 5.4. Asociar adaptador a la red

Ve a:

```
Configuration → DVB Inputs → TV Adapters
```

1. Selecciona tu adaptador DVB-T/T2.
2. Activa la casilla **"Enabled"**.
3. En **"Networks"**, elige la red creada antes.
4. Guarda.

---

## 5.5. Escaneo de muxes

TVHeadend escaneará automáticamente las frecuencias. Consulta:

```
Configuration → DVB Inputs → Muxes
```

Ahí verás el estado del escaneo y si se han encontrado servicios (canales).

---

## 5.6. Mapear servicios a canales

Una vez finalizado el escaneo:

1. Ve a `Configuration → DVB Inputs → Services`.
2. Haz clic en **"Map All"** para convertir los servicios en canales.

---

## 5.7. Gestionar canales

Ve a:

```
Configuration → Channel / EPG → Channels
```

Aquí puedes:

- Renombrar canales.
- Reordenar el número de canal.
- Ocultar los que no uses.

---

## 5.8. Reiniciar el servicio (opcional)

```bash
sudo systemctl restart tvheadend
```

---

## 5.9. Verificar canales en VLC o Kodi

Para usar en VLC:

1. Menú `Medio → Abrir ubicación de red`
2. Introduce: `http://<ip-del-servidor>:9981/playlist`

Para Kodi, usa el addon "TVHeadend HTSP Client".

---

## 6. Configuración Manual de TVHeadend con w_scan

Para integrar el uso de w_scan con TVHeadend y tener un flujo automatizado para descubrir todas las frecuencias y configurar TVHeadend para escanearlas y gestionar los canales, sigue estos pasos:

### Paso 1. Usa w_scan para descubrir frecuencias y canales

Ejecuta el comando en tu Raspberry Pi (asegurándote de que TVHeadend está detenido y tienes permisos sudo):

```bash
sudo systemctl stop tvheadend
sudo w_scan -ft -c ES -L > channels.conf
```

Este comando realizará un barrido completo y crea un fichero `channels.conf` con información de todos los canales y frecuencias encontradas en España.

### Paso 2. Extraer frecuencias (multiplexes) del fichero channels.conf

- Abre el fichero `channels.conf` y extrae las frecuencias (en Hz) listadas que corresponden a los multiplex DVB-T captados.
- Puedes hacer un script rápido o seleccionar manualmente las frecuencias (normalmente son en la banda de 474MHz a 858MHz, ej: 482000000, 506000000, 514000000, etc).

### Paso 3. Configura TVHeadend con las frecuencias detectadas

1. Entra a la interfaz web de TVHeadend.
2. Ve a `Configuration > DVB Inputs > Networks`, crea o edita una red DVB-T para España/Madrid.
3. En la pestaña **Muxes** de esa red, añade un mux con cada frecuencia detectada.
   - Configura parámetros típicos: ancho de banda 8000000, modulación QAM_64, modo transmisión 8K, intervalo de guarda 1/4.
4. Guarda todos los muxes.

### Paso 4. Escaneo en TVHeadend y mapa de canales

1. Con las frecuencias añadidas, usa la opción **Force Scan** para que TVHeadend escanee todos los multiplex detectados.
2. TVHeadend detectará los servicios (canales) para cada frecuencia y los mapeará en la pestaña **Channels**.
3. Ajusta y organiza los canales según sea necesario.

### Paso 5. Automatización periódica (opcional)

- TVHeadend puede realizar escaneos periódicos automáticos para detectar cambios en la emisión.
- Configura la red DVB-T para que escanee automáticamente con una frecuencia de actualización adecuada.
- Puedes programar scripts que ejecuten periódicamente w_scan para actualizar frecuencias y usar APIs (o editar archivos config) para sincronizarlo con TVHeadend, aunque esto es más avanzado.

### Archivos de configuración incluidos

En este repositorio se incluyen varios archivos de configuración con las frecuencias de Madrid:

- **`channels.conf`** - Archivo generado por w_scan con todos los canales y frecuencias detectadas en Madrid
- **`es-Madrid.orig`** - Archivo original de configuración de TVHeadend proporcionado por la distribución
- **`es-Madrid.completo`** - Configuración de TVHeadend con la lista completa de muxes detectados en el escaneo
- **`es-Madrid`** - Archivo seleccionado y optimizado que estoy utilizando actualmente en TVHeadend como configuración de Madrid

El archivo `es-Madrid` contiene únicamente los muxes que han demostrado funcionar correctamente y proporcionar una buena recepción de señal, eliminando frecuencias problemáticas o con baja calidad de señal.

---

## ✅ ¡Listo!

Ahora puedes disfrutar de los canales TDT de España en red local con grabación y guía EPG gracias a TVHeadend.



## 🔗 Enlaces útiles

- TVHeadend: [https://tvheadend.org](https://tvheadend.org)
- Kodi: [https://kodi.tv](https://kodi.tv)
- Raspberry Pi TV HAT: [https://www.raspberrypi.com/products/tv-hat/](https://www.raspberrypi.com/products/tv-hat/)
- Listas de frecuencias DVB: `/usr/share/tvheadend/data/dvb-scan/` (en sistemas Linux con TVHeadend)

---

✅ Con esta configuración, puedes convertir tu Raspberry Pi en un completo grabador de TDT y servidor de streaming para tu red local.
