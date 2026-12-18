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

---

## Parte 4 — Configuración del remoto `dropbox` en `rclone`

### Paso 21 — Iniciar `rclone config` y crear un nuevo remoto llamado `dropbox`

```bash
rclone config
```
*(En el menú: `n` para crear un nuevo remoto y `name> dropbox`)*

**Qué se hace en esta captura:** Volvemos a ejecutar `rclone config` teniendo ya guardado el remoto `gdrive` (`Type: drive`). Seleccionamos la opción `n` (*New remote*) e introducimos `dropbox` como nombre del segundo remoto.

![Paso 21: Inicio de configuración del remoto dropbox en rclone config](./capturas/21_dropbox_rclone_config_inicio.png)

---

### Paso 22 — Seleccionar Dropbox (`Storage> 13`) y autorización automática

*(En el asistente: `Storage> 13`, `client_id>` vacío, `client_secret>` vacío, `Edit advanced config? n`, `Use auto config? y`)*

**Qué se hace en esta captura:** Elegimos la opción `13` correspondiente a **Dropbox**. En este caso dejamos vacíos `client_id>` y `client_secret>` (pulsando Enter para usar los parámetros por defecto de `rclone`), respondemos `n` a la configuración avanzada y `y` a `Use auto config?` para abrir el navegador y autorizar la cuenta mediante OAuth.

![Paso 22: Selección de Dropbox y parámetros de auto config](./capturas/22_dropbox_storage_13_autoconfig.png)

---

### Paso 23 — Autorización OAuth de Dropbox completada en el navegador

- **Acción:** Iniciar sesión en Dropbox en el navegador y conceder permiso a `rclone`.

**Qué se hace en esta captura:** Tras aprobar el acceso, Dropbox redirige al callback local de `rclone` (`localhost:53682/?code=...`) y el navegador muestra **`Success! All done. Please go back to rclone.`**, indicando que el token de acceso se ha recibido correctamente en la terminal.

![Paso 23: Confirmación de autorización OAuth de Dropbox en el navegador](./capturas/23_dropbox_oauth_exito.png)

---

### Paso 24 — Confirmar y verificar ambos remotos guardados (`dropbox` y `gdrive`)

*(En el asistente: `y` en `Yes this is OK`)*

**Qué se hace en esta captura:** Confirmamos la creación del remoto con `y` y `rclone` actualiza la tabla **Current remotes**, mostrando que ya tenemos dos remotos configurados y listos: `dropbox` (tipo `dropbox`) y `gdrive` (tipo `drive`).

![Paso 24: Lista de remotos con dropbox y gdrive configurados](./capturas/24_dropbox_remoto_guardado.png)

---

## Parte 5 — Cifrado de `rclone.conf` y verificación de los remotos

### Paso 25 — Comprobar la versión instalada con `rclone version`

```bash
rclone version
```

**Qué se hace en esta captura:** Ejecutamos el subcomando `rclone version` (equivalente a `rclone --version`) para dejar constancia de la versión de `rclone` (`v1.60.1-DEV`), el sistema operativo (`ubuntu 26.04`), el kernel (`7.0.0-48-generic`) y la arquitectura (`amd64`).

![Paso 25: Comprobación de versión con rclone version](./capturas/25_rclone_version_verificacion.png)

---

### Paso 26 — Comprobar que el fichero `rclone.conf` está cifrado con contraseña

```bash
cat ~/.config/rclone/rclone.conf
```

**Qué se hace en esta captura:** Mostramos el contenido de `~/.config/rclone/rclone.conf` tras proteger la configuración con contraseña (opción `s) Set configuration password` en `rclone config`). En lugar de mostrar los tokens OAuth en texto plano, aparece la cabecera **`# Encrypted rclone configuration File`** y **`RCLONE_ENCRYPT_V0:`** seguido de los datos cifrados.

![Paso 26: Contenido cifrado de rclone.conf](./capturas/26_rclone_conf_cifrado.png)

---

### Paso 27 — Listar los remotos configurados (`rclone listremotes`)

```bash
rclone listremotes
```

**Qué se hace en esta captura:** Ejecutamos `rclone listremotes`. Al estar cifrado `rclone.conf`, el programa solicita primero la contraseña (`Enter configuration password:`) y, tras validarla, lista los dos remotos disponibles: `dropbox:` y `gdrive:`.

![Paso 27: Listado de remotos con rclone listremotes](./capturas/27_rclone_listremotes.png)

---

### Paso 28 — Listar los directorios raíz de Google Drive (`rclone lsd gdrive:`)

```bash
rclone lsd gdrive:
```

**Qué se hace en esta captura:** Ejecutamos `rclone lsd gdrive:` (introduciendo la contraseña de configuración). Se listan todos los directorios principales de la cuenta de Google Drive (`2Asir`, `ASIR-RA4`, `Classroom`, `Cuaderno Practicas`, `Lengua`, `MD GTA`, `MD GTA V`, `Oposiciones`, `Pelis`) con su fecha de modificación.

![Paso 28: Listado de carpetas en gdrive con rclone lsd](./capturas/28_rclone_lsd_gdrive.png)

---

### Paso 29 — Listar los directorios raíz de Dropbox (`rclone lsd dropbox:`)

```bash
rclone lsd dropbox:
```

**Qué se hace en esta captura:** Ejecutamos `rclone lsd dropbox:` para verificar el acceso a la nube de Dropbox. Tras introducir la contraseña de configuración, el comando responde sin errores (sin salida porque la carpeta raíz de Dropbox está vacía).

![Paso 29: Comprobación de directorios en dropbox con rclone lsd](./capturas/29_rclone_lsd_dropbox.png)

---

### Paso 30 — Consultar cuota y espacio usado en Google Drive (`rclone about gdrive:`)

```bash
rclone about gdrive:
```

**Qué se hace en esta captura:** Consultamos con `rclone about gdrive:` la capacidad y el uso de almacenamiento de Google Drive: `Total: 5 TiB`, `Used: 64.907 GiB`, `Free: 4.928 TiB`, `Trashed: 243.496 KiB` y `Other: 8.464 GiB`.

![Paso 30: Espacio y cuota de Google Drive con rclone about](./capturas/30_rclone_about_gdrive.png)

---

### Paso 31 — Consultar cuota y espacio usado en Dropbox (`rclone about dropbox:`)

```bash
rclone about dropbox:
```

**Qué se hace en esta captura:** Consultamos con `rclone about dropbox:` la cuota y espacio disponible en Dropbox: `Total: 2 GiB`, `Used: 0 B` y `Free: 2 GiB`, confirmando que ambos remotos están operativos y protegidos con cifrado de configuración.

![Paso 31: Espacio y cuota de Dropbox con rclone about](./capturas/31_rclone_about_dropbox.png)

---

## Parte 6 — Transferencias, copias nube-a-nube y sincronización (`copy`, `check`, `sync`, `--backup-dir`, `bisync`)

### Paso 32 — Exportar la contraseña de configuración de `rclone` en memoria (`RCLONE_CONFIG_PASS`)

```bash
read -s -p "Password rclone: " RCLONE_CONFIG_PASS && export RCLONE_CONFIG_PASS && echo
```

**Qué se hace en esta captura:** Como `~/.config/rclone/rclone.conf` está cifrado, `read -s` lee de forma oculta (sin mostrar caracteres en pantalla ni dejarlos guardados en el historial de Bash) la contraseña y la exporta en la variable de entorno `RCLONE_CONFIG_PASS`. Así los siguientes comandos de `rclone` se ejecutan de forma desatendida sin volver a pedir la clave.

![Paso 32: Exportación segura de la contraseña en RCLONE_CONFIG_PASS](./capturas/32_export_rclone_config_pass.png)

---

### Paso 33 — Generar archivos de prueba y subirlos a Google Drive (`rclone copy` y `rclone ls`)

```bash
mkdir -p /tmp/asir-ra4
for i in $(seq -w 1 10); do echo "Fichero de texto $i" > /tmp/asir-ra4/doc_$i.txt; done
for i in $(seq -w 1 5); do printf "id,valor\n%s,dato%s\n" "$i" "$i" > /tmp/asir-ra4/datos_$i.csv; done
for i in $(seq -w 1 4); do head -c 100K /dev/urandom > /tmp/asir-ra4/binario_$i.bin; done
head -c 60M /dev/urandom > /tmp/asir-ra4/grande_60MB.bin

rclone copy /tmp/asir-ra4 gdrive:ASIR-RA4 -P
rclone ls gdrive:ASIR-RA4
```

**Qué se hace en esta captura:** Creamos un conjunto de 20 ficheros locales en `/tmp/asir-ra4` (10 `.txt`, 5 `.csv`, 4 binarios de 100 KiB y 1 binario de 60 MiB), los copiamos a `gdrive:ASIR-RA4` mostrando el progreso con `-P` (`60.391 MiB` transferidos en `12.4s`, `20/20` al 100%) y comprobamos con `rclone ls gdrive:ASIR-RA4` su tamaño exacto y nombre en Google Drive.

![Paso 33: Creación de archivos de prueba y copia hacia gdrive:ASIR-RA4](./capturas/33_crear_ficheros_y_copy_gdrive.png)

---

### Paso 34 — Listado en Google Drive con un documento nativo de Google Docs (`-1`)

```bash
rclone ls gdrive:ASIR-RA4
```

**Qué se hace en esta captura:** Volvemos a listar `gdrive:ASIR-RA4` tras añadir desde la web un documento nativo de Google Docs (`Documento sin título.docx`). `rclone ls` lo muestra con tamaño **`-1`** porque los documentos nativos de Google Workspace no tienen un tamaño fijo en bytes hasta que se exportan.

![Paso 34: Listado en gdrive mostrando documento nativo de Google Docs con tamaño -1](./capturas/34_ls_gdrive_con_google_doc.png)

---

### Paso 35 — Copia nube-a-nube de Google Drive a Dropbox y comprobación (`rclone copy` y `rclone check`)

```bash
rclone copy gdrive:ASIR-RA4 dropbox:ASIR-RA4 -P
rclone check gdrive:ASIR-RA4 dropbox:ASIR-RA4
```

**Qué se hace en esta captura:** Copiamos directamente los 21 ficheros desde Google Drive hasta Dropbox (`60.403 MiB` en `24.9s`) y ejecutamos `rclone check` para validar la integridad de la copia. `rclone check` reporta **`0 differences found`** y **`21 matching files`**, aunque muestra `<3>ERROR : No common hash found - not using a hash for checks` porque Google Drive usa MD5/SHA1/SHA256 y Dropbox utiliza su propio algoritmo de hash por bloques (`DropboxHash`), por lo que la comprobación se realiza por tamaño y existencia.

![Paso 35: Copia nube a nube de gdrive a dropbox y verificación con check](./capturas/35_copy_y_check_gdrive_a_dropbox.png)

---

### Paso 36 — Borrado y modificación remota en el origen (`deletefile` y `rcat`)

```bash
rclone deletefile gdrive:ASIR-RA4/doc_01.txt
rclone deletefile gdrive:ASIR-RA4/doc_02.txt
echo "Contenido modificado en Drive" | rclone rcat gdrive:ASIR-RA4/doc_03.txt
```

**Qué se hace en esta captura:** Eliminamos dos ficheros en Google Drive (`doc_01.txt` y `doc_02.txt`) con `rclone deletefile` y sobrescribimos `doc_03.txt` directamente mediante entrada estándar con `rclone rcat` para preparar cambios reales antes de sincronizar con Dropbox.

![Paso 36: Borrado de archivos con deletefile y edición remota con rcat](./capturas/36_deletefile_y_rcat_gdrive.png)

---

### Paso 37 — Simulación de sincronización unidireccional (`rclone sync --dry-run -v`)

```bash
rclone sync gdrive:ASIR-RA4 dropbox:ASIR-RA4 --dry-run -v
```

**Qué se hace en esta captura:** Simulamos un `sync` desde Google Drive hacia Dropbox usando `--dry-run -v` sin alterar ningún fichero todavía. `rclone` anticipa las operaciones exactas que haría para dejar el destino idéntico al origen: copiar `doc_03.txt` y `Documento sin título.docx` (*Skipped copy as --dry-run is set*) y borrar `doc_01.txt` y `doc_02.txt` (*Skipped delete as --dry-run is set*).

![Paso 37: Simulación de rclone sync con --dry-run](./capturas/37_sync_dry_run.png)

---

### Paso 38 — Sincronización real entre Google Drive y Dropbox (`rclone sync -v`)

```bash
rclone sync gdrive:ASIR-RA4 dropbox:ASIR-RA4 -v
```

**Qué se hace en esta captura:** Ejecutamos la sincronización real sin `--dry-run`. En `6.9s` (`21` comprobaciones), `rclone` reemplaza `doc_03.txt`, copia `Documento sin título.docx` y elimina definitivamente `doc_01.txt` y `doc_02.txt` en Dropbox para igualar ambos directorios.

![Paso 38: Ejecución real de rclone sync entre gdrive y dropbox](./capturas/38_sync_real.png)

---

### Paso 39 — Sincronización segura con papelera de respaldo (`--backup-dir`)

```bash
rclone deletefile gdrive:ASIR-RA4/doc_04.txt
echo "Otro cambio para backup-dir" | rclone rcat gdrive:ASIR-RA4/doc_05.txt
rclone sync gdrive:ASIR-RA4 dropbox:ASIR-RA4 --backup-dir dropbox:papelera-ra4 -v
rclone ls dropbox:papelera-ra4
```

**Qué se hace en esta captura:** Borramos `doc_04.txt` y modificamos `doc_05.txt` en Google Drive, y sincronizamos hacia Dropbox añadiendo `--backup-dir dropbox:papelera-ra4`. En lugar de destruir los archivos afectados en destino, `rclone` mueve *server-side* tanto la versión anterior de `doc_05.txt` como el borrado `doc_04.txt` a `dropbox:papelera-ra4`, lo que comprobamos al final con `rclone ls dropbox:papelera-ra4` (`20 doc_04.txt` y `20 doc_05.txt`).

![Paso 39: Sincronización con --backup-dir conservando archivos en papelera-ra4](./capturas/39_sync_backup_dir_papelera.png)

---

### Paso 40 — Inicialización de sincronización bidireccional (`rclone bisync --resync`)

```bash
rclone bisync gdrive:ASIR-RA4 dropbox:ASIR-RA4 --resync -v
```

**Qué se hace en esta captura:** Inicializamos la base de estado para sincronización bidireccional entre Google Drive (`Path1`) y Dropbox (`Path2`) usando `--resync`. `rclone bisync` alinea ambos extremos (`18/18` comprobaciones en `3.2s`) y finaliza con **`Bisync successful`**, generando los listados `.lst` de referencia en `~/.cache/rclone/bisync/`.

![Paso 40: Inicialización de sincronización bidireccional con rclone bisync --resync](./capturas/40_bisync_resync_inicial.png)

---

### Paso 41 — Sincronización bidireccional con cambios en ambos lados (`rclone bisync`)

```bash
rclone bisync gdrive:ASIR-RA4 dropbox:ASIR-RA4 -v
rclone ls gdrive:ASIR-RA4 | grep desde_
rclone ls dropbox:ASIR-RA4 | grep desde_
```

**Qué se hace en esta captura:** Tras crear ficheros nuevos en ambos lados (`desde_drive.txt` en Google Drive y `desde_dropbox.txt` en Dropbox), ejecutamos `rclone bisync` sin `--resync`. Observamos que copia `desde_dropbox.txt` hacia Google Drive (`Path1`) y `desde_drive.txt` hacia Dropbox (`Path2`), por lo que el `rclone ls ... | grep desde_` final confirma que ambos ficheros existen en las dos nubes. También se aprecia el error al validar listados (`Ignoring incorrect line: -1 ... Documento sin título.docx` / `Bisync critical error`), motivado por el tamaño `-1` que reporta el documento nativo de Google Docs en `Path1`.

![Paso 41: Propagación bidireccional con bisync entre gdrive y dropbox](./capturas/41_bisync_cambios_ambos_lados.png)

---

## Parte 7 — Rendimiento: Control de ancho de banda (`--bwlimit`) y paralelismo (`--transfers`)

### Paso 42 — Comparativa de limitación de ancho de banda (`--bwlimit 512k` frente a `--bwlimit 2M`)

```bash
rclone copy /tmp/asir-ra4/grande_60MB.bin dropbox:test-bwlimit/512k --bwlimit 512k -P
rclone copy /tmp/asir-ra4/grande_60MB.bin dropbox:test-bwlimit/2M --bwlimit 2M -P
```

**Qué se hace en esta captura:** Subimos el archivo de `60 MiB` (`grande_60MB.bin`) a Dropbox aplicando dos topes de velocidad distintos:
- Con `--bwlimit 512k`, la transferencia se estabiliza en `477.851 KiB/s` y tarda **`2m2.2s`**.
- Con `--bwlimit 2M`, sube a `1.848 MiB/s` y completa el envío en **`31.8s`** (casi 4 veces más rápido), demostrando el control de caudal para no saturar la red.

![Paso 42: Comparativa de velocidad con --bwlimit 512k vs 2M](./capturas/42_bwlimit_512k_vs_2M.png)

---

### Paso 43 — Limitación horaria dinámica (`--bwlimit "08:00,512k 15:00,off"`)

```bash
rclone copy gdrive:ASIR-RA4 dropbox:ASIR-RA4 --bwlimit "08:00,512k 15:00,off" --dry-run -v
```

**Qué se hace en esta captura:** Probamos la programación de ancho de banda por franjas horarias (`08:00` a `15:00` limitado a `512 KiB/s`, y sin límite `off` a partir de las `15:00`). En la salida de registro queda reflejado **`Starting bandwidth limiter at 512Ki Byte/s`** al encontrarse dentro del horario laboral restringido.

![Paso 43: Prueba de límite de ancho de banda por franja horaria](./capturas/43_bwlimit_franja_horaria.png)

---

### Paso 44 — Comparativa de transferencias paralelas (`--transfers 1` frente a `--transfers 8`)

```bash
rclone copy /tmp/asir-ra4 dropbox:test-transfers/t1 --exclude grande_60MB.bin --transfers 1 -P
rclone copy /tmp/asir-ra4 dropbox:test-transfers/t8 --exclude grande_60MB.bin --transfers 8 -P
```

**Qué se hace en esta captura:** Excluimos el fichero de 60 MiB (`--exclude grande_60MB.bin`) para medir el rendimiento subiendo los 19 archivos pequeños (`400.278 KiB` en total):
- Con `--transfers 1` (secuencial, 1 archivo cada vez), tarda **`38.9s`** (`6.052 KiB/s`).
- Con `--transfers 8` (hasta 8 archivos simultáneos), reduce la latencia por archivo y termina en **`8.0s`** (`57.182 KiB/s`), casi 5 veces más rápido.

![Paso 44: Comparativa de paralelismo con --transfers 1 vs 8](./capturas/44_transfers_1_vs_8.png)

---

## Parte 8 — Cifrado de archivos en la nube con remoto `crypt` (`seguro:`)

### Paso 45 — Subida y comprobación de cifrado transparente sobre Dropbox (`seguro:` vs `dropbox:cifrado`)

```bash
for i in 1 2 3; do echo "Archivo secreto $i" | rclone rcat seguro:secreto_$i.txt; done
rclone ls seguro:
rclone ls dropbox:cifrado
```

**Qué se hace en esta captura:** Enviamos tres ficheros (`secreto_1.txt`, `secreto_2.txt`, `secreto_3.txt`) mediante `rclone rcat` al remoto cifrado `seguro:` (tipo `crypt` apuntando a `dropbox:cifrado`). Al listar con `rclone ls seguro:`, `rclone` descifra los nombres al vuelo y muestra `18 secreto_1.txt`, `18 secreto_2.txt` y `18 secreto_3.txt`; en cambio, al listar directamente el almacenamiento subyacente (`rclone ls dropbox:cifrado`), comprobamos que tanto los nombres como el contenido quedan totalmente cifrados en Dropbox (`66 03nooc4ds4ko1rkq3aumcs2dak`, `66 tvdo4p4jqfbuee2j38a35o7fb0`, `66 vvs32icfjr84j26n81hmrafo00`).

![Paso 45: Comparación de archivos descifrados en seguro: frente a cifrados en dropbox:cifrado](./capturas/45_crypt_remoto_seguro_dropbox.png)

---

## Parte 9 — Publicación de remotos (`serve http`, `serve webdav`) e Interfaz Web (`rcd --rc-web-gui`)

### Paso 46 — Publicar Google Drive como servidor HTTP de solo lectura con autenticación

```bash
rclone serve http gdrive:ASIR-RA4 --addr :8080 --read-only --user asir --pass 1234
```

**Qué se hace en esta captura:** Lanzamos un servidor HTTP embebido con `rclone serve http` exponiendo la carpeta remota `gdrive:ASIR-RA4` en el puerto `8080`, protegido en modo solo lectura (`--read-only`) y con autenticación básica HTTP (`--user asir --pass 1234`).

![Paso 46: Arranque de rclone serve http en el puerto 8080](./capturas/46_serve_http_gdrive.png)

---

### Paso 47 — Verificación en el navegador del listado HTTP (`http://172.26.19.58:8080`)

- **Acción:** Acceder desde el navegador web a `http://172.26.19.58:8080` e iniciar sesión con las credenciales configuradas (`asir` / `1234`).

**Qué se hace en esta captura:** Comprobamos en el navegador que el servidor HTTP de `rclone` muestra el índice navegable de `gdrive:ASIR-RA4` con todos los ficheros (`binario_1..4.bin`, `datos_1..5.csv`, `desde_drive.txt`, `desde_dropbox.txt`, `doc_03..10.txt`, `Documento sin título.docx` y `grande_60MB.bin`), su tamaño y fecha de modificación.

![Paso 47: Navegador accediendo al servidor HTTP de rclone en el puerto 8080](./capturas/47_navegador_serve_http_8080.png)

---

### Paso 48 — Publicar Dropbox por WebDAV y montarlo desde el gestor de archivos (Nautilus)

```bash
rclone serve webdav dropbox:ASIR-RA4 --addr :8080 --user asir --pass 1234
```

**Qué se hace en esta captura:** Exponemos `dropbox:ASIR-RA4` mediante el protocolo **WebDAV** en el puerto `8080` (`WebDav Server started on http://[::]:8080/`) y, en la ventana inferior del gestor de archivos **Archivos** (Nautilus), conectamos a `dav://172.26.19.58:8080` para explorar y operar con todos los ficheros de Dropbox como si fuera una carpeta local de red.

![Paso 48: Servidor WebDAV con rclone y acceso gráfico desde Archivos](./capturas/48_serve_webdav_dropbox_nautilus.png)

---

### Paso 49 — Arrancar la interfaz web oficial de `rclone` (`rclone rcd --rc-web-gui`)

```bash
rclone rcd --rc-web-gui --rc-user asir --rc-pass 1234
```

**Qué se hace en esta captura:** Iniciamos el demonio de control remoto con interfaz web (`--rc-web-gui`). Como es la primera ejecución, `rclone` descarga automáticamente el paquete `rclone-webui-react` (`v2.0.5`, `4.763.452` bytes), lo descomprime en `~/.cache/rclone/webui/` y levanta el panel web protegido con usuario/contraseña en **`http://localhost:5572/`**.

![Paso 49: Descarga automática y arranque de la Web GUI de rclone en el puerto 5572](./capturas/49_rcd_web_gui_arranque.png)

---

### Paso 50 — Exploración gráfica de remotos desde la Web GUI (`localhost:5572`)

- **Acción:** Abrir `http://localhost:5572/#/remoteExplorer` e iniciar sesión en la Web GUI con `asir` / `1234`.

**Qué se hace en esta captura:** Visualizamos la pestaña **Explorer** de `rclone` abierta sobre el remoto **`gdrive:/`**, mostrando las carpetas de la nube (`2Asir` y `ASIR-RA4`), sus fechas y acciones rápidas sin necesidad de usar la línea de comandos.

![Paso 50: Explorador gráfico de gdrive en la Web GUI de rclone](./capturas/50_rclone_web_gui_explorer.png)

---

## Parte 10 — Automatización de copias diarias con `systemd --user` (`service` + `timer`)

### Paso 51 — Creación del servicio y temporizador diario, ejecución de prueba y verificación del log

```bash
mkdir -p ~/.config/systemd/user

cat <<EOF > ~/.config/systemd/user/rclone-backup.service
[Unit]
Description=Copia diaria de Google Drive a Dropbox con rclone
After=network-online.target

[Service]
Type=oneshot
EnvironmentFile=%h/.config/rclone/rclone.env
ExecStart=$(which rclone) copy gdrive:ASIR-RA4 dropbox:ASIR-RA4 --log-file=%h/rclone-backup.log --log-level INFO
EOF

cat <<EOF > ~/.config/systemd/user/rclone-backup.timer
[Unit]
Description=Temporizador diario para copia rclone

[Timer]
OnCalendar=*-*-* 22:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now rclone-backup.timer
systemctl --user start rclone-backup.service
systemctl --user list-timers rclone-backup.timer
cat ~/rclone-backup.log
```

**Qué se hace en esta captura:** Creamos la pareja de unidades de usuario de `systemd`:
- `rclone-backup.service` (`Type=oneshot`): lee la contraseña de `~/.config/rclone/rclone.env` mediante `EnvironmentFile` y ejecuta `rclone copy gdrive:ASIR-RA4 dropbox:ASIR-RA4` registrando la salida en `~/rclone-backup.log`.
- `rclone-backup.timer`: programa la ejecución diaria a las **`22:00:00`** (`OnCalendar=*-*-* 22:00:00`, con `Persistent=true` para recuperar copias pendientes si el equipo estaba apagado).
Finalmente recargamos `systemd --user`, habilitamos el timer, lanzamos una ejecución manual con `start rclone-backup.service`, comprobamos en `list-timers` la próxima ejecución programada (`Fri 2026-12-18 22:00:00 CET`) y verificamos en `~/rclone-backup.log` que la tarea finalizó sin errores (`Checks: 20 / 20, 100%`, `1.5s`).

![Paso 51: Servicio y timer systemd --user para copia diaria automática y log de verificación](./capturas/51_systemd_user_backup_timer_log.png)
