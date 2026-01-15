# ProPainter (Pinokio script)

This repo contains a minimal Pinokio app script that:
- clones sczhou/ProPainter
- creates a venv
- installs requirements
- provides demo run buttons (object removal + video completion)

## Files
- `pinokio.js` - Pinokio menu
- `install.json` - install script
- `object_removal_demo.json` - runs object removal demo from ProPainter README
- `video_completion_demo.json` - runs video completion demo from ProPainter README

## Notes
- Torch/CUDA combos vary. If you need a specific CUDA wheel, add a Torch install step before installing `requirements.txt`.
