# nanoBragg: X-Ray Diffraction Simulation Software

## Overview
nanoBragg is a specialized scientific software program designed for calculating absolute X-ray scattering from molecules and small crystals, generating high-precision diffraction images that represent photon intensities on detectors.

## Primary Purpose
- Simulate X-ray diffraction patterns with absolute-scale accuracy
- Generate realistic detector images for crystallographic analysis
- Model diffraction from nanocrystals and molecular structures

## Key Scientific Applications

### Crystallography Simulations
Generate diffraction patterns for molecular structures

### Small-Angle X-ray Scattering (SAXS)
Model scattering patterns from small particles

### Experimental Design
Explore different experimental conditions before actual experiments

### Method Development
Test and validate crystallographic analysis techniques

## Core Computational Features

- **Structure Factor Calculations**: Computes scattering based on molecular structure inputs
- **Detector Modeling**: Simulates realistic detector geometry and response
- **Noise Modeling**: Adds realistic photon noise to simulated images
- **Parameter Control**: Beam fluence, crystal orientation, wavelength variations
- **Tricubic Interpolation**: High-precision intensity calculations
- **Multiple Output Formats**: Supports SMV, PGM, and other standard formats

## Importance for Crystallography

nanoBragg enables researchers to:
- **Validate Experimental Results**: Compare simulated vs. actual diffraction patterns
- **Optimize Experiments**: Test conditions computationally before expensive beamtime
- **Develop New Methods**: Create synthetic datasets for algorithm development
- **Educational Tool**: Train researchers on diffraction physics and data interpretation

## Technical Specifications
- **Cross-Platform**: Linux, OSX, Windows compatibility
- **Flexible Input**: Works with various structure factor formats
- **Scalable**: Handles single crystals to nanocrystal ensembles
- **Research-Grade**: Absolute-scale calculations for quantitative analysis

## Migration Context

### Original C Implementation
- Optimized for forward simulation only
- No gradient computation capabilities
- Uses discrete operations (array indexing, rounding)
- Contains physics functions with singularities

### PyTorch Migration Goals
- Enable inverse modeling through automatic differentiation
- Maintain scientific accuracy while ensuring differentiability
- Replace discrete operations with continuous approximations
- Handle mathematical singularities explicitly

### Key Challenges Encountered
1. **sincg function singularities** - Required L'Hôpital's rule implementation
2. **HKL indexing** - Replaced discrete lookups with tricubic interpolation
3. **Complex rotations** - Ensured gradient flow through 3D transformations
4. **Numerical stability** - Balanced accuracy with differentiability

## Resources
- Official site: https://bl831.als.lbl.gov/~jamesh/nanoBragg/
- Used at Advanced Light Source (ALS) beamline BL8.3.1
- Part of the DIALS/cctbx crystallography software ecosystem