# Falcon Follow-up: demo waiting page

A small static page that keeps visitors company while the free online demo of Falcon Follow-up wakes up.

The demo runs on a free server that sleeps when nobody uses it, and the first visit after a quiet spell can take about a minute. This page shows an animated 3D Christmas tree and checks every few seconds whether the demo is awake. As soon as it is, the page opens the demo by itself, after showing the tree for at least 7 seconds.

- **Demo:** https://falcon-follow-up-demo.onrender.com/coach (made-up data only, no live AI)
- **What is here:** only this page (`index.html`). No app code and no data.

## How the check works

The page does not use `fetch`, because the server's wake-up screen also answers with a page. Instead it loads one small file from the demo with a `<script>` tag: the app's 343-byte audio worklet, which only defines a class and calls `registerProcessor('falcon-tap')`. The page catches that call with a stand-in, so the demo counts as awake only when the real file arrives. The wake-up screen is HTML, so it never counts.

Opened from `127.0.0.1` or `localhost`, the page checks a demo running on `http://127.0.0.1:8010` instead, for testing.

## Hosting

GitHub Pages, from the `main` branch, root folder. Nothing to build.

## Licence

MIT. See [LICENSE](LICENSE).
