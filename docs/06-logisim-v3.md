# Paso 6 — Reconstrucción del cableado (v3, 27/11/2026)

**Archivo vigente:** [CPU16_Harvard_v3.circ](../logisim/CPU16_Harvard_v3.circ). El archivo anterior `cpu16_harvard_prototipo.circ` queda histórico y no debe usarse para probar el procesador.

## Cambios

La versión previa dependía de túneles y no comprobaba suficientemente las conexiones entre terminales. Se reconstruyeron todos los circuitos sin ningún túnel, con conexiones físicas de cable, puertos de subcircuito explícitos y geometría basada en el código fuente de Logisim Evolution v3.9.0. No se modificó el ISA definido en pasos 1 a 5.

| Circuito | Segmentos | Redes físicas | Terminales cableados |
|---|---:|---:|---:|
| CPU16 | 218 | 41 | 102 |
| ALU16 | 144 | 28 | 74 |
| REGS12 | 255 | 34 | 121 |
| RAM16_ASINC | 291 | 45 | 138 |
| CONTROL | 162 | 45 | 96 |
| CAMPOS_IR | 24 | 7 | 16 |
| PC16 | 48 | 11 | 25 |
| MEM_INTERFAZ | 49 | 13 | 28 |
| Total | 1191 | 224 | 600 |

Hay 27 puertos sin uso deliberado, exclusivamente salidas o ramas de splitters descartadas. La auditoría independiente del XML no detectó entradas flotantes, anchos incompatibles ni múltiples fuentes para un mismo bit. Los cruces sin empalme no conectan señales.

## Pruebas sobre un modelo reconstruido del XML

- ALU: 1280 casos de operaciones y flags.
- CONTROL: 1920 combinaciones representativas de códigos, campos y Z.
- REGS12 y RAM: 12 registros, 16 palabras y comprobaciones de direcciones reservadas.
- CPU completa: cinco arreglos de búsqueda, incluyendo duplicados (primer índice), y un programa adicional con operaciones aritméticas, lógicas y STORE/LOAD.

| Valor 100 en índice | R4 final | PC final decimal | Ciclos hasta bucle |
|---|---:|---:|---:|
| 0 | 0 | 12 | 7 |
| 2 | 2 | 12 | 21 |
| 5 | 5 | 12 | 42 |
| 9 | 9 | 12 | 70 |
| Ausente | 10 | 11 | 74 |

**Limitación:** estas pruebas ejecutan un modelo lógico construido a partir de los segmentos de cable y componentes del XML, no el simulador oficial. La importación y simulación real de Logisim Evolution todavía no se comprobaron. No se recibió la ALU original de clases. El generador y el verificador de v3 se entregaron junto con el archivo en el paquete ZIP de esta etapa.

## Prueba en Logisim

Abrir CPU16_Harvard_v3.circ y seleccionar CPU16. Con RUN=0 y CLK=0, activar y desactivar RESET. Cargar las diez palabras de RAM usando DBG_ADDR, DBG_DIN, DBG_WRITE=1 y flancos ascendentes de CLK. Desactivar DBG_WRITE, activar RUN y aplicar flancos del reloj. Para `12,23,34,45,56,100,78,89,90,11` en decimal, el resultado esperado es PC=000C y R4=0005 en hexadecimal después de 42 flancos. RAM tiene 16 palabras; las direcciones fuera de rango leen cero y no permiten escritura. RESET no borra RAM.

La ROM conserva el programa ilustrativo del paso 2; el paso 7 formalizará las etiquetas de terminación requeridas. OR inclusivo y la convención de préstamo continúan sujetos a confirmación.

Fuente de geometría: https://github.com/logisim-evolution/logisim-evolution/tree/v3.9.0
