# Temporizador Programable de Propósito General

Prototipo funcional de un temporizador programable implementado sobre 
placa perforada, capaz de controlar cargas de red (230 V AC) mediante 
lógica de baja tensión (12 V DC), sin uso de microcontroladores.

Proyecto final de la asignatura **Electrónica Analógica (EA-EIA – 820222)**  
Grado en Ingeniería Electrónica Industrial y Automática — UPC EEBE (2025/2026)

---

## Descripción del Sistema

El circuito se divide en cinco etapas:

1. **Acondicionamiento de entrada** — Antirrebote con puertas NAND Schmitt Trigger (CD4093)
2. **Control lógico y memoria** — Secuenciación con biestables tipo D (CD4013): fase T-sleep → T-on
3. **Temporización** — Dos osciladores-contadores asíncronos (CD4060) con potenciómetros y selectores rotativos para ajustar tiempos de 1 segundo a 11 horas
4. **Adaptación de señal** — Transistor NPN (BC547) en conmutación
5. **Etapa de potencia** — Aislamiento galvánico mediante opto-triac (MOC3043M) y TRIAC Snubberless (BTA06-600BW) con detección de cruce por cero

---

## Herramientas Utilizadas

- **Proteus Design Suite** — Simulación analógica y diseño del esquemático
- **KiCad** — Modelo 3D y guía de distribución de componentes
- **Osciloscopio** — Validación experimental de señales T-sleep y T-on

---

## Rango de Temporización

| Pin CD4060 | T mínimo | T máximo |
|------------|----------|----------|
| Pin 7      | ~1 s     | ~30 s    |
| Pin 14     | ~16 s    | ~8 min   |
| Pin 1      | ~4 min   | ~2,2 h   |

---

## Presupuesto

Coste total del prototipo físico: **60,54 €**  

---

## Archivos del Repositorio

- `/proteus/` — Proyecto de simulación en Proteus
- `/kicad/` — Modelo 3D y esquemático en KiCad
- `/fotos/` — Imágenes del prototipo físico y capturas de osciloscopio
- `memoria_tecnica.pdf` — Memoria técnica completa del proyecto
