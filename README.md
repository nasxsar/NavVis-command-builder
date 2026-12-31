# NavVis SiteMaker Argument Builder

A responsive, browser-based utility for generating custom post-processing arguments for NavVis SiteMaker. Configure processing options through a simple interface, validate your selections, and copy the resulting arguments or terminal command without manually writing command-line syntax.

## Features

- All 24 main configurable processing arguments, organized into six categories.
- Search and filter arguments in a single view.
- Live command generation with one-click copying.
- Multiple point cloud output formats.
- Validation of numerical ranges and incompatible settings.
- Support for documented aliases and deprecated force flags.
- Two output modes: **SiteMaker custom arguments** and **terminal command**.
- Responsive desktop and mobile layout.
- Offline operation with no dependencies, installation, backend, or API keys.

## Supported categories

| Category | Configuration options |
| --- | --- |
| Dataset & time | Scan start and stop times |
| Point cloud | Resolution, presets, filtering, laser range, output formats, cloud mode, raw cloud |
| SLAM & anchors | Anchor poses, coordinate transformation, loop closures |
| Cloud coloring | RGB colorization, output type, coloring distance |
| Panoramas & images | Panorama rendering, masks, floor filling, parallel processing, enhancement |
| Advanced | Terminal text colors, force overwrite, aliases and legacy flags |

Terminal mode additionally supports output-directory and input-dataset paths, as well as the help command.

## Getting started

1. Download `index.html` from this repository and open it in a modern web browser.
2. Browse **All arguments** or select a specific category.
3. Configure the processing options you want to override.
4. Copy the generated output.

### SiteMaker mode

1. Select **SiteMaker** in the generated-output panel.
2. Click **Copy arguments**.
3. Open NavVis SiteMaker and navigate to **Settings → Advanced Settings → Custom arguments (advanced)**.
4. Paste the arguments and press Enter.

Example:

```text
--start-time=240 --stop-time=1250 --res=0.01 --cloud-format=e57
```

### Terminal mode

1. Choose **Terminal**.
2. Specify the output base directory and input dataset path(s).
3. Copy the command and run it on a workstation where NavVis SiteMaker post-processing is installed.

Example:

```bash
navvis-postprocessing --res=0.01 --cloud-format=e57 --proc-base-dir=/data/datasets_proc /data/datasets_rec/scan01
```

To check the options supported by your installed version:

```bash
navvis-postprocessing --help
```

## GitHub Pages deployment

The application is a standalone HTML file, so no build process is required.

1. Upload the application to your repository and name it `index.html`.
2. Add this `README.md` alongside it.
3. In the repository settings, open **Pages**.
4. Choose publishing from a branch, select `main` (or your preferred source branch), and use the root folder.
5. Save the settings and open the published URL once deployment completes.

See [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) for details.

## Project structure

```text
navvis-argument-builder/
├── index.html    # Standalone HTML, CSS and JavaScript application
└── README.md     # Project documentation
```

## Documentation and compatibility

The builder is based on the [official NavVis custom arguments documentation](https://knowledge.navvis.com/docs/custom-arguments), referencing post-processing version 6.0.14. Supported options may differ between installed versions and scanning systems.

Only explicitly selected settings are generated. Unset options retain SiteMaker's existing settings. Custom arguments can override conflicting SiteMaker checkbox settings. Review generated commands before running them, particularly force-overwrite options.

This utility generates arguments only; it does not execute post-processing or access scan datasets. Its argument-generation logic has been tested, but live browser layout and actual SiteMaker execution have not been independently verified.

## Disclaimer

This is an independent utility and is not an official NavVis product. NavVis and SiteMaker are referenced for compatibility and identification.
