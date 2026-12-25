# Specification: Floating Flower Garden

Status: FINALIZED

## Goal
Create a standalone static copy of `Argupta99/creative-code-reels/tree/main/floating-flower-garden` customized for Subhajit's girlfriend's photo and deploy it to GitHub Pages under `NotyourRevenn/floating-flower-garden`.

## Functional Requirements
1. **Exact 3D Scene & Animation**:
   - Preserve the exact Three.js scene, settings (`FLOWERS = 3500`, `MEADOW = 2500`, `HEART_SIZE = 5`, `BLINK_SPEED = 3`, `BUTTERFLIES = 70`, `FLOWER_COLOURS`, `RIM_COLOUR`, `SPIRAL_TIME = 7`, `PHOTO_PETALS = 5000`), post-processing (`EffectComposer`, `RenderPass`, `UnrealBloomPass`, `OutputPass`), ground/stars/moon, heart border & meadow blinking fairy-light flowers, butterflies, 7-second camera spiral descent, 3-second rise to the floating wave portrait, and `OrbitControls`.
2. **Embedded Portrait Only**:
   - Bundle the provided photo as `./photo.jpg` and automatically invoke `buildPicture(img)` on load so only her portrait appears as the floating flower petals.
   - Remove the file picker (`📷 Your photo`) and replay button (`🌸 Play again`) from the UI.
3. **Custom Attribution**:
   - Remove the original `#ui` controls and `@arpita_techai` credit/title.
   - Display only `made with love by subhajit` cleanly in the UI.
4. **GitHub Pages Deployment**:
   - Initialize git in `C:\Users\monda\.gemini\antigravity\scratch\floating-flower-garden`, push to a new public repository `NotyourRevenn/floating-flower-garden`, and enable GitHub Pages serving from `main` branch root.

## Verification Plan
- Serve locally and verify in a real headless browser via the `browser` subagent with screenshots showing the heart garden and the floating flower portrait plus the `made with love by subhajit` text, with zero console/page errors.
- Verify `gh` repository creation, git push, GitHub Pages configuration, and live HTTP 200 / browser screenshot of the deployed GitHub Pages URL.
