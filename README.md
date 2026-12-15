# rocket-pcblib

KiCad symbols, footprints and STEP models for CHIPS Alliance hardware projects.

Place this repository in your project's `library/` directory.
Register the required symbol and footprint libraries in KiCad's project library tables.

The updated Si570 land pattern follows Table 18. Check clearances before updating existing boards.

[Editable model generators](https://github.com/vowstar/rocket-pcblib-generators) are maintained separately.
The [source index](LICENSES/README.md#project-generated-models) links to fixed generator revisions.

Contributions follow the applicable [KiCad Library Conventions](https://klc.kicad.org/).
Use the pull request checklist and retain source and license information.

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
