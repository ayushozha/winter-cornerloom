# Cornerloom

Fit one extra tile between four square grids, then export fifteen geometric constructions in Kaggle’s packing format.

[Open Cornerloom](https://winterlabs.srv1165436.hstgr.cloud/cornerloom/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/cornerloom/watch.html) · [Read the project notes](projects/cornerloom/README.md)

[![Cornerloom film poster](projects/cornerloom/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/cornerloom/watch.html)

Built for [Squares in Squares](https://www.kaggle.com/competitions/squares-in-squares/overview). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/cornerloom/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/cornerloom/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py cornerloom
```

To test the hosted app and film playback, run `python test/flows.py cornerloom --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/cornerloom/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/d9cdc9edbf57eab4fa375677bf8e625215526627/projects/cornerloom/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/d9cdc9edbf57eab4fa375677bf8e625215526627/motion/cornerloom) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/cornerloom.mp4). The film’s SHA-256 digest is `e30ec57f4654625c352a99de2a6f39aefb758e17754aa880b51d80a823d79ded`.
