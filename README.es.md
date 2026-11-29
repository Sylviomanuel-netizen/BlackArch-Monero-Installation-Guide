![BLACKARCH OPS | Guía de Monero en BlackArch](file_0000000031b481f5812ed5374dd763ae.png)

<h1 align="center">Guía de instalación de Monero en BlackArch</h1>

<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
<img alt="Linux" src="https://img.shields.io/badge/Linux-101015?style=for-the-badge&amp;logo=linux&amp;logoColor=E82127">
<img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127">
<img alt="Monero" src="https://img.shields.io/badge/Monero-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=monero">
<img alt="Privacidad" src="https://img.shields.io/badge/Privacidad-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
</p>

[English](README.md) · [Descargas oficiales](https://www.getmonero.org/downloads/) · [Guías oficiales](https://www.getmonero.org/resources/user-guides/)

Guía independiente para instalar y verificar Monero en BlackArch Linux, priorizando la conservación del sistema. **No se afirma que esta revisión se haya probado con una instalación nueva.**

## Mapa de configuración

| **MÓDULO** | **PROPÓSITO** | **SEGURIDAD** |
|:---|:---|:---|
| **01 / Entorno** | Inspeccionar sistema y herramientas | Solo lectura |
| **02 / Paquetes** | Consultar paquetes disponibles | Solo lectura |
| **03 / Descargas** | Obtener software oficial | Acción del usuario |
| **04 / Verificación** | Validar hashes y firmas | Solo lectura |
| **05 / Cartera** | Configurar cartera CLI o GUI | Autorización explícita |
| **06 / Nodo** | Elegir nodo local o remoto | Autorización explícita |

## 1. Inspeccionar el entorno

```bash
cat /etc/os-release
uname -m
command -v monerod || true
command -v monero-wallet-cli || true
command -v monero-wallet-gui || true
pacman -Q monero monero-gui 2>/dev/null || true
```

No reinstales ni sobrescribas carteras o nodos existentes para seguir esta guía.

## 2. Consultar paquetes (solo lectura)

```bash
pacman -Ss '^monero' || true
pacman -Si monero 2>/dev/null || true
```

Verifica procedencia, versión, mantenedor y dependencias. Los paquetes pueden cambiar. Evita actualizaciones globales durante investigaciones activas.

## 3. Descarga y autenticidad

Obtén Monero CLI o GUI desde [getmonero.org/downloads](https://www.getmonero.org/downloads/). Sigue las instrucciones vigentes de verificación y autentica de forma independiente la clave de firma.

```bash
sha256sum /ruta/al/archivo-monero
```

Un hash coincidente no demuestra por sí solo la autenticidad del origen del hash. Comprueba las firmas disponibles. **Si falla la verificación, detente y no ejecutes el archivo.**

## 4. Seguridad de la cartera

- Guarda la frase de recuperación fuera de línea, nunca en capturas o notas en la nube.
- No publiques semillas, claves privadas, carteras, contraseñas ni credenciales RPC.
- Comprueba de forma segura el proceso de recuperación antes de guardar fondos importantes.
- No expongas los servicios RPC a Internet por defecto.
- Los nodos remotos implican riesgos de confianza y privacidad; los locales consumen recursos.

## 5. Nodo y continuidad operativa

Antes de iniciar `monerod`, revisa almacenamiento, memoria y procesos activos. No modifiques VPN, DNS, firewall, rutas, servicios ni arranque sin autorización.

## 6. Diagnóstico

Registra versión, procedencia, errores y resultados de verificación. Elimina información sensible de los registros. Nunca publiques frases de recuperación en issues.

## Independencia

BLACKARCH OPS es independiente y no está afiliado ni respaldado por Monero, BlackArch o Arch Linux. Documentación educativa, no asesoría financiera. Consulta las instrucciones oficiales actualizadas.
