# SolidWorks Sheet Metal - Electrical Switch Box

![Render of the final Switch Box assembly](Media/Switch_Box_3D.png)

## Project Overview

This project is a complete design exercise for a common sheet metal component: an electrical switch box enclosure. The design was created entirely within the SolidWorks sheet metal environment, focusing on features that are critical for accurate fabrication.

The model was built to be manufacturable from a single flat piece of material, incorporating proper bend reliefs and corner treatments to ensure a valid flat pattern could be generated.

## Design for Manufacturing (DFM)

A primary goal of this project was to produce a full set of manufacturing deliverables. This repository includes:

-   **3D Model:** The primary SolidWorks Part file (`.SLDPRT`) is located in the `/CAD` folder.
-   **Flat Pattern DXF:** A `.DXF` file of the flat pattern, ready for a CNC laser cutter or punch press, is available in the `/Manufacturing` folder. This file contains the precise geometry for cutting the part from a flat sheet.

![Screenshot of the 2D flat pattern](Media/Flatten_Switch_Box.png)

## Key Sheet Metal Features Used

-   **Base Flange:** The initial feature from which the box was built.
-   **Edge Flanges:** Used to create the four walls of the enclosure.
-   **Miter Flanges:** Applied to create clean, welded corners.
-   **Corner Reliefs:** Added to prevent material tearing and ensure the part could be flattened correctly.
-   **Cut-Extrude:** Used to create the switch and mounting holes.

## Tools Used

-   SolidWorks 2019 (Sheet Metal Environment)