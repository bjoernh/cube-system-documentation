# LED Cube 2.0 Handbook

The practical guide to **LED Cube 2.0** — the software that drives the LED cube: a
384×64 display wrapped around six faces, plus gamepads, sensors and audio. It covers
installing and operating the cube, and writing apps with the four SDKs
([libcube](https://github.com/bjoernh/libcube) (C++),
[cubekit](https://github.com/bjoernh/cubekit) (Rust),
[ledcube-py](https://github.com/bjoernh/ledcube-py) (Python) and cubego (Go)).

**Read it online:** https://bjoernh.github.io/cube-system-documentation/

## Building locally

The book is written with [mdBook](https://rust-lang.github.io/mdBook/) and uses
Mermaid diagrams:

```sh
cargo install mdbook mdbook-mermaid     # or: cargo binstall mdbook mdbook-mermaid
mdbook serve --open                      # live preview on http://localhost:3000
mdbook build                             # static site → book/
```

## Layout

- `src/` — the chapters (`src/SUMMARY.md` is the table of contents).
- `src/reference/` — the original design specifications, reproduced as written
  (only links to non-public trackers and private host names were cleaned up).
  Improve the prose chapters, not the specs.

## Contributing

Corrections are welcome — use the "Suggest an edit" button on any page, or open an
issue or pull request. Where a chapter and the code disagree, the code wins: please
say which version you checked against.

## License

MIT — see [LICENSE](LICENSE).
