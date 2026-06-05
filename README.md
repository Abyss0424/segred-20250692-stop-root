# Attack-03 — STP Root Bridge Claim Attack

> **Autor:** Julio Pujols  
> **Matrícula:** 20250692  
> **Red asignada:** 192.168.92.0/24  
> **Video demostrativo:** <https://youtu.be/x4klH6GVziA>

-----

## 1. Objetivo del Laboratorio

Demostrar el ataque **STP Root Claim** enviando BPDUs con prioridad 0 para forzar
al switch a elegir al atacante como Root Bridge, alterando la topología STP, y
mitigarlo con BPDU Guard en un entorno de laboratorio aislado sobre PNETLab + vIOS-L2.

-----

## 2. Objetivo del Script

`stp_root.py` construye y envía BPDUs de Configuración STP cada 2 segundos
(hello interval) declarando prioridad 0 en el Bridge ID, garantizando que ningún
switch legítimo tenga un Bridge ID inferior.

### 2.1 Parámetros

|Parámetro     |Descripción                                |Ejemplo            |
|--------------|-------------------------------------------|-------------------|
|`-i / --iface`|Interfaz de red                            |`eth0`             |
|`-m / --mac`  |MAC de origen (opcional, default: MAC real)|`aa:bb:cc:dd:ee:ff`|

### 2.2 Requisitos

|Requisito  |Versión     |
|-----------|------------|
|Python     |3.6+        |
|Scapy      |>= 2.4.0    |
|SO         |Linux / Kali|
|Privilegios|root / sudo |

```bash
pip install -r requirements.txt
```

-----

## 3. Funcionamiento del Script

### Flujo de ejecución

```
1. Obtener MAC real de la interfaz (o usar -m)
2. Construir BPDU con _build_bpdu(src_mac)
3. Bucle: enviar BPDU → esperar 2s → repetir
   (2s = hello interval STP; mantiene al switch creyendo que somos root)
4. Al interrumpir: mostrar totales
```

### Estructura del BPDU enviado

```
[ Dot3 src=attacker_mac dst=01:80:c2:00:00:00 ]
  └─[ LLC dsap=0x42 ssap=0x42 ctrl=0x03 ]
      └─[ STP proto=0 version=0 bpdutype=0 ]
            rootid=0        ← Priority 0 en Root ID
            rootmac=attacker_mac
            pathcost=0      ← costo directo al root
            bridgeid=0      ← Priority 0 en Bridge ID
            bridgemac=attacker_mac
```

### Por qué funciona

```
SW1 (root actual, priority=4096) recibe BPDU con rootid=0
  → Bridge ID recibido (0:attacker_mac) < Bridge ID actual (4096:SW1_mac)
  → SW1 actualiza topología: atacante = nuevo Root Bridge
  → Tráfico puede redirigirse por el atacante
```

**Nota:** El script envía BPDUs IEEE 802.1D. En redes PVST+ afecta principalmente
VLAN 1; la contramedida (BPDU Guard) funciona para cualquier tipo de BPDU.

-----

## 4. Documentación de la Red

### Topología

```
        R1 (vios-15.5.3M) — 192.168.92.1/24
              |
        SW1 (priority=4096, ROOT LEGÍTIMO)
        Gi0/1 ← Attacker ← envía BPDUs con priority=0
        Gi0/3 ── trunk ──► SW2 (priority=8192)
```

### Direccionamiento e interfaces

|Dispositivo|Interfaz|IP/Máscara         |VLAN  |Rol            |
|-----------|--------|-------------------|------|---------------|
|R1         |Gi0/0   |192.168.92.1/24    |10    |Gateway        |
|SW1        |Gi0/1   |—                  |10 acc|Puerto atacante|
|SW1        |Gi0/3   |—                  |trunk |Uplink a SW2   |
|Attacker   |eth0    |192.168.92.x (DHCP)|10    |Atacante       |

### Spanning Tree

|Switch|Prioridad VLAN 10|Rol                    |
|------|-----------------|-----------------------|
|SW1   |4096             |Root primary (legítimo)|
|SW2   |8192             |Root secondary         |

-----

## 5. Ejecución

### Estado inicial (root = SW1)

```
SW1# show spanning-tree vlan 10
! "This bridge is the root"
```

### Ejecutar el ataque

```bash
sudo python3 stp_root.py -i eth0
```

### Verificar impacto

```
SW1# show spanning-tree vlan 10
! Root ID cambia: priority 0, Address = MAC del atacante
```

-----

## 6. Contramedida

### Mecanismo

**BPDU Guard** err-deshabilita el puerto al recibir cualquier BPDU. Se aplica en
puertos de acceso donde no deben existir switches, neutralizando el ataque al
desactivar el puerto en cuanto detecta el primer BPDU del atacante.

### Configuración en SW1

```
SW1(config)# interface GigabitEthernet0/1
SW1(config-if)# spanning-tree bpduguard enable
SW1(config-if)# end
SW1# write memory
```

### Recuperar puerto err-disabled (tras la prueba)

```
SW1(config)# interface GigabitEthernet0/1
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

### Verificación

```
SW1# show interfaces Gi0/1 status
! err-disabled (BPDU Guard activó al recibir el BPDU)

SW1# show spanning-tree vlan 10
! "This bridge is the root" — SW1 mantiene el root
```

-----

## 7. Conclusiones

Lo que más me sorprendió de este ataque fue lo fácil que resultó secuestrar la topología de spanning-tree. Con solo enviar BPDUs anunciando una prioridad de 0, vi cómo SW1 dejaba de ser el root bridge y reconocía al atacante como la nueva raíz de la red. Entendí que STP confía ciegamente en la prioridad anunciada en los BPDUs y que no tiene ningún mecanismo propio para verificar quién debería ser realmente el root bridge.

## Al aplicar BPDU Guard en el puerto del atacante, comprobé que el puerto pasaba a estado err-disabled en el mismo instante en que recibía el primer BPDU, cortando el ataque antes de que pudiera afectar la topología. Me quedó claro que BPDU Guard debe estar activo en todos los puertos de acceso, porque ningún equipo de usuario tiene un motivo legítimo para enviar BPDUs, y cualquier intento de hacerlo debe tratarse como un ataque.

## 8. Referencias

- IEEE 802.1D — Spanning Tree Protocol
- Cisco BPDU Guard Configuration Guide
- Scapy STP Layer: scapy.layers.l2.STP
