# Taller de Infraestructura como Codigo (IaC) con Vagrant + Apache

[![Vagrant](https://img.shields.io/badge/Vagrant-2.4.9-1563FF?logo=vagrant&logoColor=white)](https://www.vagrantup.com/)
[![VirtualBox](https://img.shields.io/badge/VirtualBox-7.2.8-183A61?logo=virtualbox&logoColor=white)](https://www.virtualbox.org/)
[![Apache](https://img.shields.io/badge/Apache-2.4-D22128?logo=apache&logoColor=white)](https://httpd.apache.org/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-18.04-E95420?logo=ubuntu&logoColor=white)](https://releases.ubuntu.com/18.04/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-222222?logo=github)](https://luceritoo1.github.io/taller-iac/)

Despliegue automatizado de un servidor web Apache sobre una VM Ubuntu 18.04, definido enteramente como codigo mediante un `Vagrantfile` y publicado como sitio estatico en GitHub Pages.

> **Demo en vivo:** https://luceritoo1.github.io/taller-iac/

---

## Tabla de contenidos

- [Arquitectura](#arquitectura)
- [Prerrequisitos](#prerrequisitos)
- [Inicio rapido](#inicio-rapido)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Como funciona](#como-funciona)
- [Verificacion](#verificacion)
- [Comandos utiles](#comandos-utiles)
- [Solucion de problemas](#solucion-de-problemas)
- [Autor](#autor)

---

## Arquitectura

```
+--------------------------------------------------------------+
|  Windows 10/11 (host)                                       |
|                                                              |
|  +------------------+        Port forwarding      +--------+ |
|  |  Navegador       |  <----- 127.0.0.1:8080 <----|  VBox  | |
|  |  curl / browser  |                            |  NAT   | |
|  +------------------+                            +--------+ |
|                                                            |
|  GitHub (remoto)                                           |
|  +----------------------------+    Pages     +-----------+ |
|  | Luceritoo1/taller-iac.git  |  --------->  |   Site    | |
|  |  - Vagrantfile             |  (main /)    |  estatico | |
|  |  - index.html              |              +-----------+ |
|  +----------------------------+                            |
+------------------------------------------------------------+
```

**Flujo:**

1. `Vagrantfile` declara la VM (box `ubuntu/bionic64`) y el redireccionamiento de puertos `80 -> 8080`.
2. Al ejecutar `vagrant up`, Vagrant importa la box, crea la VM en VirtualBox y aplica el **provisioner shell**.
3. Dentro de la VM, el script instala `apache2`, escribe el `index.html` personalizado y reinicia el servicio.
4. El host puede acceder al servidor en `http://localhost:8080`.
5. La misma pagina `index.html` se publica en GitHub Pages para acceso publico permanente.

---

## Prerrequisitos

| Herramienta | Version | Verificar |
|---|---|---|
| VirtualBox | 7.x | `vboxmanage --version` |
| Vagrant | 2.4.x | `vagrant --version` |
| Git | 2.x | `git --version` |
| Virtualizacion (VT-x/AMD-V) | habilitada en BIOS | requerido |

> En Windows, la instalacion y `vagrant up` requieren ejecutar PowerShell **como Administrador**.

---

## Inicio rapido

```powershell
# 1. Clonar el repositorio
git clone https://github.com/Luceritoo1/taller-iac.git
cd taller-iac

# 2. Levantar la infraestructura
vagrant up

# 3. Verificar el servidor
curl http://localhost:8080
```

Salida esperada:

```html
<h1>Hola Mundo! Servidor web desplegado con IaC en Windows 10</h1>
```

Para apagar la VM cuando termines:

```powershell
vagrant halt
```

---

## Estructura del proyecto

```
taller-iac/
|-- Vagrantfile          # Definicion IaC de la VM + provisioner
|-- index.html           # Pagina web (servida por Apache y por GitHub Pages)
|-- .gitignore           # Excluye .vagrant/, logs y scripts auxiliares
`-- README.md            # Este archivo
```

---

## Como funciona

El corazon del proyecto es el `Vagrantfile`:

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/bionic64"
  config.vm.network "forwarded_port", guest: 80, host: 8080
  config.vm.provision "shell", inline: <<-SHELL
    echo "=== Iniciando automatizacion del servidor ==="
    sudo apt-get update -y
    sudo apt-get install -y apache2
    echo "<h1>Hola Mundo! Servidor web desplegado con IaC en Windows 10</h1>" | sudo tee /var/www/html/index.html
    sudo systemctl restart apache2
    echo "=== Servidor web listo y configurado ==="
  SHELL
end
```

Desglose:

- **`config.vm.box`**: imagen base oficial de Ubuntu 18.04 (Bionic Beaver) en Vagrant Cloud.
- **`config.vm.network "forwarded_port"`**: redirige el puerto `80` del guest al `8080` del host, para no requerir admin local.
- **`config.vm.provision "shell"`**: ejecuta, ya dentro de la VM, un script Bash que instala Apache y personaliza la pagina principal.

El resultado es que **toda la configuracion del servidor queda en un solo archivo de texto** versionable.

---

## Verificacion

### Local (Vagrant + Apache)

```powershell
# Estado de la VM
vagrant status

# Conexion SSH
vagrant ssh

# Test HTTP
curl http://localhost:8080
```

### Publica (GitHub Pages)

La misma pagina `index.html` se publica automaticamente desde la rama `main` en:

```
https://luceritoo1.github.io/taller-iac/
```

---

## Comandos utiles

| Comando | Descripcion |
|---|---|
| `vagrant up` | Crea/levanta la VM y aplica provisioners |
| `vagrant halt` | Apaga la VM (no la elimina) |
| `vagrant destroy` | Elimina la VM por completo |
| `vagrant reload` | Reinicia y reaplica el `Vagrantfile` |
| `vagrant ssh` | Abre sesion SSH dentro de la VM |
| `vagrant status` | Muestra el estado actual |
| `vagrant provision` | Re-ejecuta los provisioners sin reiniciar |

---

## Solucion de problemas

### VT-x / AMD-V deshabilitado

```
The hardware virtualization is disabled in your BIOS/EFI.
```

**Solucion:** Reinicia el equipo, entra a BIOS/UEFI y habilita `Intel VT-x` o `AMD SVM`.

### Puerto 8080 ocupado

Edita `Vagrantfile` y cambia el puerto del host:

```ruby
config.vm.network "forwarded_port", guest: 80, host: 8081
```

Luego:

```powershell
vagrant reload
```

### `vagrant up` muy lento o se queda colgado

1. Verifica tu conexion a internet (descarga la box ~500 MB la primera vez).
2. Cierra otros hipervisores (Hyper-V, WSL2 con docker, VMware).
3. Si tienes Hyper-V habilitado, considera usar el provider `hyperv` en lugar de `virtualbox`.

### Cambios en `Vagrantfile` no se reflejan

```powershell
vagrant reload --provision
```

---

## Autor

**lucer** -- 20252d075@khipu.edu.pe

Proyecto academico del Taller de Despliegue de Infraestructura (Sesion 28).

---

<p align="center">
  Hecho con Vagrant + VirtualBox + Apache en Windows 10/11
</p>
