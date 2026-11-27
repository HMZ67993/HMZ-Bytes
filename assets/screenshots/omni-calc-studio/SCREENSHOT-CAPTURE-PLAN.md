# OmniCalc Studio 3.0.0 — Screenshot Capture Plan

The product gallery on the HMZ-Bytes website automatically looks for these five real application screenshots in this folder:

- `01-main.webp`
- `02-workspace.webp`
- `03-feature-1.webp`
- `04-feature-2.webp`
- `05-settings.webp`

## Capture requirements

Capture the actual OmniCalc Studio 3.0.0 application running on Windows 10/11. Do not recreate the interface, paste fake results into it, or use generic stock imagery as a substitute for product screenshots.

Use a consistent application window size (ideally 1600×900 or 1920×1080), keep labels and graph axes readable, close unrelated windows, and use clean example data with no personal information. Save lossless PNG originals, then export optimized WebP copies with the exact filenames above.

## Recommended gallery sequence

1. **01-main.webp — The main workspace**  
   Show the full application layout, navigation/sidebar, and the main landing or dashboard area. Keep the app name and key navigation visible.

2. **02-workspace.webp — Specialist calculators**  
   Show a real specialist calculator with sample inputs and its calculated result. Prefer a screen that communicates the breadth and clarity of the calculator interface.

3. **03-feature-1.webp — Function graphing**  
   Show a function, its plotted graph, and readable axis labels, tick marks, legend, and result controls. Avoid tiny chart text.

4. **04-feature-2.webp — A scientific lab**  
   Show one advanced workspace such as Numerical ODE, Fourier, Linear Algebra, Statistics, Complex Numbers, or PDE. Include both the working inputs and meaningful output.

5. **05-settings.webp — Bilingual experience**  
   Show the genuine Arabic RTL interface, ideally with the light theme. This demonstrates language and appearance flexibility without needing promotional overlays.

## Publishing checklist

- Confirm every capture comes from the final 3.0.0 build.
- Use the same window dimensions and a consistent theme where practical.
- Remove personal names, file paths, license keys, email addresses, and other private data.
- Verify the five WebP files open correctly before committing them.
- Use the first screenshot as the primary product image only if it remains legible at thumbnail size.

The five filenames are already wired into `assets/js/site.js`; adding the actual files to this directory will make them appear in the product gallery.
