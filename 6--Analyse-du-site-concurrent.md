<img width="554" alt="PerfToDoList" src="https://user-images.githubusercontent.com/56991463/80306461-d3341600-87c3-11ea-9105-a311ca4f2762.png">

### Nous avons analysé la performance du site internet todolistme.net avec l'outil d'audit "LIGHTHOUSE" de Chrome qui nous a permis de déceler des problèmes et un moyen pour les résoudre.

Score de performance de notre concurrent: 66

Explications des données reçues:

- First ContentFul Paint : First contentful paint indique le délai à partir duquel le premier texte ou la première image est rendue.
- First Meaningful Paint : First Meaningful Paint mesure quand le contenu principal de la page est visible.
- Speed Index : Speed Index montre à quelle vitesse les contenus de la page sont rendus visibles.
- First CPU Idle : First CPU Idle indique le délai à partir duquel la thread (fil d’exécution) principale est suffisamment disponible pour gérer les entrées.
- Time to Interactive : Interactive indique le délai à partir duquel la page sera pleinement interactive.
- Estimated Input Latency : ce score est une estimation du délai nécessaire à votre application pour répondre à une entrée de l’utilisateur, en millisecondes, durant la période de 5 secondes la plus active (busy) du chargement de la page. Si ce délai est supérieur à 50ms, l’utilisateur peut percevoir des lags (interactions en retard).

Le gros problême pour cette application est son temps de chargement. IL  y a un First meaningful paint and First interactive time  trop grand et Google propose différentes solutions pour résoudre cela:

* We need to serve the images in the next-gen format (in the webp format) for improving the performance of the app
* We need also to enable text compression on server-side (text-based responses should be served with compression (gzip, deflate or brotli) to minimize total network bytes).
* We need to preload key requests using and instead offer the most basic resources for the page to load
* Minify JavaScript (minifying javascript files can reduce payload sizes and script parse time)
* Reduce render-blocking stylesheets (external stylesheets are blocking the first paint of the page; we need to deliver critical css via style tags and defer the non-critical styles)
* Remove unused CSS rules from stylesheets to reduce unnecessary bytes consumed by network activity
* Resize the images in different sizes to serve the right image in the right time to avoid offscreen images