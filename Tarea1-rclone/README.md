# Tarea 1 — Instalación, Configuración OAuth y Montaje con `rclone`

**Módulo:** Seguridad y Alta Disponibilidad (2º ASIR)  
**Alumno:** Óscar Lavado ([Mr-Folio](https://github.com/Mr-Folio))  
**Índice principal:** [Volver al repositorio Seguridad-Tareas](../README.md)

---

## Parte 1 — Instalación de `rclone`

### Paso 1 — Comprobar disponibilidad de `rclone` en los repositorios APT

```bash
sudo apt policy rclone
```

**Qué se hace en esta captura:** Consultamos con `apt policy` si `rclone` está instalado actualmente (`Instalados: (ninguno)`) y qué versión candidata ofrecen los repositorios oficiales de Ubuntu (`1.60.1+dfsg-4ubuntu3.2` desde `resolute-updates` y `resolute-security`).

![Paso 1: Comprobación de disponibilidad de rclone con apt policy](./capturas/01_apt_policy_rclone.png)

---

### Paso 2 — Instalar el paquete `rclone`

```bash
sudo apt install rclone
```

**Qué se hace en esta captura:** Descargamos (17,3 MB) e instalamos el paquete `rclone` desde los repositorios de Ubuntu mediante `apt install`, preparando el paquete para su desempaquetado en el sistema.

![Paso 2: Instalación de rclone mediante apt](./capturas/02_apt_install_rclone.png)

---

### Paso 3 — Verificar la versión instalada

```bash
rclone --version
```

**Qué se hace en esta captura:** Comprobamos que el binario `rclone` responde correctamente tras la instalación y vemos sus detalles técnicos: `rclone v1.60.1-DEV`, sistema operativo `ubuntu 26.04 (64 bit)`, kernel `7.0.0-48-generic`, arquitectura `amd64` y compilación con `go1.26.0`.

![Paso 3: Verificación de versión con rclone --version](./capturas/03_rclone_version.png)

---

## Parte 2 — Configuración del remoto `gdrive` y credenciales OAuth en Google Cloud

### Paso 4 — Iniciar `rclone config` y crear el nuevo remoto `gdrive`

```bash
rclone config
```
*(En el asistente: `n` para crear un nuevo remoto y `name> gdrive`)*

**Qué se hace en esta captura:** Al lanzar `rclone config` por primera vez, detecta que aún no existe `/home/2asird/.config/rclone/rclone.conf`. Elegimos `n` (*New remote*), le damos el nombre `gdrive` y se despliega la lista numerada `Option Storage` con todos los proveedores de almacenamiento compatibles.

![Paso 4: Inicio de rclone config y creación del remoto gdrive](./capturas/04_rclone_config_inicio.png)

---

### Paso 5 — Seleccionar Google Drive (`Storage> 18`)

*(En el asistente: `Storage> 18`)*

**Qué se hace en esta captura:** Introducimos el número `18` correspondiente a **Google Drive**. A continuación `rclone` muestra `Option client_id` recomendando crear nuestro propio `Client ID` de Google en lugar de dejarlo vacío (lo cual usaría una clave interna compartida de bajo rendimiento). Por eso pasamos a Google Cloud Console para generarlo.

![Paso 5: Selección de Google Drive y solicitud de client_id](./capturas/05_rclone_storage_gdrive.png)

---

### Paso 6 — Crear un proyecto nuevo en Google Cloud Console

- **Acción:** En Google Cloud Console → **Proyecto nuevo**, escribimos **Nombre del proyecto:** `Rclone` (sin organización) y pulsamos **Crear**.

**Qué se hace en esta captura:** Creamos un proyecto aislado en Google Cloud llamado `Rclone` (con ID generado `zippy-elf-517907-p2`) que contendrá únicamente la configuración de API y credenciales OAuth para nuestro cliente `rclone`.

![Paso 6: Creación del proyecto Rclone en Google Cloud](./capturas/06_gcloud_nuevo_proyecto.png)

---

### Paso 7 — Habilitar la API de Google Drive en el proyecto

- **Acción:** Dentro del proyecto `Rclone`, abrimos el panel de la API de Drive y pulsamos **Habilitar**.

**Qué se hace en esta captura:** Accedemos a **Detalles del producto** para habilitar el uso de la API de Google Drive dentro del proyecto `Rclone`, paso previo obligatorio para que `rclone` pueda autenticar y gestionar archivos de Drive.

![Paso 7: Habilitación de la API de Google Drive](./capturas/07_gcloud_habilitar_api.png)

---

### Paso 8 — Configurar la pantalla de consentimiento OAuth: Información de la app

- **Acción:** En **Google Auth Platform → Descripción general → Configuración de proyectos**, rellenamos el paso **1. Información de la app**:
  - Nombre de la aplicación: `Rclone`
  - Correo electrónico de asistencia: `olv200617@gmail.com`

**Qué se hace en esta captura:** Iniciamos la configuración de la aplicación OAuth definiendo el nombre visible que aparecerá al pedir autorización (`Rclone`) y el correo electrónico de soporte.

![Paso 8: Información de la app Rclone en Google Auth Platform](./capturas/08_oauth_info_app.png)

---

### Paso 9 — Configurar la pantalla de consentimiento: Público (`Usuarios externos`)

- **Acción:** En el paso **2. Público**, seleccionamos **Usuarios externos**.

**Qué se hace en esta captura:** Como estamos utilizando una cuenta personal `@gmail.com` (sin organización de Google Workspace), marcamos **Usuarios externos**. La aplicación quedará inicialmente en modo de prueba y solo permitirá iniciar sesión a las cuentas que agreguemos a la lista de usuarios de prueba.

![Paso 9: Selección de tipo de público Usuarios externos](./capturas/09_oauth_publico_externos.png)

---

### Paso 10 — Configurar la pantalla de consentimiento: Información de contacto

- **Acción:** En el paso **3. Información de contacto**, introducimos `olv200617@gmail.com` y pulsamos **Siguiente**.

**Qué se hace en esta captura:** Indicamos la dirección de correo electrónico donde Google enviará notificaciones administrativas sobre cambios o avisos en el proyecto OAuth, avanzando al último paso del asistente.

![Paso 10: Información de contacto del proyecto OAuth](./capturas/10_oauth_contacto.png)

---

### Paso 11 — Aceptar la política de datos de las APIs de Google

- **Acción:** En el paso **4. Finalizar**, marcamos **Acepto la Política de Datos del Usuario de los Servicios de las APIs de Google** y pulsamos **Continuar**.

**Qué se hace en esta captura:** Aceptamos los términos de privacidad y uso de datos exigidos por Google antes de que quede habilitado el botón final de creación de la pantalla de consentimiento.

![Paso 11: Aceptación de la política de datos de Google API](./capturas/11_oauth_finalizar_politica.png)

---

### Paso 12 — Finalizar y crear la configuración de consentimiento

- **Acción:** En el paso **4. Finalizar** (ya validado con el icono azul de verificación), pulsamos **Crear**.

**Qué se hace en esta captura:** Confirmamos la creación definitiva de la pantalla de consentimiento de la app `Rclone` en Google Auth Platform.

![Paso 12: Confirmación final de creación de pantalla de consentimiento](./capturas/12_oauth_finalizar_crear.png)

---

### Paso 13 — Añadir usuario de prueba autorizado

- **Acción:** En **Usuarios de prueba**, pulsamos **+ Add users** y añadimos `olv200617@gmail.com`.

**Qué se hace en esta captura:** Registramos nuestra propia cuenta de Google dentro de la lista de **Usuarios de prueba**. Sin este paso, Google bloquearía el inicio de sesión de `rclone` con un error de acceso al encontrarse la aplicación sin verificación pública.

![Paso 13: Adición de usuario de prueba en Google Auth Platform](./capturas/13_oauth_usuarios_prueba.png)

---

### Paso 14 — Abrir el apartado de Clientes para crear credenciales OAuth

- **Acción:** En el menú lateral de **Google Auth Platform**, entramos en **Clientes** y pulsamos **+ Crear cliente**.

**Qué se hace en esta captura:** Accedemos a la vista de gestión de **IDs de cliente de OAuth 2.0** (donde todavía no hay ningún cliente creado) para generar el `client_id` y el `client_secret` que nos pedía `rclone`.

![Paso 14: Pantalla Clientes para crear un nuevo ID de cliente OAuth](./capturas/14_oauth_clientes_crear.png)

---

### Paso 15 — Crear el ID de cliente OAuth de tipo `App de escritorio`

- **Acción:** En **Crear ID de cliente de OAuth**, elegimos:
  - **Tipo de aplicación:** `App de escritorio`
  - **Nombre:** `Rclone`
  - Pulsamos **Crear**.

**Qué se hace en esta captura:** Generamos un cliente OAuth de tipo **App de escritorio** llamado `Rclone`, que permite que el navegador devuelva automáticamente el código de autorización al servidor local temporal que abre `rclone` en `127.0.0.1`. Tras pulsar **Crear**, copiamos el `client_id` y el `client_secret` generados.

![Paso 15: Creación del ID de cliente OAuth tipo App de escritorio](./capturas/15_oauth_crear_id_escritorio.png)

---

### Paso 16 — Seleccionar el nivel de permisos (`scope> 1`) y continuar en terminal

*(En el asistente `rclone config`: tras pegar `client_id` y `client_secret`, elegimos `scope> 1`, dejamos vacío `service_account_file>` y llegamos a `Edit advanced config?`)*

**Qué se hace en esta captura:** De vuelta en la terminal con `rclone config`, seleccionamos el alcance `1` (`drive` — acceso completo de lectura y escritura sobre todos los archivos de Google Drive, excepto la carpeta oculta de datos de aplicación), dejamos en blanco `service_account_file>` porque usaremos inicio de sesión interactivo OAuth y nos situamos en `Edit advanced config?`.

![Paso 16: Selección de scope 1 y configuración de cuenta de servicio](./capturas/16_rclone_scope_config.png)

---

### Paso 17 — Autorización completada con éxito en el navegador

- **Acción:** Tras aceptar la configuración automática en `rclone`, iniciamos sesión en la ventana del navegador con nuestra cuenta de prueba y concedemos permisos a la app `Rclone`.

**Qué se hace en esta captura:** Google valida el inicio de sesión y redirige al servidor local de `rclone` (`http://127.0.0.1:53682`), mostrando en el navegador el mensaje **`Success! All done. Please go back to rclone.`** que confirma que el código OAuth ya se ha entregado a la terminal.

![Paso 17: Autorización OAuth completada con éxito en el navegador](./capturas/17_oauth_autorizacion_exito.png)

---

### Paso 18 — Confirmación final del remoto y recepción de tokens OAuth

*(En el asistente: `Edit advanced config? n`, `Use auto config? y`, `Configure this as a Shared Drive? n`)*

**Qué se hace en esta captura:** Vemos la secuencia completa en la terminal: al responder `y` a `Use auto config?`, `rclone` muestra `Waiting for code...` y `Got code` al recibir la autorización del navegador; después respondemos `n` a *Shared Drive (Team Drive)* y `rclone` imprime el bloque `Configuration complete` con `type: drive`, `scope: drive` y los tokens generados, preguntando finalmente `Keep this "gdrive" remote?`.

> [!IMPORTANT]
> Por seguridad, en esta captura se han ocultado los valores reales de `client_id`, `client_secret`, `access_token` y `refresh_token`.

![Paso 18: Resumen final de configuración del remoto con tokens censurados](./capturas/18_rclone_config_completa.png)

---

### Paso 19 — Verificación del remoto `gdrive` guardado

*(En el asistente: `y` para guardar y resumen `Current remotes` antes de salir con `q`)*

**Qué se hace en esta captura:** Tras confirmar con `y`, `rclone config` muestra la tabla **Current remotes** con el remoto `gdrive` de tipo `drive` ya registrado en `~/.config/rclone/rclone.conf`, listo para usar tras salir con `q`.

![Paso 19: Lista de remotos configurados mostrando gdrive](./capturas/19_rclone_remoto_gdrive.png)

---

## Parte 3 — Comprobación del montaje y sincronización con Google Drive

### Paso 20 — Montaje en `/home/2asird/Escritorio/rclone` y prueba de sincronización (`HOLA`)

```bash
mkdir -p ~/Escritorio/rclone
rclone mount gdrive:ASIR-RA4 ~/Escritorio/rclone --vfs-cache-mode writes --daemon
```

**Qué se hace en esta captura:** Comprobamos en paralelo que el montaje funciona correctamente: en el gestor de archivos (parte derecha) aparece montada la unidad `rclone` en `/home/2asird/Escritorio/rclone/` (`5,4 TB libre`) con la carpeta recién creada `HOLA`, y en el navegador web (parte izquierda) dentro de Google Drive (`Mi unidad > ASIR-RA4`) aparece reflejada inmediatamente esa misma carpeta `HOLA`, verificando la sincronización bidireccional.

![Paso 20: Comprobación del montaje local y carpeta HOLA sincronizada en Google Drive](./capturas/20_comprobacion_montaje_drive.png)
