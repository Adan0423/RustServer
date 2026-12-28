<p align="center">
  <img src="./assets/rustserver-logo.png" width="92" alt="Lobo de RustServer USB">
</p>

<h1 align="center">RustServer USB</h1>

<p align="center">
  <strong>Tu servidor web en una memoria USB</strong><br>
  Prueba sitios estáticos y aplicaciones PHP desde una carpeta local o una unidad externa.<br>
  <strong>Windows 10 y 11 · 64 bits</strong> &nbsp;·&nbsp; <a href="https://github.com/Adan0423/RustServer/releases/tag/v0.2.0">v0.2.0</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Nginx-127754?style=flat-square&amp;logo=nginx&amp;logoColor=white" alt="Nginx">
  <img src="https://img.shields.io/badge/PHP-565E95?style=flat-square&amp;logo=php&amp;logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-17668B?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/MariaDB-263D55?style=flat-square&amp;logo=mariadb&amp;logoColor=white" alt="MariaDB">
</p>

<p align="center">
  <a href="https://github.com/Adan0423/RustServer/releases/latest/download/RustServerUSB.exe"><img src="https://img.shields.io/badge/Descargar_EXE_ligero-7%2C6_MiB-CC5822?style=for-the-badge&amp;labelColor=17293F&amp;logo=github&amp;logoColor=white" alt="Descargar EXE ligero para Windows x64 · 7,6 MiB"></a>
</p>

<p align="center">
  <a href="https://github.com/Adan0423/RustServer/releases/latest/download/RustServerUSB-Offline.exe"><strong>EXE sin conexión</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/Adan0423/RustServer/releases/download/v0.2.0/RustServerUSB-0.2.0-Windows-x64.zip"><strong>ZIP completo</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/Adan0423/RustServer/releases">Todas las versiones</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/tema-oscuro.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/tema-claro.png">
    <img alt="Panel de RustServer USB con el proyecto demo, los servicios Nginx, PHP y MySQL y los registros en vivo" src="./assets/tema-oscuro.png" width="850">
  </picture>
</p>

<p align="center">
  <a href="./assets/tema-claro.png">☀️ Ver tema claro</a> &nbsp;·&nbsp;
  <a href="./assets/tema-oscuro.png">🌙 Ver tema oscuro</a>
</p>

## 📥 Elige tu descarga

Las tres ediciones incluyen el panel y un proyecto de demostración. Solo necesitas **un archivo**.

| Edición | Tamaño | Cuándo elegirla |
| --- | ---: | --- |
| [⚡ EXE ligero](https://github.com/Adan0423/RustServer/releases/latest/download/RustServerUSB.exe) | 7,6 MiB | Tienes Internet o ya cuentas con los motores. El gestor busca versiones compatibles en el equipo y descarga solo lo que falta. |
| [📦 EXE sin conexión](https://github.com/Adan0423/RustServer/releases/latest/download/RustServerUSB-Offline.exe) | 255 MiB | Quieres llevar un único ejecutable con los cuatro motores. Al iniciar el proyecto, extrae los que necesita. |
| [🗂️ ZIP completo](https://github.com/Adan0423/RustServer/releases/download/v0.2.0/RustServerUSB-0.2.0-Windows-x64.zip) | 219 MiB | Prefieres tener la carpeta completa con los cuatro motores, la consola y las guías. Extrae el ZIP antes de usarlo. |

## 🚀 Abre tu primer sitio

1. Guarda el EXE en una carpeta donde puedas escribir. Si elegiste el ZIP, extrae todo y abre `RustServerUSB.exe`.
2. Selecciona **demo**. El perfil inicial usa **PHP + MySQL**. Para cambiarlo, pulsa **Configurar**, elige el perfil y pulsa **Guardar perfil**.
3. Pulsa **Iniciar servidor** y luego **Abrir sitio**. La primera vez, preparar la base de datos puede tardar unos minutos.
4. Para probar tu propio proyecto, abre **Carpeta www**, crea una subcarpeta como `www/mi-sitio/` y copia allí tus archivos. Pulsa **↻** y elige el proyecto en el panel.

> [!TIP]
> Para llevarte el entorno a otro equipo, pulsa **Detener**, cierra el panel y copia **toda la carpeta**. Los proyectos, perfiles y bases de datos se guardan junto al ejecutable.

## 🎛️ Un perfil para cada proyecto

- **Servicios a medida.** Elige entre sitio estático con Nginx, PHP, PHP + MySQL o PHP + MariaDB.
- **Puertos automáticos.** El servidor escucha en `127.0.0.1` y busca un puerto libre si el predeterminado está ocupado.
- **Terminal y registros.** Abre una consola en el proyecto activo y revisa los mensajes de cada servicio en tiempo real.
- **Tema claro y oscuro.** Cambia de tema con el sol o la luna de la barra superior. El panel recuerda tu elección.

## 🔎 Motores locales y ayuda

<details>
<summary><strong>¿Qué comprueba el EXE ligero antes de descargar?</strong></summary>

Primero revisa `bin/` en la carpeta portable. Con **Usar motores locales** activado, busca Nginx, PHP 8, MySQL 8.4 y MariaDB 11.8 en las rutas configuradas, el `PATH`, los servicios y programas de Windows y las carpetas habituales de XAMPP, WampServer, Laragon y MAMP.

Copia los motores compatibles a la carpeta portable y descarga por HTTPS solo los que necesita el perfil y no encontró. Verifica cada descarga con SHA-256. La instancia portable usa sus propios datos y contraseña. Activa la búsqueda local solo en equipos de confianza.

</details>

<details>
<summary><strong>¿Instalaste PHP o tu base de datos en otra carpeta?</strong></summary>

Abre **Configurar → Rutas de motores locales**, escribe una ruta completa por línea y pulsa **Guardar perfil**. Puedes indicar la carpeta del paquete o la de un motor concreto.

```text
D:\xampp
E:\Herramientas\php-8.4
```

Si XAMPP incluye MariaDB dentro de una carpeta llamada `mysql`, elige **PHP + MariaDB**. Consulta **Registros en vivo → Preparación de motores** para comprobar qué encontró el gestor.

</details>

<details>
<summary><strong>¿Qué hago si un servicio no arranca?</strong></summary>

Revisa **Registros en vivo** y selecciona el servicio que falló. Comprueba que puedes escribir en la carpeta y que queda espacio para extraer los motores. Algunos equipos necesitan [Microsoft Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe).

</details>

## 🛡️ Verificación y licencias

[Sumas SHA-256](https://github.com/Adan0423/RustServer/releases/download/v0.2.0/SHA256SUMS.txt) · [Avisos y licencias](https://github.com/Adan0423/RustServer/releases/download/v0.2.0/AVISOS-TERCEROS.txt) · [Fuentes de terceros](https://github.com/Adan0423/RustServer/releases/tag/v0.2.0)

Este repositorio reúne las descargas y la documentación de RustServer USB. Los archivos **Source code** que genera GitHub solo contienen esta página y sus imágenes. Para ejecutar el servidor, elige uno de los tres paquetes de arriba.

This product includes PHP software, freely available from <http://www.php.net/software/>.
