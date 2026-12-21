# rocket-pcblib

KiCad symbols, footprints and STEP models for CHIPS Alliance hardware projects.

Place this repository in your project's `library/` directory.
Register the required symbol and footprint libraries in KiCad's project library tables.

The updated Si570 land pattern follows Table 18. Check clearances before updating existing boards.

[Editable model generators](https://github.com/vowstar/rocket-pcblib-generators) are maintained separately.
The [source index](LICENSES/README.md#project-generated-models) links to fixed generator revisions.

Contributions follow the applicable [KiCad Library Conventions](https://klc.kicad.org/).
Use the pull request checklist and retain source and license information.

## Assembly notes

- Pair the HC-SFP-01L cage with the HC-SFP-20P connector. With both footprints
  unrotated relative to their own models, rotate the cage 90 degrees and place
  the receptacle centre 7.12 mm right and 30.90 mm above cage pad 1 in the
  PCB editor. The cage encloses the receptacle, so their courtyards overlap.
- The HC-SFP-01L and LAILAN IDC through-hole footprints use pad 1 as the origin.
  Check the anchor and pad shapes when replacing a different land pattern.
- FG-ST-C-16PCL-4.58 only has USB 2.0 contacts. The skipped numbers correspond
  to absent SuperSpeed contacts. Stacked pin numbers use smaller text.
- MCP4728 VOUTA through VOUTD are analog signal outputs. The MCP4728 and
  TPS7A90 symbols use smaller text on selected pins for clearance.
- The HC-SFP-20P, U.FL and Realtek QFN footprints retain rectangular lands.
  The DSG0008A exposed pad uses two separate solder paste apertures.

## Assembly notes

- Pair the HC-SFP-01L cage with the HC-SFP-20P connector. With both footprints
  unrotated relative to their own models, rotate the cage 90 degrees and place
  the receptacle centre 7.12 mm right and 30.90 mm above cage pad 1 in the
  PCB editor. The cage encloses the receptacle, so their courtyards overlap.
- The HC-SFP-01L and LAILAN IDC through-hole footprints use pad 1 as the origin.
  Check the anchor and pad shapes when replacing a different land pattern.
- FG-ST-C-16PCL-4.58 only has USB 2.0 contacts. The skipped numbers correspond
  to absent SuperSpeed contacts. Stacked pin numbers use smaller text.
- MCP4728 VOUTA through VOUTD are analog signal outputs. The MCP4728 and
  TPS7A90 symbols use smaller text on selected pins for clearance.
- The HC-SFP-20P, U.FL and Realtek QFN footprints retain rectangular lands.
  The DSG0008A exposed pad uses two separate solder paste apertures.

## ALPS side-push switches

Use SKRTLAE010 with a two-pin normally open switch symbol. Pad 1 is the
center contact. Pad 2 joins both outer contacts and the mounting tabs.
Connect pad 2 to ground when the shield must be grounded. The 0.90 mm
unplated holes are 4.25 mm apart and 0.15 mm towards the actuator from
the pad center. Check the shorter lands against the assembly process.

SKRTLBE010 has no guide tabs and uses manufacturer pin numbering.
Check the symbol, anchor and drill pattern when switching variants.

## 3D model paths

This project makes one exception to the path prefix in [KLC F9.3](https://klc.kicad.org/footprint/f9/f9.3/).
Footprints must reference models shipped in rocket-pcblib through
`${KIPRJMOD}/library/<category>.3dshapes/<model>.step`.
This keeps the model and footprint at the same Git revision without a global installation.
Verify that each referenced file is tracked with the exact path and case.

Models supplied by KiCad use `${KICAD10_3DMODEL_DIR}/` and require the KiCad 10 3D libraries.
All other F9.3 checks still apply. For a KLC check, verify the repository files first,
then substitute the standard prefix for the project prefix in a temporary copy only.

## Licensing

Original project assets use [Apache-2.0](LICENSE).
Third-party assets retain their own licenses.
See [LICENSES](LICENSES/README.md) for third-party attribution and license texts.
