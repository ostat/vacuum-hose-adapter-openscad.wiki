Funnels can be generated using the **hose connector modules**. The **funnels.scad** was added to make this simpler to work with, but its just an abstraction on the **hose connector modules**.

# Customizer settings
## Funnel
Property | Description
-|-
**OpeningDiameter** | funnel opening diameter
**HangingHoleDiameter** | Size of the hole for hanging
**FunnelLength** | Length of the main funnel section. Default is the difference of opening and tip, to five 45deg walls for easy printing.
**WallThickness** | Thickness of the funnel walls

## Funnel advanced
Property | Description
-|-
**SpoutAngle** | Angle of the spout
**TransitionStyle** | Where should the angle be applied
**SpoutXOffset** | Offset the spout in the x direction
**SpoutYOffset** | Offset the spout in the y direction

## Spout
Property | Description
-|-
**SpoutTipDiameter** | Internal Diameter of the spout tip
**SpoutTipLength** | Length of the spout tip. Default is related to funnel length
**SpoutTipWallThickness** | Wall thickness of the spout tip

## Spout advanced
Property | Description
-|-
**SpoutLength** | Pre tip length of the spout
**SpoutDiameter** | Pre tip internal diameter of the spout.

# Samples
There three sample settings in the Customizer.

## 40mm to 5 mm funnel
A standard funnel, 40mm opening, 5mm spout<BR>
![image](https://user-images.githubusercontent.com/2128234/228824461-2307f7a5-746b-4428-bd28-89ec22ac16aa.png)

## 40mm to 5 mm offset funnel
Funnel with an offset spout, 40mm opening, 5mm spout<BR>
![image](https://user-images.githubusercontent.com/2128234/228824673-710994d2-73ce-4a35-bbc2-3a5b789bb5d4.png)

## 40mm to 5 mm angled offset funnel
Funnel with an angled offset spout, 40mm opening, 5mm spout<BR>
![image](https://user-images.githubusercontent.com/2128234/228824898-56da26dc-d3b9-4616-8ea4-7ba7f497e156.png)
