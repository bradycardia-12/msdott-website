# MS-DOTT project page

## 1. Fill in your content
Edit the block marked EDIT THESE near the bottom of `index.html`:
dataset URL, code URL, video link.

Put figures in `assets/` with exactly these names (lowercase, .jpg):

| File | Content |
|---|---|
| vehicle.jpg | Fig. 2, the rig on the Copernicus |
| day_flir_input.jpg, day_hdr_input.jpg | Fig. 3a camera frames |
| day_flir_costmap.jpg, day_hdr_costmap.jpg | Fig. 3a costmaps |
| night_flir_input.jpg, night_hdr_input.jpg, night_thermal_input.jpg | Fig. 3b camera frames |
| night_flir_costmap.jpg, night_hdr_costmap.jpg, night_thermal_costmap.jpg | Fig. 3b costmaps |
| scale_tof_cloud.jpg, scale_mid360_cloud.jpg, scale_hap_cloud.jpg | Fig. 4 point clouds |
| scale_tof_costmap.jpg, scale_mid360_costmap.jpg, scale_hap_costmap.jpg | Fig. 4 costmaps |

When done, set `SHOW_PLACEHOLDERS = false` so nothing unfinished is visible.

Preview locally: double-click `index.html`.

## 2. Host on GitHub Pages (free)
1. Sign in to github.com and create a **public** repository, e.g. `ms-dott`.
   (Name it `<username>.github.io` if you want it at the root of your domain.)
2. Click **Add file > Upload files**. Drag in `index.html`, `README.md` and the
   `assets` folder (the contents of this folder, not the folder itself). Commit.
3. Go to **Settings > Pages**. Under "Build and deployment" choose
   **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. Wait a few minutes. Your page is at `https://<username>.github.io/ms-dott/`.

Or with git, from inside this folder:

    git init -b main
    git add .
    git commit -m "Project page"
    git remote add origin https://github.com/<username>/ms-dott.git
    git push -u origin main

Then do step 3.

## Tips
- Upload the video to YouTube (Unlisted is fine) rather than the repository:
  GitHub limits file size (25 MB in the browser, 100 MB with git).
- Do not put the dataset in the repository. Use a data host such as
  Hugging Face Datasets or Zenodo (check size limits) and link to it.
- File names are case-sensitive once hosted: `Vehicle.JPG` will not load.
