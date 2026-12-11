# Adding your own project images (no code changes needed for default filenames)

This website now has **optional real-image slots**. You can keep any existing starter drawings that you like. When you put a photo or plot with the filename listed below in its project folder under `assets/projects/`, the site automatically swaps in that image. If you haven't added a file yet, the original illustration or placeholder stays visible.

## Step-by-step: your pterosaur project

1. In the cloned repository, open `assets/projects/pterosaur-glider/`.
2. Export a representative real figure or photo from your pterosaur project.
3. Save it with the name `pterosaur-cover.jpg` in that folder. **Use actual JPEG format** for a `.jpg` file (don't rename a PNG without converting it).
4. For the detail page, save the finalized lift plot as `pterosaur-lift-plot.png` in the same folder. The CAD screenshot is already there as `pterosaur-reference.png`.
5. Preview your local `index.html`, then commit and push the image files to GitHub. The homepage cover should update automatically and the lift plot should show up in the pterosaur project page.
6. Edit the `<figcaption>` text in `projects/pterosaur-glider.html` to describe your actual figures and analysis. Avoid posting unverified or confidential results.

## Built-in filenames

Each folder below is inside `assets/projects/`. You can store CAD files, sketches, and other source material in the matching folder. The website displays files referenced in its HTML.

| Project folder | Homepage cover | Detail page files |
| --- | --- | --- |
| `optimal-gearing/` | `gearing-cover.jpg` | `gearing-results.png`, `gearing-model.png` |
| `pterosaur-glider/` | `pterosaur-cover.jpg` | `pterosaur-reference.png` (included), `pterosaur-lift-plot.png` |
| `robotic-arm/` | `robotic-arm-cover.jpg` | `robotic-arm-cad.jpg`, `robotic-arm-prototype.jpg` |
| `moonranger-interface/` | `moonranger-cover.jpg` | `moonranger-cad.jpg`, `moonranger-sequence.jpg` |
| `wind-farm-analysis/` | `wind-farm-cover.jpg` | `wind-farm-layout.png`, `wind-farm-power-curve.png` |
| `autonomous-mapping/` | `mapping-cover.jpg` | `mapping-grid.png`, `mapping-rrt.png` |

Optional slots keep their existing illustrations or placeholders until you add the matching files.

## Using PNG/WebP instead of JPG

Keep the real file extension and change the matching `data-photo` attribute in the HTML. Example, if your cover file is `pterosaur-cover.png`, edit `index.html`:

```html
<div class="project-art art-glider"
     data-photo="assets/projects/pterosaur-glider/pterosaur-cover.png"
     data-photo-alt="Airfoil simulation from my pterosaur glider project"
     data-photo-fit="contain">
```

Project detail pages are one directory deeper, so their paths start with `../assets/projects/`.

## About image size, fitting, and captions

- Use **JPEG or WebP** for photos and screenshots when appropriate; **PNG** for plots with small labels or lines. SVG is also good for vector diagrams if it is safe and self-contained.
- Aim for around **1200–1800 pixels wide** for cover images, and compress large files so the site loads quickly. You usually don't need multi-megabyte exports.
- `data-photo-fit="contain"` shows the complete plot/CAD image without cropping. `data-photo-fit="cover"` fills the rectangle, which works well for photos but crops the edges.
- Update `data-photo-alt` in the HTML to describe what the **actual** image shows, not what you intended to show.
- Each detail page has a caption in `<figcaption>`. Edit these to state the result, parameters, or design feature your viewers should notice.
- Be mindful of figure permissions, lab unpublished results, and employer restrictions before sharing them publicly.

## How to publish your edits

Since you've already cloned and pushed your GitHub Pages repository:

1. Copy the modified code files from this update into your existing local repository (or make the same edits yourself).
2. Add images to the corresponding project folder.
3. Open GitHub Desktop, verify the list of changed files, enter a commit message such as `Update About and add project figures`, click **Commit to main**, then **Push origin**.
4. Refresh your public site once GitHub Pages finishes deploying. If you still see an older image, hard-refresh or check filename capitalization.

You do **not** need to create a new repository or set up Pages again.
