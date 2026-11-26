# TIA LT1793 – PCB hecha a mano (rev. 1.1), paquete para JLCPCB

Placa de 2 capas, 58 × 40 mm, del amplificador de transimpedancia con LT1793 (±15 V), con plano de GND en las dos caras, anillo de guarda alrededor de la entrada `IN` y 54 vías de unión. Se diseñó y colocó a mano en Altium Designer 26 (colocación, enrutado inicial con autorruteador, vertidos, vías, serigrafía y reglas ajustadas a JLCPCB).

## Contenido (`fabricacion/`)

| Fichero | Para qué |
|---|---|
| `TIA_LT1793_manual_JLCPCB_Gerbers.zip` | Gerber (cobre, máscara, serigrafía, paste, contorno) y taladros, para subir a JLCPCB |
| `BOM_TIA_LT1793_manual_JLCPCB.csv` | Lista de piezas con referencias LCSC (12 líneas, 17 piezas; `TP1` no se compra) |
| `CPL_TIA_LT1793_manual_JLCPCB.csv` | Posición y giro de cada pieza (formato JLCPCB, cara superior) |

## Cambios de la rev. 1.1 (2026-11-26)

- **BNC J1 y J2:** el cntitle `BNC-KWE-6` (`C20415789`) se quedó sin stock en JLCPCB. Se sustituye por dosinconn `DOSIN-801-0078` (`C709676`), BNC hembra acodado de 50 Ω con rosca de panel M12. Usa la misma huella: pin central y 4 patas en un cuadrado de 8,0 mm (8,1 mm en el original), cuerpo de 33,9 mm y eje a 7 mm de la placa. Cambian la BOM y nada más.
- **Serigrafía:** las etiquetas `+15V`, `GND` y `-15V` pasan encima de la borna J3, porque antes quedaban bajo su cuerpo de plástico. Respecto a la rev. 1 solo cambia la capa de serigrafía superior (GTO). Cobre, máscaras, pasta, contorno, taladros y CPL son idénticos.

## Parámetros de la placa

- FR-4, 1,6 mm, cobre exterior de 1 oz, 2 capas. Acabado LeadFree HASL.
- Regla de separación 0,2 mm (0,4 mm alrededor de la pista `IN`); pistas de 0,15 mm mínimo y 0,5 mm en `VCC` y `VEE`; vías de 0,3 / 0,6 mm tapadas (*tented*).
- Cobre retraído 0,5 mm del borde de la placa; 4 agujeros M3 de 3,2 mm sin metalizar.
- Vaciado estrecho (0,45 mm por lado) en el plano inferior bajo la pista `IN`.
- DRC de Altium: 0 violaciones, con tres reglas de serigrafía y máscara ajustadas a 0,1 mm (capacidad de JLCPCB).

## Pendiente de verificar

- Giros de la CPL en la vista previa de JLCPCB: pin 1 de U1, polaridad de los tántalos C7 y C8 (comprobados en la vista previa), orientación de J3.
- Stock de U1 (`C665301`) y de los BNC (`C709676`) en el momento del pedido.
- Distancia del cobre de J1 al borde: 0,33 mm (J2: 0,6 mm). Dentro de los 0,25 mm de JLCPCB para placa fresada, pero con poco margen.
- Huellas propias no contrastadas con los datasheets.

No se publican los ficheros fuente de Altium (`.PcbDoc`, `.PrjPcb`) porque incrustan rutas locales del equipo.
