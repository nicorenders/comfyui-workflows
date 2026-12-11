# Workflows

This folder holds the ComfyUI workflow `.json` exports from Nico Renders tutorials.

## Organization

Each tutorial gets its own subfolder, named after the tutorial slug:

```
workflows/
  <tutorial-slug>/
    workflow.json
    README.md        (optional: models, custom nodes, and notes for that workflow)
```

Example:

```
workflows/image-to-video-wan22/workflow.json
```

To use a workflow, download its `workflow.json` and drag & drop it onto the ComfyUI canvas. If ComfyUI reports missing nodes, install them with [ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager).

Workflow exports will be added here as each tutorial is packaged. See the [main README](../README.md) for the list of tutorials.
