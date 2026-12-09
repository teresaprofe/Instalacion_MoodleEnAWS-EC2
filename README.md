# Práctica: instalación de Moodle en una instancia EC2 (AWS Academy)

## Índice

1. [Objetivos](#1-objetivos)
2. [Requisitos previos](#2-requisitos-previos)
3. [Arquitectura](#3-arquitectura-que-vamos-a-montar)
4. [Parte A: laboratorio e instancia](#4-parte-a-preparar-el-laboratorio-y-lanzar-la-instancia)
5. [Parte B: pila LAMP](#5-parte-b-instalar-la-pila-lamp)
6. [Parte C: instalar Moodle](#6-parte-c-instalar-moodle)
7. [Parte D: verificación](#7-parte-d-verificación)
8. [Lista de comprobación](#8-lista-de-comprobación)
9. [Cierre del laboratorio](#9-cierre-del-laboratorio)
10. [Entrega](#10-entrega)


---

## 1. Objetivos

Al terminar la práctica serás capaz de:

- Lanzar y configurar una instancia EC2 en AWS Academy Learner Lab.
- Configurar un Security Group con las reglas mínimas necesarias.
- Instalar y configurar una pila LAMP (Linux, Apache, MariaDB y PHP).
- Instalar Moodle y dejarlo funcionando con su tarea programada (cron).
- Documentar el proceso con capturas de pantalla.

## 2. Requisitos previos

- Acceso al curso de **AWS Academy Learner Lab** de tu centro.
- Un cliente SSH (terminal de Linux/macOS, PowerShell o MobaXterm/PuTTY en Windows).
- Conocimientos básicos de línea de comandos Linux.

## 3. Arquitectura que vamos a montar

Todo el servicio irá en **una sola máquina**:

| Elemento | Valor |
|---|---|
| Región | us-east-1 (N. Virginia), la que usa Learner Lab |
| Sistema operativo | Ubuntu Server 24.04 LTS |
| Tipo de instancia | t3.small (2 GB de RAM) |
| Disco | 20 GB gp3 |
| Servidor web | Apache 2 |
| Base de datos | MariaDB |
| PHP | 8.3 |
| Moodle | 5.3 LTS (rama `MOODLE_503_STABLE`) |
| Puertos | 22 (SSH, solo tu IP), 80 (HTTP) y 443 (HTTPS) |

> [!IMPORTANT]
> Cuando termina la sesión del laboratorio, las instancias se **paran** (no se borran) y su IP pública **cambia** al arrancarlas de nuevo. Por eso usaremos una **IP elástica**. Vigila también el presupuesto del laboratorio (indicado arriba a la izquierda en la consola del lab).

---

## 4. Parte A: preparar el laboratorio y lanzar la instancia

### Paso 1. Iniciar el laboratorio

1. Entra en tu curso de AWS Academy y abre **Learner Lab**.
2. Pulsa **Start Lab** y espera a que el círculo junto a **AWS** se ponga **verde**.
3. Pulsa en **AWS** para abrir la consola.

### Paso 2. Lanzar la instancia EC2

1. En la consola, busca **EC2** y pulsa **Lanzar instancia**.
2. **Nombre:** `moodle-TUNOMBRE`.
3. **AMI:** Ubuntu Server 24.04 LTS (64 bits, x86).
4. **Tipo de instancia:** `t3.small`.
5. **Par de claves:** selecciona `vockey` (el que proporciona Learner Lab). Descarga el `.pem` desde el panel de Learner Lab (botón **Download PEM**) si no lo tienes.
6. **Configuración de red → Editar:** crea un nuevo Security Group llamado `sg-moodle` con estas reglas de entrada:
   - SSH (22): origen **Mi IP**
   - HTTP (80): origen 0.0.0.0/0
   - HTTPS (443): origen 0.0.0.0/0
7. **Almacenamiento:** 20 GiB, tipo gp3.
8. Pulsa **Lanzar instancia**.

> 📸 **CAPTURA 1:** Reglas de entrada del Security Group `sg-moodle`.
>
> <!-- ![Captura 1](images/captura-01.png) -->

### Paso 3. Asignar una IP elástica

1. En EC2 → **Direcciones IP elásticas** → **Asignar dirección IP elástica** → **Asignar**.
2. Selecciónala → **Acciones → Asociar dirección IP elástica** → elige tu instancia → **Asociar**.
3. Anota la IP: `____________________`

> 📸 **CAPTURA 2:** IP elástica asociada a tu instancia.
>
> <!-- ![Captura 2](images/captura-02.png) -->

### Paso 4. Conectarte por la instancia desde un SSH

```bash
chmod 400 labsuser.pem
ssh -i labsuser.pem ubuntu@TU_IP_ELASTICA
```

(El nombre del archivo `.pem` puede variar según lo que hayas descargado.)

> 📸 **CAPTURA 3:** Terminal conectada a la instancia mostrando el prompt `ubuntu@ip-...`.
>
> <!-- ![Captura 3](images/captura-03.png) -->

---

## 5. Parte B: instalar la pila LAMP

### Paso 5. Actualizar el sistema e instalar paquetes

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y apache2 mariadb-server git unzip \
  php php-cli libapache2-mod-php php-mysql php-xml php-mbstring \
  php-curl php-zip php-gd php-intl php-soap php-opcache
```

Comprueba las versiones y que la extensión `sodium` está disponible:

```bash
php -v
php -m | grep -i sodium
mariadb --version
apache2 -v
```
📸 CAPTURA 4: Salida de php -v y php -m | grep -i sodium.

<!-- ![Captura 4](images/captura-04.png) -->

### Paso 6. Ajustar PHP

Edita el archivo de PHP de Apache **y** el de la línea de comandos:

```bash
sudo nano /etc/php/8.3/apache2/php.ini
sudo nano /etc/php/8.3/cli/php.ini
```

Cambia (o añade) estos valores:

```ini
max_input_vars = 5000
memory_limit = 256M
upload_max_filesize = 100M
post_max_size = 100M
```

Reinicia Apache:

```bash
sudo systemctl restart apache2
```

### Paso 7. Asegurar MariaDB y crear la base de datos

```bash
sudo mysql_secure_installation
```

Responde a las preguntas estableciendo una contraseña para root, eliminando usuarios anónimos, impidiendo root remoto y eliminando la base de datos de prueba.

Después entra en MariaDB:

```bash
sudo mariadb
```

```sql
CREATE DATABASE moodle DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'moodleuser'@'localhost' IDENTIFIED BY 'CambiaEstaContraseña';
GRANT ALL PRIVILEGES ON moodle.* TO 'moodleuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> 📸 **CAPTURA 5:** Consola de MariaDB tras ejecutar `SHOW DATABASES;` mostrando la base `moodle`.
>
> <!-- ![Captura 5](images/captura-05.png) -->

---

## 6. Parte C: instalar Moodle

### Paso 8. Descargar Moodle

```bash
cd /var/www
sudo git clone --depth 1 -b MOODLE_503_STABLE https://github.com/moodle/moodle.git moodle
```

### Paso 9. Crear el directorio de datos

El directorio `moodledata` guarda los archivos subidos por los usuarios. **Debe estar fuera de la carpeta accesible desde la web.**

```bash
sudo mkdir /var/moodledata
sudo chown -R www-data:www-data /var/moodledata
sudo chmod -R 755 /var/moodledata
```

**Pregunta 1:** ¿Por qué `moodledata` no puede estar dentro del directorio web? Respóndela en la sección de entrega.

### Paso 10. Configurar Apache

Desde Moodle 5.1 la raíz web es el subdirectorio `public`. Crea el sitio virtual:

```bash
sudo nano /etc/apache2/sites-available/moodle.conf
```

```apache
<VirtualHost *:80>
    DocumentRoot /var/www/moodle/public
    <Directory /var/www/moodle/public>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/moodle_error.log
    CustomLog ${APACHE_LOG_DIR}/moodle_access.log combined
</VirtualHost>
```

Actívalo:

```bash
sudo a2enmod rewrite
sudo a2dissite 000-default.conf
sudo a2ensite moodle.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```


### Paso 11. Instalar Moodle por línea de comandos

Durante la instalación, el usuario `www-data` debe poder escribir el archivo `config.php`:

```bash
sudo chown -R www-data:www-data /var/www/moodle
cd /var/www/moodle
sudo -u www-data /usr/bin/php admin/cli/install.php
```

El asistente te preguntará por orden:

| Pregunta | Valor |
|---|---|
| Idioma | `es` |
| Dirección web (wwwroot) | `http://TU_IP_ELASTICA` |
| Directorio de datos | `/var/moodledata` |
| Tipo de base de datos | `mariadb` |
| Servidor de BD | `localhost` |
| Nombre de BD | `moodle` |
| Usuario de BD | `moodleuser` |
| Contraseña de BD | la que definiste |
| Prefijo de tablas | `mdl_` |
| Nombre completo del sitio | Moodle de TUNOMBRE |
| Usuario administrador | `admin` |
| Contraseña admin | una contraseña fuerte |

Acepta la licencia cuando lo pida. La instalación tarda varios minutos.

> 📸 **CAPTURA 6:** Final de la instalación indicando que se ha completado correctamente.
>
> <!-- ![Captura 6](images/captura-6.png) -->

Cuando termine, devuelve los permisos a un estado seguro:

```bash
sudo chown -R root:root /var/www/moodle
sudo chmod -R 755 /var/www/moodle
```

### Paso 12. Configurar el cron

Moodle necesita ejecutar una tarea cada minuto (envío de correos, copias, calendario...). Edita el cron del usuario `www-data`:

```bash
sudo crontab -u www-data -e
```

Añade al final:

```
* * * * * /usr/bin/php /var/www/moodle/admin/cli/cron.php > /dev/null
```

> 📸 **CAPTURA 6:** Salida de `sudo crontab -u www-data -l`.
>
> <!-- ![Captura 7](images/captura-7.png) -->

**Pregunta 2:** ¿Qué ocurre en Moodle si el cron no se ejecuta?

---

## 7. Parte D: verificación

### Paso 13. Acceder desde el navegador

Abre `http://TU_IP_ELASTICA` e inicia sesión como administrador.

> 📸 **CAPTURA 7:** Página de inicio de Moodle funcionando en el navegador (se debe ver la IP en la barra de direcciones).
>
> <!-- ![Captura 8](images/captura-8.png) -->


### Paso 14. Revisar el estado del sistema

Ve a **Administración del sitio → Informes → Comprobaciones de estado** (o *Seguridad* según versión) y corrige lo que aparezca en rojo o naranja si es posible.

> 📸 **CAPTURA 9:** Informe de comprobaciones de estado.
>
> <!-- ![Captura 9](images/captura-9.png) -->

### Paso 15. Crear un curso de prueba

1. Administración del sitio → Cursos → **Añadir un nuevo curso**.
2. Nombre: `Curso de prueba TUNOMBRE`.
3. Guarda y accede al curso.

> 📸 **CAPTURA 10:** Curso de prueba creado.
>
> <!-- ![Captura 10](images/captura-10.png) -->

---

## 8. Lista de comprobación

- [ ] La instancia tiene IP elástica asociada.
- [ ] SSH solo está permitido desde mi IP.
- [ ] Apache, MariaDB y PHP 8.3 están instalados.
- [ ] `moodledata` está fuera del directorio web.
- [ ] Moodle se abre en el navegador.
- [ ] El cron está configurado.
- [ ] Existe un curso de prueba.


## 9. Cierre del laboratorio

1. Al terminar la sesión, pulsa **End Lab** (la instancia se parará, no se perderá).
2. Si ya **no vas a continuar con la práctica**, libera la IP elástica (EC2 → Direcciones IP elásticas → Acciones → Liberar) y termina la instancia. Una IP elástica asociada a una instancia parada consume presupuesto.

## 10. Entrega

A. Sube tu práctica a tu **GitHub** con todas las imágenes en la carpeta images.
B. Además, sube a la entrega de la profesora en Moodle Centros un **documento en pdf** con:

1. Portada con el título, imagen, tu nombre y curso.
2. Dentro del documento indicar los objetivos
3. Añade el trabajo realizado con las **10 capturas** numeradas y con un título descriptivo.
4. Añade el enlace al GitHub.
5. Responde a las 2 preguntas de la práctica.
6. Una breve reflexión (5-8 líneas): ¿qué fue lo más difícil y cómo lo resolviste?


