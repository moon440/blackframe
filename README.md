<div align="center">

# Blackframe

### Turn audio into pure-black video — privately, right in your browser.

Batch-friendly audio-to-video conversion, with no uploads, account, or watermark.

</div>

---

## About

Blackframe is a browser-based audio-to-video project. Its planned workflow converts one or more audio files (or a folder) into videos with a solid black picture, then lets you download the results, including as a ZIP.

The app's HTML entry point describes local, on-device processing. The conversion implementation is not included in this repository yet, so the features above are the project goal rather than a verified working release.

## Project status

This repository currently contains the HTML shell, but not the referenced `src/main.tsx`, package manifest, or build configuration. As a result, the application cannot yet be installed, run, or deployed to GitHub Pages from this repository alone. Add the application source and build setup before publishing a working site.

## Development

Once the application source and package manifest are added, use the commands documented by that setup. There are no runnable development or build commands in the repository at this time.

## Privacy

The project is intended to process media locally in the browser. Review the completed implementation before relying on that privacy claim; this repository does not yet include the conversion code needed to verify it.

## License

Blackframe is offered under the [GNU Affero General Public License v3.0 or later](LICENSE) (AGPL-3.0-or-later).
