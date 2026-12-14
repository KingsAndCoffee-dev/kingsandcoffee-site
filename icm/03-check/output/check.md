Status: pass
- Overflow: none at 375, 768, 1024, 1440 (scrollWidth == clientWidth, no element outside).
- Pin: beats crossfade at 1440x900.
- Reduced motion: JS returns early and all motion CSS sits inside prefers-reduced-motion: no-preference + html.motion.
- Console: no errors.
- Secret scan: clean.
