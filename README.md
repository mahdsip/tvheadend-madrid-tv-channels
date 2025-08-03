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


## 🔗 Enlaces útiles

- TVHeadend: [https://tvheadend.org](https://tvheadend.org)
- Kodi: [https://kodi.tv](https://kodi.tv)
- Raspberry Pi TV HAT: [https://www.raspberrypi.com/products/tv-hat/](https://www.raspberrypi.com/products/tv-hat/)
- Listas de frecuencias DVB: `/usr/share/tvheadend/data/dvb-scan/` (en sistemas Linux con TVHeadend)

---

✅ Con esta configuración, puedes convertir tu Raspberry Pi en un completo grabador de TDT y servidor de streaming para tu red local.
