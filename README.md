# RPi Monitor Docker Setup

Monitorea tu Raspberry Pi: temperatura, CPU y salud del sistema 🐳📊

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/rpi-monitoring-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://hub.docker.com/r/michaelbecker/rpi-monitor)
[![License](https://img.shields.io/badge/Licencia-MIT-green)](https://github.com/michaelbecker/docker-rpi-monitor/blob/master/LICENSE)

## 📋 Descripción general

RPi Monitor es una herramienta sumamente ligera que extrae información directamente de los archivos de sistema de la placa. Al utilizar un contenedor Docker,logramos aislar todas sus dependencias del sistema operativo principal, lo que nos permite tener un entorno de monitorización robusto que se puede actualizar o eliminar sin dejar rastro en nuestra instalación base.

El objetivo principal de esta guía es proporcionar una capa de seguridad y supervisión a nuestro hardware. Instalar RPi Monitor nos permite conocer el estado de salud de nuestra Raspberry Pi de forma visual, asegurándonos de que el servidor trabaje siempre en condiciones óptimas y evitando sorpresas por sobrecalentamiento en entornos de alta carga.

## ✨ Características principales

- **Monitoreo en tiempo real**: CPU, temperatura, memoria, uso de disco, red y más.
- **Interfaz web intuitiva**: Panel de control accesible vía navegador en el puerto 8888.
- **Ligero y eficiente**: Bajo consumo de recursos, ideal para Raspberry Pi.
- **Acceso a datos del sistema**: Lee directamente de `/sys`, `/proc` y otros archivos de sistema.
- **Contenedor Docker**: Aislamiento total de dependencias y fácil despliegue.
- **Personalizable**: Se pueden añadir sensores y métricas adicionales mediante configuración.
- **Healthcheck integrado**: Opcional para monitorear el contenedor mismo.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- Puerto 8888 disponible (o configurable)
- Acceso a los archivos de sistema del host (necesario para leer sensores)
- Funciona en cualquier Linux, optimizado para Raspberry Pi (ARM)

## 🐳 Instalación

### Docker Compose (Recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
services:
  rpi-monitor:
    image: michaelbecker/rpi-monitor:latest
    container_name: rpi-monitor
    restart: unless-stopped
    ports:
      - "8888:8888"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /sys:/sys:ro
      - /var/run/utmp:/var/run/utmp:ro
      - /etc:/etc:ro
      - /var:/var:ro
      - /lib/modules:/lib/modules:ro
```

Luego, inicia el servicio:

```bash
docker compose up -d
```

## ⚙️ Configuración

### Volúmenes explicados

El contenedor necesita acceso de solo lectura a varias partes del sistema para recopilar métricas:

| Volumen | Propósito |
|---------|-----------|
| `/var/run/docker.sock` | Monitorear contenedores Docker (opcional pero útil) |
| `/sys` | Información de hardware y sensores (temperatura, voltajes, etc.) |
| `/var/run/utmp` | Información de usuarios logueados |
| `/etc` | Configuración del sistema (para leer cosas como `/etc/os-release`) |
| `/var` | Logs y otros datos variables |
| `/lib/modules` | Información del kernel y módulos cargados |

### Variables de entorno

La imagen no requiere variables de entorno para su funcionamiento básico. Sin embargo, se pueden usar para ajustar ciertos aspectos si se desea (consultar la documentación de la imagen).

### Puertos

- `8888`: Puerto por defecto para la interfaz web. Cambiar el mapeo si hay conflictos.

## 🚀 Primeros pasos

1. **Crear el directorio y el archivo docker-compose.yml**
   ```bash
   mkdir rpi-monitoring-docker && cd rpi-monitoring-docker
   nano docker-compose.yml   # pega el contenido de arriba
   ```

2. **Iniciar el contenedor**
   ```bash
   docker compose up -d
   ```

3. **Acceder a la interfaz web**
   Abre tu navegador y ve a `http://<ip-de-tu-raspberry-pi>:8888`
   - Deberías ver el panel de RPi Monitor con gráficos en tiempo real.
   - Explora las distintas secciones: CPU, temperatura, memoria, discos, red, etc.

4. **Personalizar (opcional)**
   - RPi Monitor permite agregar sensores personalizados editando su archivo de configuración.
   - Los archivos de configuración se encuentran dentro del contenedor en `/etc/rpimonitor/`.
   - Para modificar la configuración, puedes montar un volumen adicional o usar `docker exec` para editar los archivos.

## 💡 Casos de uso

- **Monitorización de temperatura**: Prevenir sobrecalentamiento en cajas poco ventiladas.
- **Control de uso de recursos**: Detectar procesos que consuman demasiada CPU o memoria.
- **Salud del disco**: Vigilar el uso y la salud de las tarjetas SD o discos externos.
- **Red**: Monitorizar ancho de banda, paquetes perdidos, etc.
- **Servicios Docker**: Si se monta el socket de Docker, se pueden ver contenedores en ejecución y su consumo.
- **Alertas**: Aunque la versión básica no incluye alertas, se pueden integrar con sistemas externos mediante scripts que lean la API o la base de datos de RPi Monitor.

## 🔒 HTTPS con Caddy (acceso remoto seguro)

Si deseas acceder a la interfaz de RPi Monitor desde fuera de tu red local de forma segura, puedes usar Caddy para obtener un certificado gratuito de Let's Encrypt.

### Configuración Caddyfile

```caddy
rpi-monitor.tudominio.com {
    reverse_proxy localhost:8888
}
```

> **Importante**: RPi Monitor no tiene autenticación integrada. Si lo expones a Internet, considera añadir autenticación en Caddy o limitar el acceso por IP.

### Acceso remoto seguro

1. Configura Caddy con tu dominio y apunta a `localhost:8888`.
2. HTTPS se habilita automáticamente con Let's Encrypt.
3. Accede desde cualquier lugar: `https://rpi-monitor.tudominio.com`
4. ¡Disfruta del monitoreo seguro de tu Raspberry Pi!

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Reiniciar el servicio
```bash
docker compose restart
```

### Ver estado de salud
```bash
docker compose ps
```

### Copia de seguridad de la configuración
RPi Monitor almacena su configuración y datos internos en `/var/lib/rpimonitor` dentro del contenedor.
Para respaldar estos datos, puedes montar un volumen adicional en tu `docker-compose.yml`:
```yaml
volumes:
  - ./rpimonitor-data:/var/lib/rpimonitor
```
Luego, simplemente copia el directorio `rpimonitor-data` para hacer un backup.

## 📝 Licencia

Este proyecto se basa en la imagen Docker de [michaelbecker/rpi-monitor](https://hub.docker.com/r/michaelbecker/rpi-monitor) que está licenciada bajo la [MIT License](https://github.com/michaelbecker/docker-rpi-monitor/blob/master/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [Cómo monitorizar tu Raspberry Pi con RPi Monitor en Docker](https://genbyte.blogspot.com/2026/03/como-monitorizar-tu-raspberry-pi-con.html)