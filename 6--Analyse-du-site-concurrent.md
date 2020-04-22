<img width="738" alt="Diagnostic concurrent TODOLISTME" src="https://user-images.githubusercontent.com/56991463/75473573-b5019380-5995-11ea-86de-4c04b3e01d89.png">

### Nous avons analysé la performance du site internet todolistme.net avec l'outil de développement de Chrome qui nous a permis de déceler des problèmes et un moyen pour les résoudre :

* Le gros problême pour cette application est son temps de chargement. it has a First meaningful paint and First interactive time too high and there are different opportunities shown by Google to fix it:
* We need to serve the images in the next-gen format (in the webp format) for improving the performance of the app
* We need also to enable text compression on server-side (text-based responses should be served with compression (gzip, deflate or brotli) to minimize total network bytes).
* We need to preload key requests using and instead offer the most basic resources for the page to load
* Minify JavaScript (minifying javascript files can reduce payload sizes and script parse time)
* Reduce render-blocking stylesheets (external stylesheets are blocking the first paint of the page; we need to deliver critical css via style tags and defer the non-critical styles)
* Remove unused CSS rules from stylesheets to reduce unnecessary bytes consumed by network activity
* Resize the images in different sizes to serve the right image in the right time to avoid offscreen images