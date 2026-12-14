## Gerbers and drills

1. Go to **File > Plot**.

2. Set **Plot format** to `Gerber` and set **Output directory** to `gerbers/`.

3. Under **Include Layers**, check only:
   * `F.Cu` and `B.Cu`
   * `F.Mask` and `B.Mask`
   * `F.Silkscreen` and `B.Silkscreen`
   * `Edge.Cuts`

4. Under **General Options** and **Gerber Options**, confirm:
   * **Check zone fills before plotting:** Checked
   * **Drill marks:** `None`
   * **Scaling:** `1:1`
   * **Plot mode:** `Filled`
   * **Use extended X2 format:** Checked

5. Click **Plot** and confirm `Errors = 0` and `Warnings = 0`.

6. Click **Generate Drill Files...** in the bottom-right corner:
   * **Drill File Format:** `Excellon`
   * **Drill Origin:** `Absolute`
   * **Drill Units:** `Millimeters`
   * **Zeros Format:** `Decimal format`
   * Click **Generate Drill File**, then close both windows.

7. Open the `gerbers/` folder, select all generated `.gbr` and `.drl` files, and compress them into a single `.zip` archive (do not zip the parent folder).

## JLC PCB setup 

1. Go to [jlcpcb.com](https://jlcpcb.com) and click **Instant Quote**.

2. Click **Add Gerber File** and upload your `.zip` archive.

3. Open **Gerber Viewer** and verify both top and bottom renders:
   * The `100 mm x 100 mm` board outline and mounting holes appear cleanly.
   * The antenna keepout zone at the top edge of `U1` (`ESP32-S3-WROOM-1-N8R8`) has no copper pour underneath it.
   * No silkscreen text overlaps exposed solder pads.

4. Set the manufacturing parameters for `OSHE-Reader-PCB`:
   * **Base Material:** `FR-4`
   * **Layers:** `2` 
   * **Dimensions:** `100 mm x 100 mm` 
   * **PCB Qty:** `5` 
   * **PCB Thickness:** `1.6 mm`
   * **PCB Color:** `Green` 
   * **Surface Finish:** `HASL (with lead)` 
   * **Outer Copper Weight:** `1 oz`
   * **Via Covering:** `Tented` 
   * **Remove Order Number:** `No`
   * **Order Stencil:** `No` 