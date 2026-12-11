<div align="center">

# Servidores DHCP, DNS y FTP

### Los tres servicios que hacen funcionar una red, montados en Windows Server y en Ubuntu Server

![Windows Server](https://img.shields.io/badge/Windows_Server_2022-0078D4?style=for-the-badge)
![Ubuntu Server](https://img.shields.io/badge/Ubuntu_Server-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Hyper-V](https://img.shields.io/badge/Hyper--V-5E5E5E?style=for-the-badge)
![BIND9](https://img.shields.io/badge/BIND9-1f3864?style=for-the-badge)

![Ciclo](https://img.shields.io/badge/2º_ASIR-Digitech_FP-1f3864?style=flat-square)
![Tipo](https://img.shields.io/badge/Examen_práctico-4d97ff?style=flat-square)
![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=flat-square)

**[Ver informe completo (PDF)](Informe_Servidores_DHCP_DNS_FTP.pdf)**

</div>

---

## En pocas palabras

Cuando un ordenador se conecta a una red, pasan tres cosas sin que nos demos cuenta:

| Pregunta | Quién la resuelve |
|---|---|
| ¿Qué dirección tengo en la red? | El servidor **DHCP** se la asigna |
| ¿Dónde está "www.algo.com"? | El servidor **DNS** traduce el nombre a una dirección |
| ¿Dónde guardo y comparto archivos? | El servidor **FTP** guarda las carpetas comunes |

> **Ejemplo:** es como llegar a un hotel. Recepción te da una habitación (DHCP), la guía telefónica te dice en qué habitación está cada persona (DNS) y la consigna guarda las maletas de todos, cada una con su llave (FTP).

En este proyecto monté desde cero esos tres servidores, **dos veces**: una en Windows Server y otra en Ubuntu Server.

---

## Qué hice

| Servicio | Qué hace | Detalle |
|---|---|---|
| ![DHCP](https://img.shields.io/badge/DHCP-0078D4?style=flat-square) | Reparte automáticamente las direcciones a cada equipo | Con reservas fijas para los servidores, que siempre reciben la misma |
| ![DNS](https://img.shields.io/badge/DNS-1f3864?style=flat-square) | Traduce nombres a direcciones | Dos servidores que se copian entre sí: si uno se apaga, el otro sigue respondiendo |
| ![FTP](https://img.shields.io/badge/FTP-E95420?style=flat-square) | Carpeta compartida con permisos por usuario | Profesores pueden leer y escribir; alumnos solo leer |

Todo funciona sobre **máquinas virtuales** (ordenadores simulados dentro de mi propio ordenador) con Hyper-V.

---

## Las dos plataformas

| | Windows Server | Ubuntu Server |
|---|---|---|
| **Cómo se maneja** | Ventanas y asistentes | Escribiendo órdenes |
| **DNS** | Rol DNS de Windows | BIND9 |
| **FTP** | IIS | vsftpd |

> Hacerlo en los dos sistemas demuestra que entiendo **cómo funciona cada servicio**, no solo qué botón pulsar.

---

## Qué incluye el informe

| Apartado | Contenido |
|---|---|
| **Configuración** | Paso a paso de cada servicio en las dos plataformas |
| **Pruebas** | Capturas que demuestran que cada servicio funciona |
| **Problemas** | Lo que falló por el camino y cómo lo resolví |

---

## Para qué sirve en la vida real

| Ventaja | Por qué |
|---|---|
| **Cero configuración manual** | Los equipos nuevos se conectan solos |
| **Sin cortes** | Si un servidor DNS cae, la red sigue funcionando |
| **Seguridad** | Cada persona solo puede hacer lo que le corresponde con los archivos |

---

<div align="center">

**Lautaro Rojas** · Técnico en ASIR (en formación) · Málaga

[![Email](https://img.shields.io/badge/Escríbeme-lmr.lautaro@hotmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:lmr.lautaro@hotmail.com)

</div>
