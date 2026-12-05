# Yarn and Fabric Measurement Suite (Textile Calculator)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shubhamsuryawanshi29/textile/blob/main/textilecal.ipynb)

> Click the **Open in Colab** badge above and press the **Play (▶)** button (or go to `Runtime -> Run all`) to launch the interactive calculator.

### Technical Features

#### 1. Yarn Count & Linear Density Analyzer
This module determines the fineness or thickness of yarn across both indirect and direct numbering systems. It takes exact length and weight measurements in various units (meters, yards, inches, cm, grams, ounces, lbs) and computes:
* **English Count (Ne):** The indirect system standard, showing how many 840-yard hanks weigh one pound.
* **Tex System:** The direct system standard (grams per 1,000 meters).
* **Supplementary Counts:** Automatically derives Metric Nm, Decitex (dtex), and Denier
  
#### 2. Fabric GSM Engine & Structural Categorization
Calculates the exact weight of the fabric in grams per square meter (GSM).
* **Cutter Mode:** Quick computation for standard 100 cm² circular fabric samples.
* **Dimensional Mode:** Computes GSM from custom specimen lengths and widths across metric and imperial scales.
* **Commercial Conversions:** Instantly outputs fabric weight in ounces per square yard (oz/yd²) and linear meters.

#### 3. Woven Geometry & Construction Evaluator
Predicts the theoretical finished weight and structural balance of a woven fabric before it is mounted on the loom.
* **Weave Density Modeling:** Evaluates Ends per Inch (EPI) and Picks per Inch (PPI) against Warp and Weft yarn counts (Ne).
* **Crimp & Take-up Integration:** Factors in warp and weft stretch/crimp percentages to account for fiber consumption during interlacing.
* **Weight Distribution:** Calculates the exact percentage contribution of warp and weft yarns to the total fabric weight.

#### 4. Fabric Cover Factor 
Evaluates the "cover" or compactness of the fabric weave.
* **Individual Layer Density:** Computes distinct Warp Cover Factor ($K_1$) and Weft Cover Factor ($K_2$).
* **Peirce’s Total Cover Factor ($K_c$):** Combines thread density and diameter to determine the overall fabric cover.

#### 5. Dynamic PDF Reporting
Ensures professional workflow management and documentation.
* **Multi-Sample Database:** Allows users to log multiple specimens across sessions to compare different trials.
* **Instant Report Generation:** Compiles logged data into structured, formatted PDF reports using `reportlab`, complete with custom file naming for technical documentation and client sharing.
