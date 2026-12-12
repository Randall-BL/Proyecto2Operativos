# ChromaScope: procesamiento distribuido de imágenes con MPI

Proyecto 2 del curso CE 4303 Principios de Sistemas Operativos, Instituto Tecnológico de Costa Rica (2026). Es un clúster que procesa una imagen repartida entre varias máquinas, con drivers de kernel propios para el hardware de salida.

> Respaldo de [ChrisRC7/Proyecto2Operativos](https://github.com/ChrisRC7/Proyecto2Operativos) con su historial completo y todas sus ramas.

## Cómo funciona

- **Nodos:**
  - una Raspberry Pi 4 es el nodo maestro (rank 0);
  - las laptops del equipo son workers;
  - se conectan por MPI sobre la VPN Tailscale.
- **Reparto del trabajo:**
  - el maestro lee una imagen PPM y la divide en franjas;
  - cifra cada franja con ChaCha20 (RFC 8439) y la envía a un worker;
  - cada worker descifra su franja, calcula el histograma HSV y aplica un filtro RGB;
  - `MPI_Reduce` junta los histogramas en el maestro.
- **Drivers de kernel** (módulos `.ko`):
  - uno de GPIO mueve un servo SG90;
  - otro de LCD muestra el histograma en una pantalla TFT;
  - las aplicaciones usan los drivers solo a través de dos bibliotecas estáticas (`libchromascope_gpio.a` y `libchromascope_lcd.a`).
- **Monitor de recursos:** cada nodo reporta su uso de recursos (`resource_monitor.c`).

## Scripts

| Script | Uso |
|---|---|
| `sync_sources.sh` | Copia el código de la Raspberry a los workers (rsync, o tar y scp si no hay rsync) |
| `run_cluster.sh` | Carga los drivers, compila en cada nodo, arma el hostfile de MPI y lanza el programa; con `--bench`, mide el speedup de 1 a N workers |
| `ChromaScope/scripts/` | Pruebas de MPI con 2 y 4 nodos sobre Tailscale |

La explicación técnica completa está en `ChromaScope_Explicacion.md` y el resumen en `ChromaScope_Resumen.pdf`.

## Equipo

ChrisRC7, Yerik1, GABOBB y Randall-BL.
