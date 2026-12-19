# Controlled Metformin Release from Polyacrylamide Hydrogel

**Multiphysics modeling | COMSOL Multiphysics | Finite element analysis**

An academic project from the Kinetics and Reactor Design course, investigating the conditions for zero-order metformin release from a polyacrylamide hydrogel matrix. The model explores how drug diffusion and structural deformation interact during controlled release.

## Model and methods

| Component | Modeling approach |
| --- | --- |
| Drug transport | Transport of Diluted Species in Porous Media; concentration gradients and mass flux |
| Structural response | Solid Mechanics; linear elastic material properties |
| Coupled behavior | Hydrogel deformation and drug diffusion |
| Time integration | Time-dependent solver with backward differentiation formula (BDF) |
| Material inputs | Porosity, density, Young's modulus and Poisson's ratio |

## Repository contents

| File | Purpose |
| --- | --- |
| [Primary COMSOL model](Zero-order%20Release%20of%20Metformin%20in%20Polyacrylamide%20Hydrogel.mph) | Original multiphysics model file. |
| [Part 2 COMSOL model](Zero-order%20Release%20of%20Metformin%20in%20Polyacrylamide%20Hydrogel%20-%20part2.mph) | Companion model file from the same project. |

## How to explore the models

1. Open a downloaded MPH file in a compatible COMSOL Multiphysics installation with access to the relevant physics interfaces.
2. Inspect geometry, materials, transport and solid-mechanics settings, coupling, mesh and boundary conditions.
3. Inspect or solve the time-dependent study and examine concentration, flux and deformation fields.
4. Evaluate cumulative release versus time and whether the release rate is approximately constant over the interval of interest.

## Scope and limitations

The zero-order release profile is a modeling objective; the repository does not establish clinical efficacy, safety or experimental validation. Results depend on the material parameters, boundary conditions and model assumptions. The models have not been independently re-run for this documentation update.

**Tools:** COMSOL Multiphysics · FEM · Drug Delivery · Mass Transfer · Porous Media · Solid Mechanics
