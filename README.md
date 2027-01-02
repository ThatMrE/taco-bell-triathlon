# Taco Bell Triathlon

The unofficial site for the Taco Bell Triathlon: a 1.5km ocean swim, 40km bike, and 10km run between six Taco Bells, from Pacifica to Mission Bay in San Francisco. Organized by Elliot Roth.

**Live site:** [https://tacobelltriathlon.com](https://tacobelltriathlon.com)

This event is not affiliated with, endorsed by, or sponsored by Taco Bell Corp.

## Local development

The site is static HTML, CSS, one SVG favicon, and photos in `images/`. There is no install step and no build.

Preview it locally:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

Any other static file server works the same way. Netlify publishes the repository root (`publish = "."` in `netlify.toml`).

## License

[MIT](LICENSE) © 2026 Elliot Roth
