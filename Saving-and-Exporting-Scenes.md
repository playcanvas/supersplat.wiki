To save the currently loaded scene, select the `Scene` > `Save` or `Save As` menu items. This will save a `.ply` file to your file system.

SuperSplat can also export to three additional formats via the `Scene` > `Export` sub-menu:

### Compressed Ply (`.compressed.ply`)

A lightweight, compressed format that is far smaller than the equivalent uncompressed .ply file. It quantizes splat data and drops spherical harmonics from the output file. See [this article](https://blog.playcanvas.com/compressing-gaussian-splats/) for more details on the format. It can be loaded by [PlayCanvas](https://playcanvas.com) and BabylonJS.

### Splat File (`.splat`)

Another compressed format, although not as efficient as the compressed ply format.

### HTML Viewer (`.html`)

The HTML Viewer is a quick and easy way to publish your splats and share them with others.

It is essentially the compressed PLY format wrapped in a single-page HTML viewer app. On export, the viewer app will use the currently set background color and field of view of SuperSplat's camera. It will also use the first Camera Pose (set in the Poses panel) as the initial viewpoint for the viewer. Note that the viewer has built-in support for VR - if you view the page on a WebXR-capable device (such as Meta Quest or Apple Vision Pro), you will see a headset button to the bottom right.

#### Customizing the HTML Viewer

The HTML Viewer is built on [PlayCanvas Web Components](https://github.com/playcanvas/web-components). You can edit the default HTML of the viewer to customize it to you liking.

#### Web Hosting for the HTML Viewer

Once exported, you can host the HTML Viewer file somewhere to make it accessible. One easy option is to use GitHub Pages.

1. Create a new repository on [GitHub](https://github.com).
2. Add the exported HTML file.
3. Visit your repository's `Settings` page. Select `Pages` on the left. Ensure `Source` is set to `Deploy from a branch` and set `Branch` to `main` and hit `Save`.
5. It will take a few moments for your viewer to be published. The URL will be in the form:

   `https://<github-username>.github.io/<repository-name>/<html-filename>`.
