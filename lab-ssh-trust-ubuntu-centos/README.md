# Laboratorio: Confianza SSH entre Ubuntu y CentOS

## Objetivo

Verificar la autenticación SSH no interactiva
entre dos servidores Linux en ambos sentidos.

## Entorno

- Ubuntu 24.04: 192.168.1.20
- CentOS Stream 8: 192.168.1.8
- Usuario: mayra
- Herramienta: MobaXterm

## 1. Verificación de conectividad

Desde Ubuntu:

ping -c 4 192.168.1.8

Resultado:
4 paquetes enviados, 4 recibidos.
Pérdida de paquetes: 0 %.

## 2. Verificación SSH Ubuntu hacia CentOS

ssh -o BatchMode=yes mayra@192.168.1.8 hostname

Resultado:
localhost.localdomain

Estado: Exitoso.

## 3. Verificación SSH CentOS hacia Ubuntu

ssh -o BatchMode=yes mayra@192.168.1.20 hostname

Resultado:
mayra-VirtualBox

Estado: Exitoso.

## 4. Claves SSH

Se verificó la existencia de claves SSH
en Ubuntu.

El comando ssh-copy-id informó que
la clave pública ya estaba instalada
en el servidor remoto.

## 5. Conclusión

Se comprobó la autenticación SSH no interactiva
en ambos sentidos entre Ubuntu y CentOS.

Este laboratorio permitió practicar:

- Conectividad de red.
- Autenticación SSH.
- Verificación de claves públicas.
- Diagnóstico de errores de acceso.
- Administración remota de servidores Linux.
## 6. Evidencias del laboratorio

### 6.1 Conectividad Ubuntu hacia CentOS

![Ping Ubuntu a CentOS](evidencias/01-ping-ubuntu-centos.png)

### 6.2 Conectividad CentOS hacia Ubuntu

![Ping CentOS a Ubuntu](evidencias/02-ping-centos-ubuntu.png)

### 6.3 Confianza SSH Ubuntu hacia CentOS

![SSH Ubuntu a CentOS](evidencias/03-ssh-ubuntu-centos.png)

### 6.4 Confianza SSH CentOS hacia Ubuntu

![SSH CentOS a Ubuntu](evidencias/04-ssh-centos-ubuntu.png)

### 6.5 Claves SSH en Ubuntu

![Claves SSH Ubuntu](evidencias/05-claves-ssh-ubuntu.png)

### 6.6 Claves SSH en CentOS

![Claves SSH CentOS](evidencias/06-claves-ssh-centos.png)

## 7. Estado del laboratorio

**Estado:** Completado.

**Resultado:** Autenticación SSH no interactiva
verificada correctamente en ambos sentidos.