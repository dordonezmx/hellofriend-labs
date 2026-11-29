# hellofriend-labs

Configuraciones y scripts de los laboratorios publicados en [hellofriend.mx](https://hellofriend.mx).

Cada carpeta corresponde a una entrada del blog y contiene los archivos `.cfg` (para pegar en la consola del equipo), los comandos de verificación y un README con la topología.

## Laboratorios

| Carpeta | Tema | Entrada |
|---|---|---|
| [`nat-estatico/`](nat-estatico/) | NAT estático: Inside/Outside Local y Global | [Cisco NAT – Inside and Outside Local vs Global](https://hellofriend.mx/2026/11/29/cisco-nat-inside-and-outside-local-vs-global/) |

## Convenciones

- Un archivo `.cfg` por equipo (`R1.cfg`, `SW1.cfg`...).
- `verificacion.txt` con los comandos `show` y `debug` usados en la entrada.
- Las configuraciones se prueban en PNETLab con imágenes IOSv.
