# Enhanced Local Damage Model with Bilinear Damage Evolution

An Abaqus/Explicit VUMAT subroutine for simulating quasi-brittle fracture under multiaxial loading. The model combines a modified Hsieh–Ting–Chen (HTC) equivalent strain with an enhanced local damage framework and a bilinear damage evolution law.

## Repository contents

| File | Description |
|---|---|
| `Help_Guide_VUMAT_LocalModel_HTC_Bilinear` | User guide for the subroutine |
| `FER_Bilinear.rar` | VUMAT subroutine (password-protected) |
| `AnchorPull_Out.inp` | Input file: anchor pull-out test |
| `Biaxial_RingTest_3D.inp` | Input file: 3D biaxial ring test |
| `RcBeam_S0.rar` | Input files: reinforced concrete beam, S0 |
| `RcBeam_S6.rar` | Input files: reinforced concrete beam, S6 |

## Requirements

- Abaqus/Explicit
- A Fortran compiler compatible with, and linked to, your Abaqus version

## Getting started

1. Request the archive password (see below) and extract the subroutine.
2. Read the help guide for the material parameters and model setup.
3. Place the subroutine and an example input file in the same folder.
4. Run the job from the Abaqus command line, for example:

   ```bash
   abaqus job=AnchorPull_Out user=<subroutine_file> interactive
   ```

## Requesting access

To obtain the password, email [rimen.jamatia@iitjammu.ac.in](mailto:rimen.jamatia@iitjammu.ac.in) with your:

- Name
- Affiliation
- Research topic

## Contact

For questions about the model or its implementation, write to the same address.
