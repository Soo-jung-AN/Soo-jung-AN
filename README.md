# Soojung An

I am a computational geophysicist with a Ph.D. from Kangwon National University. I study how rocks deform and how fluids move through fractures and pores. Much of my work starts with the motion of individual grains. I use those displacements to map strain, reconstruct fault geometry, and ask which structures a seismic survey might detect.

## From a deforming wedge to a seismic reflection

![Three-dimensional DEM particle model of the Nankai wedge, colored by marker bed](nankai-particles-3d.gif)

Color follows the marker beds as the wedge shortens. The initially layered particle assembly folds and thickens near the landward end.

![Three-dimensional IG-FEM Hencky shear strain in the shortening Nankai wedge](nankai-igfem-shear-3d.gif)

For the same model stages, IG-FEM maps particle displacements to the Hencky shear strain component <i>h</i><sub>xz</sub>. The strain field shows where shear concentrates as the layers deform. Compare the views at the same shortening shown above each frame.

![Synthetic reflections in a model of the Nankai accretionary wedge](nankai-reflections.gif)

This animation shows synthetic reflections from a discrete element model of the Nankai accretionary wedge (run 25c). I use the modeled deformation to estimate seismic properties and examine which structures remain visible in the reflection image. A question I am pursuing is how grain fragmentation changes the seismic expression of a fault zone.

## How Mercury’s crust accommodates contraction

![Three-dimensional view of distortion in the Victoria model at 52°N on Mercury](mercury-victoria-3d.gif)

As Mercury cools, its crust must accommodate shortening. This three-dimensional view of the Victoria model at 52°N follows shortening in the shallow particle layer and the underlying continuum. Color shows where distortion concentrates as shortening progresses. I am interested in where shortening localizes at depth and how the resulting fault is expressed at the surface.

## Fluid injection and phase change

![Injected CO₂ advancing through the nozzle and pore network](co2-injection.gif)

These two sections follow the same injection into a water-wet pore network initially at 5 MPa. The longitudinal section follows the nozzle axis direction. The transverse section cuts across the jet 5 µm beyond the nozzle exit. Color tracks the volume fraction of injected CO₂ using the model’s origin tracer.

![CO₂ bubbles beneath water-wet and CO₂-wet walls, viewed from below](co2-wettability-3d.gif)

At 3 MPa and 353.15 K, a CO₂ bubble stays compact beneath the water-wet wall and spreads along the CO₂-wet wall. The animation follows the same 100,000 model steps in both captive-bubble simulations. The teal surface marks a CO₂ volume fraction of 0.5. My current three-dimensional CO₂–water models follow pressure and temperature as fluid leaves the nozzle and enters a pore network. I examine how reservoir pressure and mineral wettability influence the phase state of the injected CO₂.

## Fault mechanics and strain analysis

I developed a particle-wise finite element method to map strain from particle displacements. In extensional basin models, weaker crust favored low-angle listric faults, while stronger crust favored high-angle planar faults. I also study how fragmentation reduces grain size during shear.

[Particle-wise strain analysis (2023)](https://doi.org/10.1029/2023EA002984) · [Crustal strength and fault architecture (2026)](https://doi.org/10.1038/s43247-026-03411-4) · [3D strain example](https://github.com/Soo-jung-AN/3D_IG-FEM) · [Contact-based seismic velocities](https://github.com/Soo-jung-AN/HM_DEM)

### Fault geometry in extensional basins

![Shear strain across three extensional basin models at successive stages of extension](cee-fig2.png)

**Figure 2.** Follow each model across successive stages of extension. The red and blue bands mark shear in opposite senses and trace how normal faults develop in weak (M1), intermediate (M3), and strong (M5) crust.

![Global distribution of basins dominated by listric or planar faults and the associated strength model](cee-fig6.png)

**Figure 6.** The global compilation puts the model results in geological context. Blue polygons mark basins dominated by listric faults and red polygons mark those dominated by planar faults. The accompanying diagrams relate fault geometry to crustal strength. [Figures 2 and 6, Communications Earth & Environment (2026)](https://doi.org/10.1038/s43247-026-03411-4)

### Testing strain estimates against an analytical solution

![Five strain quantities in the deformed configuration, comparing the analytical solution, FDM and IG-FEM](ess-fig3.png)

**Figure 3.** Read down each column to compare the analytical solution (top), the finite difference method (middle), and IG-FEM (bottom) for the same strain quantity. The reported relative root mean square errors quantify how closely each numerical method reproduces the analytical field. [Figure 3, Earth and Space Science (2023)](https://doi.org/10.1029/2023EA002984)

## Grain fragmentation in fault gouge

![Oblique view of fractured grains in the direct-shear gouge model](fault-gouge-fragmentation.gif)

In this PolyDEM direct-shear model, 135 parent grains are represented by 16,867 bonded subgrains. The sequence runs from the initial packing to 3.50 mm shear displacement, ending at a normal stress of 39.9 MPa. Color records the fraction of each subgrain’s initial bonds that have broken. The view repeats the periodic cell three times along the shear direction and exaggerates the thickness of the single extruded layer by a factor of 12.5.

## Fractures feeding the plumes of Enceladus

How much water vapor can pass through an ice fracture and escape to feed a plume? I am designing a comparison of smooth and rough fracture walls under matched flow and thermal conditions. I want to test where ice accumulates along the walls and how much vapor reaches the outlet.

[ORCID](https://orcid.org/0000-0003-1888-5241)


