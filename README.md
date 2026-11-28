# A Little Something for You

A simple, mobile-friendly lily animation website. The animation starts automatically, plays muted, and loops slowly.

## Run locally

From this folder, start Python's built-in static web server:

```powershell
python -m http.server 5500
```

Open [http://localhost:5500](http://localhost:5500) in your browser. The website and its video must stay together in this folder.

## Publish with GitHub Pages

1. Push this folder to a GitHub repository.
2. Open the repository's **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the branch you pushed and the `/ (root)` folder, then save.
5. After GitHub Pages finishes deploying, open the URL shown in the Pages settings.

The page uses `index.html`, `lily_3d_botanical_animation.mp4`, and `preview_6.4s.png`. Keep all three at the repository root.

## Animation speed

The website's playback speed is set in `index.html` (`slowPlaybackRate`). Set it lower for slower playback or closer to `1` for normal speed.
