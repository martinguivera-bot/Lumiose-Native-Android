# Plan: Vulkan/Mali optimizations + FSR + 30FPS/FG + CI build

## Context
Lumiose Native uses NVN->Vulkan translation under `dm/gfx/nvn/`, with overlay shaders under `dm/gfx/nvn/overlay/` (FSR 1.0, SGSR, frame-gen, mali_white). Build via `scripts/build_apk_pc.sh`. Target: Samsung Galaxy S21 FE (Exynos 2100, Mali-G78, 8GB). Valhall Native clone was requested but git clone is not permitted in this environment; analysis below is based on the local tree only.

## Phase 1 - Vulkan texture/render fixes for Mali (avoid stalls, reduce RAM)
Files to modify:
- `dm/gfx/nvn/nvn_tex.c` / `nvn_tex.h`
- `dm/gfx/tex/nvn_fmt_vk.c`, `dm/gfx/tex/tex_cache.c`, `dm/gfx/tex/tex_prefill.c`
- `dm/gfx/nvn/hle_nvn.c`
- `dm/gfx/nvn/vk_dispatch.h`, `dm/gfx/nvn/vk_crumbs.h`
- `dm/gfx/nvn/mali_white_vk.inc`, `dm/gfx/nvn/overlay/mali_white.comp`, `dm/gfx/nvn/overlay/mali_white_spv.h`
Validation: build with `scripts/build_apk_pc.sh`; run on S21 FE; no GPU hangs; lower peak RSS.

## Phase 2 - FSR 1.0 spatial upscaling (render 50-60% -> 1080p)
Files:
- `dm/gfx/nvn/overlay/fsr_spv.h`, `scale.frag`, `scale.vert` (and .spv)
- `dm/gfx/nvn/overlay/ovl.frag`, `ovl.vert`, `blit.vert`
- `dm/gfx/nvn/overlay/build_spv.sh`, `build_comp_spv.sh`
- `dm/gfx/nvn/nvn_lsfg.h` / `hle_nvn.c` - insert upscale pass before present
Validation: internal 0.5-0.6x; output 1080p; reduced GPU load.

## Phase 3 - 30 FPS cap + frame pacing + optional frame generation
Files:
- `dm/gfx/nvn/nvn_lsfg.h`
- `dm/gfx/nvn/overlay/fg_gen.frag`, `fg_cut.comp`, `fg_cutsel.comp`, `fg_luma.frag`, `fgcut_spv.h`, `steady_spv.h`
- `dm/gfx/nvn/overlay/zcopy*.frag`, `zcopy.vert`, `ovl_spv.h`
- VkSwapchainKHR handling in `hle_nvn.c` / `vk_dispatch.h`
Validation: strict 30 FPS base, stable frame times; optional FG toggle ~60 FPS visual.

## Phase 4 - GitHub Actions cloud build
Files:
- `.github/workflows/build.yml` (new) - run `scripts/build_apk_pc.sh` on ubuntu-latest, upload APK artifact
- reuse `scripts/build_apk_pc.sh`
Validation: workflow green; APK artifact produced.

## Notes
- No source edits performed in this planning step.
- Valhall Native not cloned due to environment permission; porting must be done by diffing manually once clone is available.
