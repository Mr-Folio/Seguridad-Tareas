# Tarea 1 — Instalación, Configuración OAuth y Montaje con `rclone`

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR)  
**Alumno:** Óscar Lavado ([Mr-Folio](https://github.com/Mr-Folio))  
**Índice principal:** [Volver al repositorio Seguridad-Tareas](../README.md)

---

## 1 A) Comprobación del paquete `rclone` en los repositorios APT

```bash
sudo apt policy rclone
```

**Explicación:** Antes de instalar el paquete consultamos con `apt policy rclone` la versión disponible en los repositorios oficiales de Ubuntu (`26.04` / `resolute-updates` y `resolute-security`), verificando que actualmente no está instalado (`Instalados: (ninguno)`) y que la versión candidata es `1.60.1+dfsg-4ubuntu3.2`.

![Comprobación de disponibilidad de rclone con apt policy](./capturas/01_apt_policy_rclone.png)

---

## 1 B) Instalación y verificación de la versión de `rclone`

```bash
sudo apt install rclone
rclone --version
```

**Explicación:** Instalamos `rclone` junto con sus dependencias desde APT (`sudo apt install rclone`) y confirmamos mediante `rclone --version` que la herramienta ha quedado instalada correctamente (`rclone v1.60.1-DEV`, arquitectura `linux/amd64` compilada con `go1.26.0`).

![Instalación de rclone mediante apt](./capturas/02_apt_install_rclone.png)

![Verificación de versión con rclone --version](./capturas/03_rclone_version.png)

---

## 2) Configuración del remoto `gdrive` con `rclone config`

### 2.1. Inicio del asistente y selección de almacenamiento Google Drive

```bash
rclone config
```

En el menú interactivo introducimos:
- `n` (*New remote*) para crear un nuevo remoto.
- `name> gdrive` como nombre identificador del remoto.
- `Storage> 18` para seleccionar **Google Drive** en la lista de proveedores compatibles.

**Explicación:** Al ejecutar `rclone config` por primera vez, el programa indica que todavía no existe `/home/2asird/.config/rclone/rclone.conf` y nos guía paso a paso. Tras asignar el nombre `gdrive` y elegir la opción `18` (Google Drive), `rclone` nos solicita `client_id` y `client_secret` recomendando crear unas credenciales OAuth 2.0 propias en Google Cloud Console en lugar de usar la clave interna compartida (que sufre limitaciones de rendimiento y cuota).

![Inicio de rclone config y creación del remoto gdrive](./capturas/04_rclone_config_inicio.png)

![Selección de Google Drive y solicitud de client_id](./capturas/05_rclone_storage_gdrive.png)

---

### 2.2. Creación del proyecto y habilitación de API en Google Cloud Console

1. Accedemos a Google Cloud Console y creamos un **Proyecto nuevo** llamado `Rclone`.
2. Dentro del proyecto, buscamos y habilitamos la API de Google Drive para permitir que nuestra aplicación acceda mediante OAuth 2.0.

**Explicación:** Aislar el acceso en un proyecto específico de Google Cloud (`Rclone`) permite gestionar cuotas, habilitar únicamente la API necesaria y revocar permisos de forma independiente si fuera necesario.

![Creación del proyecto Rclone en Google Cloud](./capturas/06_gcloud_nuevo_proyecto.png)

![Habilitación de la API de Google Drive](./capturas/07_gcloud_habilitar_api.png)

---

### 2.3. Configuración de la pantalla de consentimiento (Google Auth Platform)

Configuramos el consentimiento OAuth en **Google Auth Platform → Descripción general**:
1. **Información de la app:** Nombre de la aplicación `Rclone` y correo de asistencia (`olv200617@gmail.com`).
2. **Público:** Seleccionamos **Usuarios externos** (la app queda en modo de prueba para las cuentas autorizadas).
3. **Información de contacto:** Indicamos la dirección de correo de notificación.
4. **Finalizar:** Aceptamos la política de datos de usuario de las APIs de Google y pulsamos **Crear**.

**Explicación:** Para poder autorizar una cuenta personal `@gmail.com` sin pertenecer a una organización de Google Workspace, la aplicación OAuth debe marcarse como **Usuarios externos** en estado de prueba.

![Información de la app Rclone en Google Auth Platform](./capturas/08_oauth_info_app.png)

![Selección de tipo de público Usuarios externos](./capturas/09_oauth_publico_externos.png)

![Información de contacto del proyecto OAuth](./capturas/10_oauth_contacto.png)

![Aceptación de la política de datos de Google API](./capturas/11_oauth_finalizar_politica.png)

![Confirmación final de creación de pantalla de consentimiento](./capturas/12_oauth_finalizar_crear.png)

---

### 2.4. Usuarios de prueba y creación del ID de cliente OAuth

1. En la sección **Público / Usuarios de prueba**, añadimos nuestra cuenta (`olv200617@gmail.com`) mediante **+ Add users**.
2. En **Clientes**, pulsamos **+ Crear cliente**.
3. Elegimos **Tipo de aplicación: App de escritorio** y **Nombre: Rclone**, y pulsamos **Crear** para obtener nuestro `client_id` y `client_secret`.

**Explicación:** Mientras la aplicación no esté verificada públicamente por Google, solo las cuentas incluidas explícitamente en **Usuarios de prueba** podrán iniciar sesión. El tipo **App de escritorio** permite recibir el código de autorización en `http://127.0.0.1` automáticamente cuando `rclone` abre el navegador.

![Adición de usuario de prueba en Google Auth Platform](./capturas/13_oauth_usuarios_prueba.png)

![Pantalla Clientes para crear un nuevo ID de cliente OAuth](./capturas/14_oauth_clientes_crear.png)

![Creación del ID de cliente OAuth tipo App de escritorio](./capturas/15_oauth_crear_id_escritorio.png)

---

### 2.5. Permisos (`scope`), autorización automática en navegador y guardado del remoto

De vuelta en la terminal con el asistente `rclone config`:
- Introducimos nuestro `client_id` y `client_secret`.
- `scope> 1`: concedemos acceso completo a los archivos (`drive`), excluyendo la carpeta oculta de datos de aplicación.
- `service_account_file>`: dejamos vacío (pulsamos Enter) porque autenticaremos de forma interactiva.
- `Edit advanced config? n`: omitimos la configuración avanzada.
- `Use auto config? y`: `rclone` levanta un servidor temporal en `http://127.0.0.1:53682/`, abre el navegador, iniciamos sesión con nuestra cuenta autorizada y obtenemos `Success! All done. Please go back to rclone.`.
- `Configure this as a Shared Drive (Team Drive)? n`: indicamos que no es una unidad compartida.
- Confirmamos el resumen final con `y` (*Yes this is OK*) y comprobamos en `Current remotes` que aparece `gdrive` de tipo `drive` (saliendo finalmente con `q`).

> [!IMPORTANT]
> Por seguridad, en la captura de confirmación final (`18_rclone_config_completa.png`) se han ocultado los valores reales de `client_id`, `client_secret`, `access_token` y `refresh_token`.

![Selección de scope 1 y configuración de cuenta de servicio](./capturas/16_rclone_scope_config.png)

![Autorización OAuth completada con éxito en el navegador](./capturas/17_oauth_autorizacion_exito.png)

![Resumen final de configuración del remoto con tokens censurados](./capturas/18_rclone_config_completa.png)

![Lista de remotos configurados mostrando gdrive](./capturas/19_rclone_remoto_gdrive.png)

---

## 3) Comprobación del montaje y sincronización con Google Drive

```bash
mkdir -p ~/Escritorio/rclone
rclone mount gdrive:ASIR-RA4 ~/Escritorio/rclone --vfs-cache-mode writes --daemon
```

*(También se puede comprobar creando una carpeta local de prueba como `mkdir ~/Escritorio/rclone/HOLA` o desde el gestor de archivos).*

**Explicación:** Montamos la carpeta remota `ASIR-RA4` de nuestro remoto `gdrive` sobre el directorio local `/home/2asird/Escritorio/rclone/`. Al crear la carpeta `HOLA` en la unidad montada en el explorador de archivos local, comprobamos que aparece de forma inmediata en la interfaz web de Google Drive (`Mi unidad > ASIR-RA4 > HOLA`), validando tanto la autenticación OAuth como los permisos de lectura y escritura.

![Comprobación del montaje local y carpeta HOLA sincronizada en Google Drive](./capturas/20_comprobacion_montaje_drive.png)
