# Guía Completa: Despliegue de peer-observer con NixOS en AWS

## Resumen del Proyecto
Desplegar una instancia de peer-observer (herramienta de monitoreo de Bitcoin Core) usando NixOS en AWS EC2, partiendo desde cero hasta tener un nodo funcional con Bitcoin Core y extractors activos.

---

## Tabla de Contenidos
1. [Preparación Inicial](#fase-1-preparación-inicial)
2. [Configuración Básica del Proyecto](#fase-2-configuración-básica-del-proyecto)
3. [Provisión de Infraestructura AWS](#fase-3-provisión-de-infraestructura-aws)
4. [Configuración de Hardware y Disko](#fase-4-configuración-de-hardware-y-disko)
5. [Gestión de Secretos con Agenix](#fase-5-gestión-de-secretos-con-agenix)
6. [Primer Deploy con nixos-anywhere](#fase-6-primer-deploy-con-nixos-anywhere)
7. [Deploy de Configuración Completa](#fase-7-deploy-de-configuración-completa)
8. [Verificación del Sistema](#fase-8-verificación-del-sistema)
9. [Documentación y Mantenimiento](#fase-9-documentación-y-mantenimiento)
10. [Checklist Final](#checklist-final)
11. [Problemas Comunes y Soluciones](#problemas-comunes-y-soluciones)

---

## Fase 1: Preparación Inicial

### 1.1 Fork y Clonación del Repositorio
```bash
# Fork del repositorio en GitHub
# https://github.com/peer-observer/infra-library → Fork a tu cuenta

# Clonar tu fork localmente
git clone https://github.com/TU-USUARIO/infra-library.git
cd infra-library

# Agregar el upstream para futuras actualizaciones
git remote add upstream https://github.com/peer-observer/infra-library.git
```

### 1.2 Crear Rama de Trabajo
```bash
# IMPORTANTE: Trabajar en una rama, no en master
git checkout -b docs/setup-guide
```

> **⚠️ ERROR COMÚN:** Trabajar directamente en master. Siempre usa ramas para features.

---

## Fase 2: Configuración Básica del Proyecto

### 2.1 Crear Estructura de Directorios
```bash
mkdir -p hosts
mkdir -p secrets
mkdir -p wireguard-keys
```

### 2.2 Configurar infra.nix
Crea o edita `infra.nix` con tu configuración básica:

```nix
{
  peer-observer-infra-library,
  disko,
  nixpkgs,
  ...
}:

let
  mkPkgs = system: import nixpkgs { inherit system; };
  customBitcoind =
    { system, overrides }: (peer-observer-infra-library.lib system).mkCustomBitcoind overrides;
in
{
  global = {
    admin = {
      username = "TU-USUARIO";
      sshPubKeys = [
        "ssh-ed25519 AAAA... tu-email@ejemplo.com"
      ];
    };
    extraConfig = {
      system.stateVersion = "24.11";
    };
  };

  agenixSecretsDir = ./secrets;

  nodes = {
    node01 = {
      id = 1;
      wireguard = {
        ip = "10.21.0.1";
        pubkey = "WYVP74WUSpAmKUkYyarDH4OuUF9Q+S1S4nBsvEsi/ik=";  # Temporalmente, generarás la real después
      };
      setup = false;  # CRÍTICO: false para activar servicios
      arch = "x86_64-linux";
      description = ''
        <b>Bitcoin Observation Node 01</b><br/>
        Tu Descripción
      '';
      
      bitcoind = {
        net = {
          useTor = false;
          useI2P = false;
          useASMap = true;
        };
      };

      extraConfig = { };
      
      extraModules = [ 
        disko.nixosModules.disko
        ./hosts/node01-disko.nix 
        ./hosts/node01-hardware.nix 
      ];
    };
  };

  webservers = {
    # Dejar vacío por ahora si solo quieres un nodo
  };
}
```

> **⚠️ ERRORES COMUNES:**
> - ❌ `setup = true` → Los servicios NO se activan
> - ✅ `setup = false` → Los servicios SÍ se activan
> - Verificar que no haya `};` duplicados (error de sintaxis común)

### 2.3 Generar Claves SSH
```bash
# Si no tienes una clave SSH ed25519
ssh-keygen -t ed25519 -C "tu-email@ejemplo.com" -f ~/.ssh/id_ed25519

# Verificar permisos correctos
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub

# Copiar la clave pública para infra.nix
cat ~/.ssh/id_ed25519.pub
```

---

## Fase 3: Provisión de Infraestructura AWS

### 3.1 Crear Instancia EC2
En AWS Console:
1. **EC2 → Launch Instance**
2. **AMI:** Ubuntu Server 22.04 LTS o 24.04 LTS
3. **Instance Type:** Mínimo t3.medium (para testing), recomendado t3.large o superior
4. **Storage:** 
   - Disco 1 (root): 50GB (temporal, para Ubuntu)
   - Disco 2 (data): 1TB+ (para NixOS y blockchain)
5. **Security Group:** Abrir puerto 22 (SSH) desde tu IP
6. **Key Pair:** Crear o usar existente (descarga el .pem)

### 3.2 Configurar Permisos de Clave PEM
```bash
chmod 400 ~/Downloads/peer-observer-key.pem
mv ~/Downloads/peer-observer-key.pem ~/.ssh/
```

### 3.3 Verificar Conectividad
```bash
# Obtener IP pública de la instancia desde AWS Console
ssh -i ~/.ssh/peer-observer-key.pem ubuntu@TU-IP-PUBLICA
```

---

## Fase 4: Configuración de Hardware y Disko

### 4.1 Conectarse y Verificar Discos
```bash
ssh -i ~/.ssh/peer-observer-key.pem ubuntu@TU-IP-PUBLICA
lsblk
```

Deberías ver algo como:
- `nvme0n1` - 50GB (root Ubuntu)
- `nvme1n1` - 1TB (vacío, para NixOS)

> **⚠️ NOTA:** Los nombres pueden variar según el tipo de instancia EC2.

### 4.2 Crear Configuración Disko
En tu máquina local, crea `hosts/node01-disko.nix`:

```nix
{ ... }:
{
  disko.devices = {
    disk = {
      main = {
        type = "disk";
        device = "/dev/nvme1n1";  # Ajusta según tu lsblk
        content = {
          type = "gpt";
          partitions = {
            boot = {
              size = "1M";
              type = "EF02";
            };
            ESP = {
              size = "512M";
              type = "EF00";
              content = {
                type = "filesystem";
                format = "vfat";
                mountpoint = "/boot";
              };
            };
            root = {
              size = "100%";
              content = {
                type = "filesystem";
                format = "ext4";
                mountpoint = "/";
              };
            };
          };
        };
      };
    };
  };
}
```

### 4.3 Crear Configuración de Hardware
Crea `hosts/node01-hardware.nix`:

```nix
{ config, lib, pkgs, modulesPath, ... }:
{
  imports = [
    (modulesPath + "/profiles/qemu-guest.nix")
  ];

  boot.initrd.availableKernelModules = [ "nvme" "xhci_pci" "ahci" "sd_mod" ];
  boot.initrd.kernelModules = [ ];
  boot.kernelModules = [ ];
  boot.extraModulePackages = [ ];

  boot.loader.grub = {
    enable = true;
    efiSupport = true;
    efiInstallAsRemovable = true;
    device = "nodev";
  };

  networking.useDHCP = lib.mkDefault true;
  nixpkgs.hostPlatform = lib.mkDefault "x86_64-linux";
}
```

---

## Fase 5: Gestión de Secretos con Agenix

### 5.1 Generar Clave Age
```bash
# Generar tu clave age personal
age-keygen -o mykey.agekey

# Ver la clave pública (necesaria para secrets.nix)
cat mykey.agekey | grep "public key:"
```

> **⚠️ CRÍTICO:** NO commitear `mykey.agekey` a git. Guárdala en un password manager.

### 5.2 Generar Claves WireGuard
```bash
# Para cada nodo, generar par de claves
wg genkey | tee wireguard-keys/node01-private.key | wg pubkey > wireguard-keys/node01-public.key
wg genkey | tee wireguard-keys/node02-private.key | wg pubkey > wireguard-keys/node02-public.key

# Para webserver
wg genkey | tee wireguard-keys/web01-private.key | wg pubkey > wireguard-keys/web01-public.key

# Actualizar infra.nix con las claves públicas
cat wireguard-keys/node01-public.key
# Copiar esta clave a infra.nix en la sección wireguard.pubkey de node01
```

### 5.3 Obtener Clave SSH del Servidor (DESPUÉS del Deploy Inicial)
> **IMPORTANTE:** Este paso se hace DESPUÉS del primer deploy de NixOS.

```bash
# Obtener la clave SSH pública del servidor
ssh-keyscan TU-IP-PUBLICA 2>/dev/null | grep ed25519
```

### 5.4 Configurar secrets/secrets.nix
Crea `secrets/secrets.nix`:

```nix
let
  # Tu clave age pública (del paso 5.1)
  user = "age1tu_clave_publica_aqui";
  
  # Claves SSH de los hosts (obtener con ssh-keyscan DESPUÉS del deploy)
  node01 = "ssh-ed25519 AAAAC3... (de ssh-keyscan)";
  node02 = "ssh-ed25519 AAAAC3... (placeholder si no lo tienes aún)";
  web01 = "ssh-ed25519 AAAAC3... (placeholder si no lo tienes aún)";
in
{
  "wireguard-private-key-node01.age".publicKeys = [
    node01
    user
  ];
  "wireguard-private-key-node02.age".publicKeys = [
    node02
    user
  ];
  "wireguard-private-key-web01.age".publicKeys = [
    web01
    user
  ];
  "grafana-admin-password-web01.age".publicKeys = [
    web01
    user
  ];
}
```

### 5.5 Encriptar Secretos
```bash
# Entrar al dev shell
nix develop

# Ir al directorio secrets
cd secrets/

# Encriptar cada secreto usando agenix desde el devShell
# Para node01
agenix -e wireguard-private-key-node01.age -i ../mykey.agekey
# Pegar el contenido de ../wireguard-keys/node01-private.key
# Guardar y cerrar (en vim: ESC, :wq)

# Repetir para node02 y web01 si los tienes

# Para grafana (cualquier contraseña)
agenix -e grafana-admin-password-web01.age -i ../mykey.agekey
# Escribir una contraseña segura
# Guardar y cerrar

cd ..
```

> **⚠️ ERROR COMÚN:** 
> - Olvidar el `-i mykey.agekey`
> - No usar la ruta correcta a mykey.agekey
> - Olvidar renombrar los archivos con el nombre exacto que espera secrets.nix

---

## Fase 6: Primer Deploy con nixos-anywhere

### 6.1 Entrar al Dev Shell
```bash
nix develop
```

### 6.2 Deploy con nixos-anywhere
```bash
nix run github:nix-community/nixos-anywhere -- \
  --flake .#node01 \
  --target-host ubuntu@TU-IP-PUBLICA \
  -i ~/.ssh/peer-observer-key.pem
```

**Este proceso:**
1. Hace kexec al sistema para cargar NixOS en memoria
2. Particiona el disco nvme1n1 según disko
3. Instala NixOS base
4. Reinicia el servidor

> **⚠️ PROBLEMAS COMUNES:**
> - Si falla con errores de disko, verificar que el device en `node01-disko.nix` coincide con `lsblk`
> - El proceso toma 10-20 minutos

### 6.3 Problema: Sistema Arranca en Disco Incorrecto
Después del reboot, el sistema puede arrancar en el disco de Ubuntu (50GB) en lugar del de NixOS (1TB).

**Verificación:**
```bash
# Intentar conectar (fallará con password si arrancó en Ubuntu)
ssh ifuensan@TU-IP-PUBLICA

# Conectar como ubuntu
ssh -i ~/.ssh/peer-observer-key.pem ubuntu@TU-IP-PUBLICA

# Verificar qué sistema está corriendo
ls /nix/store  # Si falla, es Ubuntu; si funciona, es NixOS

# Ver discos
lsblk
```

**Solución: Cambiar Disco de Boot en AWS**

1. **AWS Console → EC2 → Instances**
2. **Stop** la instancia
3. **Storage tab** → Identificar volúmenes:
   - 50GB = Ubuntu (temporal)
   - 1TB = NixOS (permanente)
4. **Detach** el volumen de 50GB
5. **Attach** el volumen de 1TB:
   - Instance: selecciona tu instancia
   - Device name: `/dev/sda1` (como root device)
6. **Start** la instancia

**Verificar NixOS arrancó:**
```bash
# Limpiar known_hosts si da error
ssh-keygen -f ~/.ssh/known_hosts -R 'TU-IP-PUBLICA'

# Intentar conectar
ssh ifuensan@TU-IP-PUBLICA

# Deberías ver el prompt:
[ifuensan@node01:~]$
```

#### 6.3.1 Problema: No Puedes Conectar por SSH

Si no puedes conectar porque las claves SSH no están configuradas en el sistema NixOS:

**Opción A: Usar AWS Systems Manager (Session Manager)**
Si tienes SSM habilitado, puedes acceder a la consola sin SSH.

**Opción B: Re-attach disco Ubuntu temporalmente**
```bash
# Desde AWS Console:
# 1. Stop la instancia
# 2. Detach el volumen de NixOS (1TB)
# 3. Attach el volumen de Ubuntu (50GB) como /dev/sda1
# 4. Start la instancia
# 5. Conectar como ubuntu

ssh -i ~/.ssh/peer-observer-key.pem ubuntu@TU-IP-PUBLICA

# Montar el disco de NixOS
sudo mount /dev/nvme1n1p3 /mnt

# Crear SSH keys manualmente
sudo mkdir -p /mnt/home/ifuensan/.ssh
sudo chmod 700 /mnt/home/ifuensan/.ssh
echo "TU-CLAVE-SSH-PUBLICA" | sudo tee /mnt/home/ifuensan/.ssh/authorized_keys
sudo chmod 600 /mnt/home/ifuensan/.ssh/authorized_keys
sudo chown -R 1000:100 /mnt/home/ifuensan/.ssh

# Desmontar
sudo umount /mnt

# Desde AWS Console:
# 1. Stop la instancia
# 2. Detach el volumen de Ubuntu
# 3. Attach el volumen de NixOS (1TB) como /dev/sda1
# 4. Start la instancia
```

---

## Fase 7: Deploy de Configuración Completa

### 7.1 Actualizar secrets.nix con Clave SSH Real
```bash
# Obtener la clave SSH del servidor NixOS
ssh-keyscan TU-IP-PUBLICA 2>/dev/null | grep ed25519

# Editar secrets/secrets.nix y poner la clave completa en node01
nano secrets/secrets.nix
```

Ejemplo:
```nix
let
  user = "age1tu_clave...";
  node01 = "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGdcxdANEpqHkF9327EuR49P5AQr6WyFcEtmgo0XpvXM";  # ← Clave completa real
  # ... resto
```

### 7.2 Re-encriptar Secretos (Rekey)
```bash
# Desde el dev shell
cd secrets/
nix run github:ryantm/agenix -- -r -i ../mykey.agekey
cd ..
```

Este comando re-encripta TODOS los secretos para que el servidor pueda desencriptarlos con su clave SSH.

### 7.3 Deploy de Configuración Completa
```bash
# Desde el dev shell
nixos-rebuild switch \
  --flake .#node01 \
  --target-host ifuensan@TU-IP-PUBLICA \
  --build-host ifuensan@TU-IP-PUBLICA \
  --sudo
```

**Este deploy:**
1. Compila la configuración completa
2. Instala Bitcoin Core
3. Instala peer-observer extractors
4. Configura NATS
5. Activa todos los servicios

**Duración:** 10-20 minutos

> **⚠️ ERRORES COMUNES:**
> - `error: cannot add path ... lacks a signature`: Agregar `--option require-sigs false` o usar `--build-host`
> - `age: error: no identity matched`: Los secretos no están encriptados correctamente, volver al paso 7.2
> - Error de WireGuard: Normal si es un solo nodo, los servicios principales funcionarán igual

---

## Fase 8: Verificación del Sistema

### 8.1 Conectarse al Servidor
```bash
ssh ifuensan@TU-IP-PUBLICA
```

### 8.2 Verificar Servicios Activos
```bash
# Ver todos los servicios peer-observer
systemctl list-units --type=service | grep -E "(bitcoin|peer-observer|nats)"

# Servicios individuales
sudo systemctl status bitcoind-mainnet
sudo systemctl status peer-observer-ebpf-extractor
sudo systemctl status peer-observer-p2p-extractor
sudo systemctl status peer-observer-rpc-extractor
sudo systemctl status nats
```

**Servicios esperados:**
- ✅ `bitcoind-mainnet.service` - active (running)
- ✅ `peer-observer-ebpf-extractor.service` - active (running)
- ✅ `peer-observer-p2p-extractor.service` - active (running)
- ✅ `peer-observer-rpc-extractor.service` - active (running)
- ✅ `nats.service` - active (running)
- ❌ `wireguard-wg-peerobserver.service` - failed (normal en setup de 1 nodo)

### 8.3 Verificar Bitcoin Core
```bash
# Verificar sincronización
sudo bitcoin-cli -datadir=/var/lib/bitcoind-mainnet getblockchaininfo

# Ver info de red
sudo bitcoin-cli -datadir=/var/lib/bitcoind-mainnet getnetworkinfo

# Ver peers conectados
sudo bitcoin-cli -datadir=/var/lib/bitcoind-mainnet getpeerinfo | grep addr

# Ver logs en tiempo real
sudo tail -f /var/lib/bitcoind-mainnet/debug.log
```

**Ejemplo de output esperado:**
```json
{
  "chain": "main",
  "blocks": 875123,
  "headers": 875123,
  "bestblockhash": "00000000000000000001234...",
  "difficulty": 105123456789.1234,
  "time": 1735068789,
  "mediantime": 1735065432,
  "verificationprogress": 0.9999,
  "initialblockdownload": true,
  "chainwork": "00000000000000000000000000000000000000007e1234567890abcdef",
  "size_on_disk": 634567890123,
  "pruned": false
}
```

### 8.4 Verificar Extractors
```bash
# Logs del extractor eBPF (captura eventos del mempool)
sudo journalctl -u peer-observer-ebpf-extractor -f

# Logs del extractor P2P (captura mensajes P2P)
sudo journalctl -u peer-observer-p2p-extractor -f

# Logs del extractor RPC (captura llamadas RPC)
sudo journalctl -u peer-observer-rpc-extractor -f
```

### 8.5 Verificar NATS
```bash
# Estado de NATS (message bus)
sudo systemctl status nats

# Logs
sudo journalctl -u nats -f
```

### 8.6 Crear Alias para Bitcoin CLI (Opcional)
```bash
# Agregar a ~/.bashrc
echo 'alias bitcoin-cli="sudo bitcoin-cli -datadir=/var/lib/bitcoind-mainnet"' >> ~/.bashrc
source ~/.bashrc

# Ahora puedes usar directamente
bitcoin-cli getblockchaininfo
```

---

## Fase 9: Documentación y Mantenimiento

### 9.1 Commitear Cambios
```bash
# Volver a tu máquina local
git add hosts/ infra.nix secrets/secrets.nix flake.nix
git commit -m "Add node01 configuration with disko and hardware setup"
git push origin docs/setup-guide
```

> **⚠️ CRÍTICO:** NO commitear:
> - `mykey.agekey`
> - `wireguard-keys/*-private.key` (solo las públicas si quieres)
> - `*.pem` (claves AWS)

### 9.2 Crear .gitignore
```bash
cat > .gitignore << 'EOF'
# Age keys
*.agekey

# WireGuard private keys
wireguard-keys/*-private.key

# AWS keys
*.pem

# Secrets (mantener solo los .age encriptados)
secrets/*.key
secrets/*.txt

# Nix
result
.direnv/
EOF

git add .gitignore
git commit -m "Add gitignore for sensitive files"
```

### 9.3 Actualizaciones Futuras

#### Actualizar Configuración
```bash
# Hacer cambios en infra.nix u otros archivos de configuración
# Luego aplicar los cambios

nix develop
nixos-rebuild switch \
  --flake .#node01 \
  --target-host ifuensan@TU-IP-PUBLICA \
  --build-host ifuensan@TU-IP-PUBLICA \
  --sudo
```

#### Actualizar NixOS y Paquetes
```bash
# Actualizar el flake.lock con las últimas versiones
nix flake update

# Aplicar actualizaciones
nixos-rebuild switch \
  --flake .#node01 \
  --target-host ifuensan@TU-IP-PUBLICA \
  --build-host ifuensan@TU-IP-PUBLICA \
  --sudo
```

#### Rollback en Caso de Problemas
```bash
# Desde el servidor
ssh ifuensan@TU-IP-PUBLICA

# Ver generaciones disponibles
sudo nix-env --list-generations --profile /nix/var/nix/profiles/system

# Hacer rollback a la generación anterior
sudo nixos-rebuild switch --rollback

# O a una generación específica
sudo /nix/var/nix/profiles/system-123-link/bin/switch-to-configuration switch
```

### 9.4 Monitoreo Continuo
```bash
# Script simple para monitorear el estado
cat > ~/monitor-peer-observer.sh << 'EOF'
#!/usr/bin/env bash
echo "=== Bitcoin Core ==="
sudo bitcoin-cli -datadir=/var/lib/bitcoind-mainnet getblockchaininfo | jq '.blocks, .headers, .verificationprogress'

echo -e "\n=== Services Status ==="
systemctl is-active bitcoind-mainnet peer-observer-ebpf-extractor peer-observer-p2p-extractor peer-observer-rpc-extractor nats

echo -e "\n=== Disk Usage ==="
df -h /var/lib/bitcoind-mainnet | tail -1
EOF

chmod +x ~/monitor-peer-observer.sh
./monitor-peer-observer.sh
```

---

## Checklist Final

### ✅ Sistema Base
- [ ] Instancia EC2 creada con 2 discos
- [ ] NixOS instalado en disco de 1TB
- [ ] SSH funciona con tu usuario
- [ ] Sistema arranca correctamente en NixOS

### ✅ Configuración
- [ ] `infra.nix` con `setup = false`
- [ ] `hosts/node01-disko.nix` con disco correcto
- [ ] `hosts/node01-hardware.nix` configurado
- [ ] Claves SSH públicas en `infra.nix`

### ✅ Secretos
- [ ] Clave age generada (`mykey.agekey`)
- [ ] Claves WireGuard generadas
- [ ] `secrets/secrets.nix` con clave SSH real del servidor
- [ ] Secretos encriptados (`.age` files)
- [ ] Rekey ejecutado correctamente

### ✅ Servicios
- [ ] `bitcoind-mainnet` activo y sincronizando
- [ ] `peer-observer-ebpf-extractor` activo
- [ ] `peer-observer-p2p-extractor` activo
- [ ] `peer-observer-rpc-extractor` activo
- [ ] `nats` activo

### ✅ Documentación
- [ ] Cambios commiteados en git
- [ ] `.gitignore` configurado
- [ ] Documentación actualizada

---

## Problemas Comunes y Soluciones

### Problema: "setup = true" no activa servicios
**Síntoma:** Los servicios de peer-observer no aparecen o están inactivos.

**Solución:** Cambiar a `setup = false` en `infra.nix`:
```nix
nodes = {
  node01 = {
    # ...
    setup = false;  # ← Cambiar de true a false
    # ...
  };
}
```

---

### Problema: Error de sintaxis en infra.nix
**Síntoma:** 
```
error: syntax error, unexpected ';', expecting end of file
at /nix/store/.../infra.nix:90:4
```

**Solución:** Buscar `};` duplicados, especialmente después de `extraModules`. Ejemplo de error común:
```nix
extraModules = [ 
  disko.nixosModules.disko
  ./hosts/node01-disko.nix 
];
};  # ← Este está de más
```

---

### Problema: No se puede conectar por SSH después del deploy
**Síntoma:** `Permission denied (publickey)` al intentar conectar.

**Solución:** 
1. Verificar que la clave pública está en `infra.nix` en la sección `admin.sshPubKeys`
2. Verificar permisos de la clave privada:
   ```bash
   chmod 600 ~/.ssh/id_ed25519
   ls -la ~/.ssh/id_ed25519  # Debería mostrar -rw-------
   ```
3. Si es necesario, agregar claves manualmente montando el disco (ver Fase 6.3.1)

---

### Problema: Sistema arranca en disco incorrecto
**Síntoma:** Después del reboot, sigues viendo Ubuntu en lugar de NixOS.

**Solución:** 
Cambiar disco de boot en AWS Console:
1. Stop la instancia
2. Detach disco Ubuntu (50GB)
3. Attach disco NixOS (1TB) como `/dev/sda1` (root device)
4. Start la instancia

**Verificación:**
```bash
ssh ifuensan@IP
# Si funciona y ves [ifuensan@node01:~]$, estás en NixOS ✓
```

---

### Problema: "age: error: no identity matched"
**Síntoma:**
```
[agenix] decrypting secrets...
age: error: no identity matched any of the recipients
```

**Solución:**
1. Verificar que `secrets/secrets.nix` tiene la clave SSH **real y completa** del servidor:
   ```bash
   # Obtener clave real
   ssh-keyscan TU-IP 2>/dev/null | grep ed25519
   
   # Comparar con secrets/secrets.nix
   cat secrets/secrets.nix | grep node01
   ```
   
2. Si no coinciden, actualizar `secrets/secrets.nix` con la clave correcta

3. Ejecutar rekey:
   ```bash
   cd secrets/
   nix run github:ryantm/agenix -- -r -i ../mykey.agekey
   cd ..
   ```

4. Re-deploy:
   ```bash
   nixos-rebuild switch --flake .#node01 --target-host ifuensan@IP --build-host ifuensan@IP --sudo
   ```

---

### Problema: "cannot add path ... lacks a signature"
**Síntoma:**
```
error: cannot add path '/nix/store/...' because it lacks a signature by a trusted key
```

**Solución Opción 1 (Recomendada):** Compilar en el servidor remoto
```bash
nixos-rebuild switch \
  --flake .#node01 \
  --target-host ifuensan@IP \
  --build-host ifuensan@IP \  # ← Esto compila en el servidor
  --sudo
```

**Solución Opción 2:** Deshabilitar verificación de firmas temporalmente
```bash
nixos-rebuild switch \
  --flake .#node01 \
  --target-host ifuensan@IP \
  --sudo \
  --option require-sigs false  # ← Solo para testing
```

---

### Problema: WireGuard falla al iniciar
**Síntoma:**
```
× wireguard-wg-peerobserver.service - WireGuard Tunnel
     Active: failed (Result: exit-code)
```

**Solución:** Esto es **normal en un setup de un solo nodo**. WireGuard es para conectar múltiples nodos entre sí. Los servicios principales (Bitcoin Core, extractors, NATS) funcionarán correctamente sin WireGuard.

Si necesitas múltiples nodos:
1. Asegúrate de que los secretos de WireGuard están correctamente encriptados (ver problema "age: error")
2. Configura todos los nodos en `infra.nix`
3. Verifica que las IPs de WireGuard no conflictúan

---

### Problema: Bitcoin Core no sincroniza
**Síntoma:** `bitcoin-cli getblockchaininfo` muestra progreso muy lento o detenido.

**Diagnóstico:**
```bash
# Ver logs
sudo tail -f /var/lib/bitcoind-mainnet/debug.log

# Ver peers conectados
sudo bitcoin-cli -datadir=/var/lib/bitcoind-mainnet getpeerinfo | wc -l

# Ver info de red
sudo bitcoin-cli -datadir=/var/lib/bitcoind-mainnet getnetworkinfo
```

**Soluciones:**
1. **Pocos peers:** Verificar firewall/security groups en AWS
2. **Sin conexión:** Verificar conectividad de red
3. **Disco lleno:** Verificar espacio disponible
   ```bash
   df -h /var/lib/bitcoind-mainnet
   ```

---

### Problema: Extractors no capturan eventos
**Síntoma:** Los logs de extractors no muestran eventos capturados.

**Diagnóstico:**
```bash
# Ver logs de cada extractor
sudo journalctl -u peer-observer-ebpf-extractor -f
sudo journalctl -u peer-observer-p2p-extractor -f
sudo journalctl -u peer-observer-rpc-extractor -f

# Verificar que Bitcoin Core está corriendo
sudo systemctl status bitcoind-mainnet

# Verificar NATS está corriendo
sudo systemctl status nats
```

**Soluciones:**
1. Bitcoin Core necesita estar completamente iniciado
2. Los extractors necesitan tiempo para conectarse
3. Verificar que NATS está activo y accesible

---

### Problema: Flake no encuentra configuración
**Síntoma:**
```
error: flake 'path:/...' does not provide attribute 'nixosConfigurations.node01'
```

**Solución:**
1. Verificar que `flake.nix` está correcto
2. Verificar que `infra.nix` está en el directorio raíz
3. Verificar sintaxis de ambos archivos:
   ```bash
   nix flake check
   ```

---

### Problema: Nix build falla por falta de memoria
**Síntoma:**
```
error: build of '/nix/store/...' failed
killed
```

**Solución:**
1. Aumentar tamaño de instancia EC2 (mínimo t3.medium)
2. Agregar swap temporalmente:
   ```bash
   sudo fallocate -l 4G /swapfile
   sudo chmod 600 /swapfile
   sudo mkswap /swapfile
   sudo swapon /swapfile
   ```
3. Usar `--build-host` para compilar en el servidor remoto

---

## Próximos Pasos

### 1. Monitoreo a Largo Plazo
- Configurar alertas para el estado de los servicios
- Monitorear el uso de disco (la blockchain crece constantemente)
- Verificar regularmente el progreso de sincronización

### 2. Segundo Nodo (Opcional)
- Repetir el proceso para `node02`
- Configurar WireGuard entre nodos
- Balancear cargas de trabajo

### 3. Webserver con Grafana (Opcional)
- Configurar `web01` en `infra.nix`
- Deploy del webserver
- Configurar dashboards de Grafana
- Visualizar métricas de peer-observer

### 4. Optimizaciones
- Ajustar configuración de Bitcoin Core según necesidades
- Configurar Tor/I2P si es necesario
- Implementar backups automatizados
- Optimizar costos de AWS

### 5. Contribución al Proyecto
- Documentar mejoras encontradas
- Reportar bugs a peer-observer-infra-library
- Compartir configuraciones útiles
- Contribuir código si encuentras oportunidades de mejora

---

## Recursos Adicionales

### Documentación Oficial
- **peer-observer:** https://github.com/peer-observer/peer-observer
- **infra-library:** https://github.com/peer-observer/infra-library
- **NixOS Manual:** https://nixos.org/manual/nixos/stable/
- **Nix Pills:** https://nixos.org/guides/nix-pills/
- **Bitcoin Core:** https://bitcoin.org/en/bitcoin-core/

### Herramientas Utilizadas
- **nixos-anywhere:** https://github.com/nix-community/nixos-anywhere
- **agenix:** https://github.com/ryantm/agenix
- **disko:** https://github.com/nix-community/disko
- **age:** https://github.com/FiloSottile/age
- **WireGuard:** https://www.wireguard.com/

### Comunidades
- **NixOS Discourse:** https://discourse.nixos.org/
- **NixOS Reddit:** https://reddit.com/r/NixOS
- **Bitcoin Stack Exchange:** https://bitcoin.stackexchange.com/

### Tutoriales Relacionados
- NixOS on AWS: https://nixos.wiki/wiki/Install_NixOS_on_Amazon_EC2
- Agenix Tutorial: https://github.com/ryantm/agenix#tutorial
- Bitcoin Core RPC Guide: https://developer.bitcoin.org/reference/rpc/

---

## Tiempo Estimado Total

| Fase | Primera Vez | Subsecuentes |
|------|-------------|--------------|
| Preparación | 1-2 horas | 15 min |
| Deploy inicial | 30-60 min | 20 min |
| Troubleshooting | 2-4 horas | 0-30 min |
| Verificación | 30 min | 10 min |
| **Total** | **4-8 horas** | **45-75 min** |

> **Nota:** La primera vez siempre toma más tiempo debido al aprendizaje y troubleshooting. Los deploys subsecuentes son mucho más rápidos una vez que tienes todo configurado correctamente.

---

## Glosario

- **NixOS:** Sistema operativo Linux basado en el gestor de paquetes Nix, con configuración declarativa e inmutable
- **Flake:** Formato moderno de Nix para definir proyectos con dependencias versionadas
- **Disko:** Herramienta para particionar y formatear discos de forma declarativa en NixOS
- **Agenix:** Herramienta para gestionar secretos encriptados en NixOS usando age
- **nixos-anywhere:** Herramienta para instalar NixOS remotamente en cualquier servidor Linux
- **peer-observer:** Conjunto de herramientas para monitorear el comportamiento de nodos Bitcoin Core
- **Extractor:** Componente de peer-observer que captura eventos específicos (eBPF, P2P, RPC, logs)
- **NATS:** Sistema de mensajería que conecta los extractors con las herramientas de análisis
- **WireGuard:** VPN moderna y rápida usada para conectar nodos de forma segura
- **Age:** Herramienta de encriptación moderna y simple para archivos

---

## Notas Finales

### Seguridad
- Nunca expongas las claves privadas (`.agekey`, `.pem`, WireGuard private keys)
- Usa un password manager para guardar secretos
- Revisa regularmente los security groups de AWS
- Mantén el sistema actualizado: `nix flake update` regularmente
- Considera usar fail2ban o similar para protección SSH adicional

### Costos de AWS
- Una instancia t3.medium 24/7: ~$30-40/mes
- Almacenamiento de 1TB EBS: ~$100/mes
- Transferencia de datos: Variable según uso
- **Total estimado:** $130-150/mes para un nodo completo

### Backup
Considera implementar backups de:
- Configuración de NixOS (`infra.nix`, `flake.nix`, etc.)
- Claves WireGuard
- Datos críticos de Bitcoin Core si es necesario
- Snapshots de EBS en AWS

### Performance
- Para producción, considera instancias más grandes (c5.xlarge o superior)
- SSD NVMe (io2) para mejor rendimiento de I/O
- Monitorear uso de CPU/RAM/Disco regularmente

---

## Agradecimientos

Gracias a:
- **0xB10C** por crear peer-observer y peer-observer-infra-library
- **Comunidad de NixOS** por las excelentes herramientas
- **Bitcoin Core developers** por mantener la red Bitcoin
- Todos los contribuidores de los proyectos open source utilizados

---

## Licencia

Esta guía se proporciona "tal cual" sin garantías de ningún tipo. Úsala bajo tu propio riesgo y responsabilidad.

---

**¡Éxito con tu despliegue de peer-observer!** 🎉🚀

Si encuentras errores en esta guía o tienes sugerencias de mejora, por favor contribuye al proyecto.

**Versión:** 1.0
**Última actualización:** Diciembre 2025
**Autor:** Basado en experiencia de despliegue real
