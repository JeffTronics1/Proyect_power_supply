# 📚 Documentación de Ingeniería, Manual de Usuario y Cálculos Térmicos

<div align="center">

![User Manual](https://img.shields.io/badge/Manual%20de%20Usuario-PDF%2011%20Páginas-0078D4?style=for-the-badge&logo=readthedocs&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-Thermal%20%26%20Power%20Calc-217346?style=for-the-badge&logo=microsoftexcel)
![Datasheets](https://img.shields.io/badge/Datasheets-Reference%20PDFs-EC1C24?style=for-the-badge&logo=adobeacrobatreader)
![Draw.io](https://img.shields.io/badge/Draw.io-Architecture%20Diagrams-F08705?style=for-the-badge&logo=diagramsdotnet)
![Power](https://img.shields.io/badge/Potencia%20Total-151.9%20W-ffb400?style=for-the-badge)

**Manual oficial de operación y seguridad del equipo, análisis de balance energético, cálculos de disipación térmica por convertidor, hojas de datos oficiales y diagramas de arquitectura del sistema.**

[⬅️ Volver al README Principal](../README.md) • [📖 Ver Manual de Usuario (PDF)](./Manual_JeffTronics.pdf) • [🛠️ Ir a Esquemáticos y PCB (Trunk)](../PCB/Trunk/README.md)

</div>

---

## 📖 Documento Destacado: Manual de Usuario (`Manual_JeffTronics.pdf`)

> **Guía oficial de operación, seguridad y mantenimiento de la Fuente de Alimentación Multisalida de Laboratorio *Jeff Tronics*** (11 páginas ilustradas con vistas del gabinete ensamblado de $205.2\text{ mm} \times 187.6\text{ mm} \times 129.96\text{ mm}$, planos acotados y render 3D de la PCB de 4 capas).

<div align="center">

[![Descargar Manual de Usuario](https://img.shields.io/badge/📥_Abrir_Manual_de_Usuario-Manual__JeffTronics.pdf-D9381E?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](./Manual_JeffTronics.pdf)

</div>

### 📑 Contenido del Manual (9 Secciones)

| Sección | Tema Principal | Qué encontrarás |
| :---: | :--- | :--- |
| **1** | **Conozca su fuente** | Descripción general de las 5 salidas ($+12\text{ V}$, $+5\text{ V}$, $+3.3\text{ V}$, $-12\text{ V}$ y ajustable $+1.25\text{ V}$ a $+15\text{ V}$) y aplicaciones de laboratorio previstas. |
| **2** | **Seguridad del usuario y de la carga** | Normas frente a riesgo eléctrico, sobrecarga, cortocircuito, sobretensión, polaridad, ventilación y actuación ante anomalías. |
| **3** | **Especificaciones eléctricas** | Tabla nominal por canal ($151.9\text{ W}$ agregados), alimentación de red ($110\text{ VCA} / 60\text{ Hz}$), bus interno de $24\text{ VCC}$ e interpretación de corriente y potencia. |
| **4** | **Arquitectura y construcción** | Etapas de rectificación, banco de $20,400\text{ }\mu\text{F}$, convertidores (`SY8205`, `TPS54360`, `LM2596`) y organización de la **PCB de 4 capas** (`Top Layer 1`, `Gnd`, `Pwr`, `Bottom Layer`). |
| **5** | **Controles y conexiones** | Función del interruptor general, LED indicador, voltímetro, potenciómetro, fusible, referencia común `GND` y correspondencia interna `J1`–`J5`. |
| **6** | **Operación paso a paso** | Procedimientos seguros de preparación, uso de salidas fijas, ajuste sin carga de la salida variable y secuencia de apagado. |
| **7** | **Ejemplos de conexión** | Casos prácticos para lógica ($5\text{ V}$ y $3.3\text{ V}$), alimentación simétrica ($\pm 12\text{ V}$), salida ajustable ($9\text{ V}$) y cálculo de carga simultánea. |
| **8** | **Diagnóstico y mantenimiento** | Tabla de solución de fallas por síntoma, inspección, limpieza, criterios de reemplazo de fusible y transporte. |
| **9** | **Consulta técnica y soporte** | Conceptos clave de potencia, alcance del voltímetro integrado, referencia del proyecto y disposición final de residuos electrónicos. |

---

## 🗂️ 1. Inventario de Archivos en `Documentation/`

Esta carpeta centraliza el manual de usuario, el análisis de potencia, los requerimientos del proyecto y la arquitectura del sistema:

| Ícono | Directorio / Archivo | Formato | Función dentro del Proyecto |
| :---: | :--- | :---: | :--- |
| 📖 | **`Manual_JeffTronics.pdf`** | `PDF (11 págs.)` | **Manual de Usuario Oficial:** Guía ilustrada de seguridad, especificaciones, arquitectura de 4 capas, operación paso a paso y diagnóstico de la fuente *Jeff Tronics*. |
| 📸 | **`Capture_the_buck_calculator/`** | `Carpeta` | Capturas de la calculadora en Excel (*Power Dissipation Calcu.*) que evalúa el comportamiento térmico y el consumo de corriente de cada regulador DC/DC. |
| 📄 | **`Datasheets/`** | `Carpeta` | Hojas de datos oficiales de los fabricantes para los convertidores conmutados (`SY8205FCC`, `TPS54360DDAR`, `LM2596SX-ADJ/NOPB`) y semiconductores. |
| 📐 | **`Diagrams/`** | `Carpeta` | Archivos editables y exportaciones de imagen de la arquitectura funcional (Diagrama de Bloques y Árbol de Potencia). |
| 📊 | **`Power_supply_design.xlsx`** | `Excel` | **Libro maestro de ingeniería.** Contiene especificaciones eléctricas, requisitos, restricciones de diseño PCB y la lista de materiales (BOM). |

---

## 📐 2. Diagramas de Arquitectura (`Diagrams/`)

<div align="center">

### 🔹 Diagrama de Bloques del Sistema
*Detalla la cadena funcional desde la entrada de **18 VAC**, protecciones primarias, rectificación, filtrado EMI, hasta la partición en los 5 canales DC/DC y la instrumentación visual.*

![Diagrama de Bloques](./Diagrams/Block_diagram.png)

<br>

### 🔹 Árbol de Potencias (Power Tree)
*Ilustra el flujo jerárquico de energía, detallando corrientes por rama, eficiencias de conversión, pérdidas estimadas y la distribución de los **151.9 W** de potencia instalada.*

![Árbol de Potencias](./Diagrams/Power_tree.png)

</div>

---

## 🧮 3. Calculadora de Balance Energético y Térmico (`Capture_the_buck_calculator/`)

Las ecuaciones de dimensionamiento de componentes pasivos se encuentran incrustadas en los esquemáticos de Altium Designer. Para garantizar la viabilidad del diseño y evitar sobrecalentamientos, se utilizó una plantilla en Excel que evalúa las condiciones de peor caso (*Worst Out Current case*) para cada convertidor.

### 📥 Parámetros de Entrada (Input Data)
* **`Vin`:** Tensión de entrada proveniente del bus DC (ej. **24 V**).
* **`Vout`:** Tensión de salida del canal correspondiente (ej. **15 V**, **12 V**, **5 V**).
* **`Worst Out Current case`:** Corriente máxima demandada por la carga (ej. **3 A**, **5 A**).
* **`Effi`:** Eficiencia nominal del convertidor extraída del datasheet a plena carga (ej. **0.915** o **91.5%**).
* **`Thermal θJA`:** Resistencia térmica de unión a ambiente del encapsulado en **°C/W**.
* **`Temp Amb`:** Temperatura ambiente de operación (ej. **27 °C**).

### 📤 Resultados del Análisis (Output Data)
* **`Wout`** ($P_{out}$): Potencia real entregada a la carga ($V_{out} \times I_{out}$).
* **`Win`** ($P_{in}$): Potencia total demandada al bus de **24 VDC** ($W_{out} / \text{Effi}$).
* **`Wdiff`** ($P_{loss}$): Potencia disipada en forma de calor por el circuito integrado ($W_{in} - W_{out}$).
* **`Power Dis`** ($T_j$): Estimación de la temperatura de la unión térmica del chip.
* **`Iin`:** Corriente media exigida al bus principal de entrada ($W_{in} / V_{in}$). Este valor es crítico para dimensionar el banco de capacitores principal y el inductor del filtro EMI.

---

## 📊 4. Libro Maestro de Diseño (`Power_supply_design.xlsx`)

Este documento centraliza la trazabilidad completa del hardware a través de 5 pestañas técnicas interconectadas:

| Pestaña Técnica | Descripción del Contenido |
| :--- | :--- |
| **`1. Especificaciones`** | Cuadro de carga de las 5 salidas, tensiones, corrientes máximas (**17 A** acumulados), potencia total (**151.9 W**) y gráfico comparativo por canal. |
| **`2. Req. Funcionales`** | Trazabilidad de los requerimientos de diseño vinculados directamente con las topologías de los esquemáticos. |
| **`3. Req. No Funcionales`** | Reglas de interfaz de usuario: Voltímetro, LED de presencia de bus 24V y potenciómetro. |
| **`4. Restricciones`** | Reglas críticas de ruteo de pistas de PCB para soportar **6.381 A** en el bus DC y **17 A** en los planos de masa (GND). |
| **`5. Lista de Componentes`** | **BOM consolidada de 66 ítems** con designadores estandarizados bajo norma IPC, listos para ensamble. |