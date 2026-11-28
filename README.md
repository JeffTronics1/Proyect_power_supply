# ⚡ Fuente de Alimentación Multisalida de Laboratorio (151.9 W)

<div align="center">

<img src="./Documentation/Diagrams/Enclosure_Preview.png" alt="Diseño Mecánico y PCB - Jeff Tronics Power Supply" width="90%" />

<br><br>

![Hardware](https://img.shields.io/badge/Hardware-Open%20Source-orange?style=for-the-badge&logo=open-source-hardware)
![Altium Designer](https://img.shields.io/badge/Altium%20Designer-4--Layer%20PCB-005596?style=for-the-badge&logo=altiumdesigner)
![Fusion 360](https://img.shields.io/badge/Fusion%20360-3D%20Enclosure%20CAD-FF6C00?style=for-the-badge&logo=autodesk)
![User Manual](https://img.shields.io/badge/Manual%20de%20Usuario-PDF%20(11%20Págs.)-blue?style=for-the-badge&logo=adobeacrobatreader)
![Status](https://img.shields.io/badge/ERC%20%26%20DRC-Validated-brightgreen?style=for-the-badge)

**Ingeniería electrónica y mecatrónica integral: Arquitectura estrictamente jerárquica en Altium Designer, PCB multicapa de 4 capas, integración electro-mecánica 3D (ECAD-MCAD), modelado energético en Excel y Manual de Usuario oficial.**

[📖 Manual de Usuario (PDF)](./Documentation/Manual_JeffTronics.pdf) • [📚 Documentación y Cálculos](./Documentation/README.md) • [🛠️ Esquemáticos y PCB 4 Capas](./PCB/Trunk/README.md)

</div>

---

## 🚀 Resumen del Proyecto

Este repositorio documenta el diseño completo de una **Fuente de Alimentación de $151.9\text{ W}$ y 5 Canales**, desarrollada específicamente para soportar cargas críticas en entornos de laboratorio, sistemas embebidos, lógica digital y amplificadores operacionales simétricos.

> 💡 **Características Destacadas:**
> * **Diseño Jerárquico (*Top-Down*):** Estructura modular en Altium que facilita el aislamiento de etapas y la validación eléctrica (ERC/DRC).
> * **PCB Multicapa (4 Capas — $133.95\text{ mm} \times 86.97\text{ mm}$):** Distribuida en `Top Layer 1`, `Gnd`, `Power` y `Bottom Layer`, con múltiples planos de tierra, polígonos de alta corriente y vías de costura (*stitching*) e interconexión térmica.
> * **Integración ECAD-MCAD:** Gabinete a medida ($205.2\text{ mm} \times 187.6\text{ mm} \times 129.96\text{ mm}$) con transformador toroidal, PCB principal, bornas frontales, voltímetro integrado y cubierta personalizada **Jeff Tronics**.
> * **Alta Eficiencia y Protección:** Reguladores Buck síncronos (`SY8205FCC`), inversor (`TPS54360DDAR`), canal ajustable (`LM2596SX-ADJ`), fusible primario, varistor MOV, banco capacitivo de $20,400\text{ }\mu\text{F}$ y filtro EMI tipo Pi.

---

## 📖 Acceso Directo al Manual de Usuario

El equipo cuenta con su guía oficial de operación, seguridad y mantenimiento de 11 páginas, lista para consulta o impresión:

<div align="center">

| Documento | Contenido Principal | Acceso Directo |
| :--- | :--- | :---: |
| 📘 **`Manual_JeffTronics.pdf`** | Seguridad eléctrica, especificaciones de los 5 canales, arquitectura de la PCB de 4 capas, operación paso a paso, ejemplos de carga y tabla de diagnóstico de fallas. | [**⬇️ Abrir Manual (PDF)**](./Documentation/Manual_JeffTronics.pdf) |

</div>

---

## 🖼️ Vistas Rápidas: Diseño PCB y Arquitectura del Sistema

A continuación se muestran vistas compactas de referencia. Haz clic en los enlaces de cada bloque para inspeccionar el detalle técnico, ecuaciones y archivos editables en su respectivo README.

### 🟩 Diseño de PCB de 4 Capas — [Ver detalles y Stackup en `PCB/Trunk/README.md` ➡️](./PCB/Trunk/README.md)

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <a href="./PCB/Trunk/README.md">
        <img src="./Documentation/Diagrams/PCB_2D_Layout.png" alt="Layout 2D PCB 4 Capas" width="95%" />
      </a>
      <br>
      <sub><b>Layout 2D Multicapa</b> — Planos GND, polígonos de corriente y vías</sub>
    </td>
    <td align="center" width="50%">
      <a href="./PCB/Trunk/README.md">
        <img src="./Documentation/Diagrams/PCB_3D_Preview.png" alt="Vista 3D PCB" width="95%" />
      </a>
      <br>
      <sub><b>Render 3D en Altium</b> — Distribución física de etapas DC-DC</sub>
    </td>
  </tr>
</table>
</div>

### 📐 Diagramas de Arquitectura — [Ver análisis térmico y documentación en `Documentation/README.md` ➡️](./Documentation/README.md)

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <a href="./Documentation/README.md">
        <img src="./Documentation/Diagrams/Block_diagram.png" alt="Diagrama de Bloques" width="95%" />
      </a>
      <br>
      <sub><b>Diagrama de Bloques</b> — Flujo desde entrada AC hasta las 5 salidas</sub>
    </td>
    <td align="center" width="50%">
      <a href="./Documentation/README.md">
        <img src="./Documentation/Diagrams/Power_tree.png" alt="Árbol de Potencias" width="95%" />
      </a>
      <br>
      <sub><b>Árbol de Potencias</b> — Distribución de $151.9\text{ W}$, eficiencias y corrientes</sub>
    </td>
  </tr>
</table>
</div>

---

## ⚡ Especificaciones Técnicas por Canal

El sistema parte de un secundario de transformador de **$18\text{ VAC}_{\text{rms}}$**, rectificado a un **Bus DC Principal de $\approx 24\text{ VDC}$**, del cual se derivan los siguientes rieles de potencia:

| ID Canal | Riel de Salida | Tensión Nominal | Corriente Máx. | Potencia Máx. | Regulador Principal | Frecuencia |
| :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| **OUT_01** | 🔴 `+12V0` | $+12.0\text{ V}$ | $5.0\text{ A}$ | $60.0\text{ W}$ | Buck Síncrono (`SY8205FCC`) | $500\text{ kHz}$ |
| **OUT_02** | 🟠 `+5V0` | $+5.0\text{ V}$ | $5.0\text{ A}$ | $25.0\text{ W}$ | Buck Síncrono (`SY8205FCC`) | $500\text{ kHz}$ |
| **OUT_03** | 🟡 `+3V3` | $+3.3\text{ V}$ | $3.0\text{ A}$ | $9.9\text{ W}$ | Buck Síncrono (`SY8205FCC`) | $500\text{ kHz}$ |
| **OUT_04** | 🔵 `-12V0` | $-12.0\text{ V}$ | $1.0\text{ A}$ | $12.0\text{ W}$ | Inversor (`TPS54360DDAR`) | $500\text{ kHz}$ |
| **OUT_05** | 🟢 `Variable`| $1.25\text{ V} – 15.0\text{ V}$| $3.0\text{ A}$ | $45.0\text{ W}$ | Buck Ajustable (`LM2596SX-ADJ`) | $150\text{ kHz}$ |

---

## 🗂️ Inventario y Estructura del Repositorio

Para facilitar la revisión del proyecto, los archivos están organizados en dos ramas principales: **Documentación / Manual** y **Desarrollo de Hardware (Altium)**.

| Ícono | Ruta del Archivo / Directorio | Descripción y Función en el Proyecto |
| :---: | :--- | :--- |
| 📚 | **[`Documentation/`](./Documentation/README.md)** | **Carpeta raíz de ingeniería, manual de usuario, matemáticas y hojas de datos.** |
| 📖 | ↳ [**`Manual_JeffTronics.pdf`**](./Documentation/Manual_JeffTronics.pdf) | **Manual de Usuario Oficial (11 págs.):** Seguridad, operación y diagnóstico. |
| 📊 | ↳ `Power_supply_design.xlsx` | Libro maestro con especificaciones, restricciones de ruteo y lista BOM (66 ítems). |
| 🧮 | ↳ `Capture_the_buck_calculator/`| Análisis de disipación térmica y requerimientos de corriente por convertidor. |
| 📐 | ↳ `Diagrams/` | Diagrama de bloques, Árbol de potencias, vistas 2D/3D de PCB y gabinete CAD. |
| | | |
| 🔌 | **[`PCB/Trunk/`](./PCB/Trunk/README.md)** | **Entorno de desarrollo de hardware en Altium Designer.** |
| 🧠 | ↳ **`Proyect Power Supply.PrjPcb`**| **Archivo Maestro:** Enlaza todos los esquemáticos y la placa PCB de 4 capas. |
| 📄 | ↳ `000_Hierarchical.SchDoc` | Hoja principal (*Top Sheet*) que conecta las sub-hojas mediante el bus de $24\text{ V}$. |
| ⚡ | ↳ `100_AC-DC.SchDoc` | Esquemático: Entrada $18\text{ VAC}$, protecciones, rectificación y Filtro EMI. |
| 🔋 | ↳ `200... / 201... / 202...` | Esquemáticos: Convertidores Buck, Inversores y salida ajustable con instrumentación. |
| 🟩 | ↳ `Main_PCB_V1R0_XXXXXX.PcbDoc` | Layout PCB multicapa de 4 capas (`Top`, `Gnd`, `Power`, `Bottom`) y planos de potencia. |

---

## 👨‍💻 Autor

* **Jefferson Andrés Oviedo Ríos** — *Estudiante de Ingeniería Mecatrónica* (`@JeffTronics1`)