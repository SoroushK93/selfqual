# Simulated animations: laser-peened aluminum coupon

All three animations are computer simulations. None of them shows a measurement or a photograph of a real part.
Each file comes as an MP4 video and a GIF preview.

## Simulated vibration modes (unpeened vs peened)

Files: `simulated_vibration_modes_unpeened_vs_peened.mp4`, `simulated_vibration_modes_unpeened_vs_peened.gif`

This animation shows the first six bending vibration modes of a rectangular aluminum coupon, before and after laser
peening, side by side. The shapes are computed with a plate model (a finite-element model of a thick plate). For the
peened coupon, the model includes the residual stress left by peening and the small change in stiffness that this
stress causes. The two shapes look the same to the eye. A separate map shows their small difference on an enlarged
scale, and a table lists the natural frequencies, which rise by less than 0.1 % after peening. Mode-shape amplitudes are
normalized and greatly exaggerated, and the motion is slowed down.

- Coupon: AA7075-T651 aluminum, 200 × 100 × 20 mm, free-free (unsupported).
- Modes shown: the first 6 out-of-plane modes, 2 s each.
- Unpeened frequencies: 2522.0, 2893.8, 6155.8, 6573.4, 9477.6 and 10198.8 Hz.
- Peened frequencies: 2524.1, 2896.0, 6160.3, 6578.5, 9485.0 and 10205.8 Hz.
- Relative shifts: +6.9 to +8.3 × 10⁻⁴.
- Peening: whole top face, one side only.
- Compressive depth: 1.25 mm (power-law profile).
- Residual stress: −161.5 MPa at 0.5 mm below the peened face.
- Amplitude: normalized to the largest unpeened deflection, then exaggerated (25 mm drawn peak).
- Length: 12 s at 20 frames/s, 1280 × 720.

## Simulated guided-wave propagation in a 20 mm plate

Files: `simulated_guided_wave_propagation.mp4`, `simulated_guided_wave_propagation.gif`

This animation shows a short ultrasonic wave packet travelling along a 20 mm thick aluminum plate. The waves are
computed with a guided-wave model that solves for the wave modes through the plate thickness. Two wave types are
launched separately:

- the flexural (A0) wave, shown by its vertical displacement;
- the extensional (S0) wave, shown by its horizontal displacement.

Each wave appears in a cross-section of the plate and as a trace along the top surface. Because the waves are
dispersive, the wave crests and the packet envelope travel at different speeds, and the flexural packet spreads as it
moves. The plate is treated as laterally unbounded: it has no edges, so there are no reflections. The 200 mm coupon
length is marked for scale only. The plate is unpeened. Displacements are normalized.

- Plate: AA7075-T651 aluminum, 20 mm thick, laterally unbounded.
- Material constants: E = 71.7 GPa, ν = 0.33, ρ = 2800 kg/m³.
- Excitation: 5-cycle Hann-windowed tone burst at 40 kHz, launched at x = 0, one wave mode at a time.
- Frequency content: 4–68 kHz, below the first higher-order mode.
- A0 at 40 kHz: phase velocity 2178 m/s, group velocity 3075 m/s, wavelength 54 mm.
- S0 at 40 kHz: phase velocity 5309 m/s, group velocity 5197 m/s, wavelength 133 mm.
- Window shown: 0–1400 mm along the plate, 0–330 µs.
- Length: 12 s at 20 frames/s, 1280 × 720.

## Simulated residual stress through the thickness after laser peening

Files: `simulated_residual_stress_through_thickness.mp4`, `simulated_residual_stress_through_thickness.gif`

This animation shows the residual stress that laser peening of one face leaves through the thickness of a 20 mm
aluminum coupon. It is computed with an eigenstrain model: an assumed peening strain near the surface, combined with
the exact stress balance of a free plate. Seven candidate depth profiles are shown one after another. Each profile
produces the same stress of −161.5 MPa at 0.5 mm depth. The profiles differ in how deep the compression reaches,
between 1.25 and 2.5 mm. For each profile the stress field is drawn from the peened face downwards, then held. The
panels show:

- a colored cross-section;
- the near-surface stress;
- the whole-thickness stress, where a small balancing tension below the compressed layer is visible;
- the assumed peening strain.

The stress shown is the value far from the coupon edges.

- Coupon: AA7075-T651 aluminum, 20 mm thick, peened on one face (the whole face), free plate.
- Profiles: power-law with compressive depth 1.25, 1.5, 2.0 and 2.5 mm; exponential with 1.5, 2.0 and 2.5 mm.
- Stress at 0.5 mm depth: −161.5 MPa for every profile. The range from measured profiles is −227 to −96 MPa.
- Surface stress: −218 to −386 MPa.
- Peak tension below the compressed layer: 40 to 61 MPa.
- Surface peening strain: 2.9 to 4.2 × 10⁻³.
- Length: 13.3 s at 20 frames/s, 1280 × 720.
