# RustServer USB

Servidor web portable para **Windows 10 y 11 de 64 bits**. Ejecuta sitios estáticos o aplicaciones PHP con MySQL o MariaDB desde una carpeta local o una memoria USB.

## Descargas

Elige un archivo. Los tres incluyen el panel de control y el proyecto de demostración.

| Edición | Cuándo elegirla |
| --- | --- |
| [EXE ligero](https://github.com/Adan0423/RustServerUSB-Releases/releases/latest/download/RustServerUSB.exe) | Para aprovechar motores instalados en el equipo y descargar solo los que falten. |
| [EXE sin conexión](https://github.com/Adan0423/RustServerUSB-Releases/releases/latest/download/RustServerUSB-Offline.exe) | Para llevar un solo archivo. Incluye los cuatro motores y extrae los necesarios al iniciar cada perfil. |
| [ZIP portable completo](https://github.com/Adan0423/RustServerUSB-Releases/releases/download/v0.2.0/RustServerUSB-0.2.0-Windows-x64.zip) | Para trabajar sin Internet con la carpeta completa, los motores, la consola y las guías. |

[Ver todas las versiones](https://github.com/Adan0423/RustServerUSB-Releases/releases) · [Verificar las descargas con SHA-256](https://github.com/Adan0423/RustServerUSB-Releases/releases/latest/download/SHA256SUMS.txt)

## Primer inicio

1. Guarda el EXE en una carpeta propia con permiso de escritura. Si elegiste el ZIP, extrae todo y abre `RustServerUSB.exe`.
2. Selecciona **demo**. En **Configurar** puedes elegir un sitio estático, PHP, PHP con MySQL o PHP con MariaDB.
3. Pulsa **Iniciar servidor** y luego **Abrir sitio**. La primera inicialización puede tardar varios minutos.
4. Coloca cada proyecto en una subcarpeta de `www` y pulsa el icono de actualización.

Usa **Detener** y cierra el panel antes de desconectar la unidad. Para llevarte proyectos, perfiles y bases de datos, copia toda la carpeta y protege tus copias de seguridad.

## Motores locales

El EXE ligero revisa primero la carpeta portable. Con **Usar motores locales** activo, busca instalaciones compatibles en Windows, en el PATH y en ubicaciones habituales de XAMPP, WampServer, Laragon y MAMP. Puedes indicar carpetas adicionales en **Configurar → Rutas de motores locales**. Activa la búsqueda solo en equipos de confianza.

El gestor copia los motores compatibles y crea su propia instancia local. No importa bases de datos ni contraseñas del equipo. Los servicios escuchan en `127.0.0.1`. Algunos equipos requieren [Microsoft Visual C++ Redistributable x64](https://aka.ms/vc14/vc_redist.x64.exe).

## Distribución

Este repositorio se dedica a las descargas. Los avisos, las licencias y las fuentes de terceros se adjuntan a cada versión en [Releases](https://github.com/Adan0423/RustServerUSB-Releases/releases). Para instalar el programa elige una de las tres descargas de arriba. Los enlaces automáticos de GitHub llamados **Source code** contienen únicamente los archivos de este repositorio de distribución.

