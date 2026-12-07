# Homelab · Active Directory, Linux y VMware

> 🚧 **En construcción:** esta es la arquitectura que estoy montando. Iré actualizando el estado de cada parte.

Laboratorio personal para practicar la administración de sistemas y el soporte técnico tal como se hace en una empresa pequeña o mediana. Todo corre en un único PC con **VMware Workstation Pro**.

## Arquitectura

```
                    ┌────────────── VMware Workstation Pro (host Windows 11) ──────────────┐
                    │                                                                     │
 Internet ── NAT ───┤   LNX-01 (Ubuntu Server)        ESXI-01 (ESXi 8 anidado)             │
                    │        │                             │                              │
                    │ ───────┴────────── red aislada lab-lan 192.168.10.0/24 ─────────────│
                    │        │                             │                              │
                    │   SRV-DC01 (Windows Server)     PC-CLI01 (Windows 11)                │
                    │   AD DS + DNS · lab.local       Unido al dominio                     │
                    └─────────────────────────────────────────────────────────────────────┘
```

| Máquina | Sistema | IP | Función |
|---|---|---|---|
| SRV-DC01 | Windows Server | 192.168.10.10 | Controlador de dominio `lab.local`, DNS, carpetas compartidas, GPO |
| PC-CLI01 | Windows 11 Enterprise | 192.168.10.21 | Puesto de usuario unido al dominio |
| LNX-01 | Ubuntu Server LTS | 192.168.10.30 | Servidor Linux: SSH, scripts y servicios |
| ESXI-01 | VMware ESXi 8 | DHCP (NAT) | Hipervisor tipo 1 anidado para practicar vSphere |

## Qué practico aquí

- **Active Directory:** OUs por departamento, usuarios, grupos con el modelo **AGDLP**, permisos NTFS y de recurso compartido.
- **Directivas de grupo (GPO):** contraseñas, bloqueo de pantalla y restricciones por departamento. Comprobación con `gpresult /r`.
- **Soporte:** resolución de incidencias reales del laboratorio, documentadas como tickets en ServiceNow (ver [it-support-runbooks](https://github.com/justinalexander091106-w/it-support-runbooks)).
- **Virtualización:** snapshots, clonado, plantillas, redes virtuales y datastores en ESXi.
- **Linux:** usuarios y permisos, systemd, SSH con claves, cron y logs.

## Buenas prácticas aplicadas

- Red de laboratorio **aislada** de la red de casa.
- **Snapshots** antes de cada cambio importante (`instalacion-limpia`, `laboratorio-base`).
- Configuración hecha con **scripts versionados** en Git (ver [powershell-sysadmin](https://github.com/justinalexander091106-w/powershell-sysadmin)).
- Ninguna contraseña en el repositorio.

## Próximos pasos

- [ ] Wazuh (SIEM) para centralizar y analizar los logs de Windows y Linux
- [ ] Copias de seguridad automáticas de las máquinas virtuales
- [ ] Segundo controlador de dominio para alta disponibilidad
