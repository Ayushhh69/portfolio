# Ayush Singh portfolio

A portfolio with a scroll-driven 3D blueprint road and arched bridge. Detection boxes appear along the route. The simulation stays beside the experience section on desktop and sits below the intro on smaller screens.

## Run it
Open `index.html` in a browser. Three.js and Google Fonts load from CDNs. A locally captured frame from the route appears when WebGL is unavailable, scripts are off, or reduced motion is enabled.
For a local server: `python3 -m http.server 8000`, then open http://localhost:8000

## Deploy
Upload the folder to Vercel, Netlify or GitHub Pages. No build step.

## Edit
- Text: the HTML sections in `index.html`
- Colours and fonts: `tokens.css`
- Layout: `styles.css`
- 3D route length: `LEN` in the script
- Detection boxes: the `det` array in the script
