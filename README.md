# diffusers

Noise schedules, prediction-space transforms, timestep and sigma grids, and
denoising steppers for diffusion models.

## Ownership and layering

- **Layer:** reusable generative-model methods (layer 4 of `artificial/NOTE.md`).
- **Depends on:** standard library `math` and `exception`, plus `ndarray.qs`
  and `flow_matching.qs`.
- **Owns:** linear, scaled-linear, squared-cosine, and sigmoid noise schedules;
  noise/sample/velocity prediction conversions; linear, leading, trailing,
  logarithmic, and power-spaced (Karras) step/sigma grids; and DDPM, DDIM,
  Euler, ancestral Euler, Heun, and multistep denoising integrators.

## Build and test

```powershell
& "E:\silver\silverc-rs\target\release\silverc.exe" "E:\silver\artificial\diffusers\diffusers.srp"
& "E:\silver\silverc-rs\target\release\silverc.exe" "E:\silver\artificial\diffusers\diffusers_checks.srp"
```
