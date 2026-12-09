# skaygin.github.io

Source of <https://skaygin.github.io>, a short list of my open source projects.
Built with [Hugo](https://gohugo.io/) and published to GitHub Pages by the
workflow in `.github/workflows/deploy.yml` on every push to `main`.

## Projects

- [min-shell](https://github.com/skaygin/min-shell) ([docs](https://skaygin.github.io/min-shell/)):
  MinShell, a small footprint command shell library for Arduino compatible
  boards (AVR and ESP32).

## Add a project

Add an entry to `data/projects.yaml`. The fields are described at the top of that file.

## Preview locally

```sh
docker compose up
```

Then open <http://localhost:1313/>. The Hugo version is pinned in
`docker-compose.yml` and in the workflow; change both together.
