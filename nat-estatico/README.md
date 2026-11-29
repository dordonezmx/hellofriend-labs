# NAT estático: Inside/Outside Local y Global

Entrada del blog: https://hellofriend.mx/2026/11/29/cisco-nat-inside-and-outside-local-vs-global/

## Topología

```
Host (192.168.12.2) --- Gi0/0 [R1 / Router-NAT] Gi0/1 --- (192.168.23.2) Web Server
        inside           192.168.12.1  192.168.23.1          outside
```

## Objetivo

Traducir la IP privada del host (192.168.12.2) a 192.168.23.1 para que el Web Server la vea con esa dirección.

## Archivos

- `R1.cfg`: configuración de NAT en el router.
- `verificacion.txt`: comandos para comprobar el resultado.

## Error común

`ip nat source static ...` (sin la palabra `inside`) activa el modo NVI y crea la interfaz `NVI0`; con interfaces `ip nat inside/outside` esa regla nunca se aplica. La forma correcta es `ip nat inside source static <inside local> <inside global>`.
