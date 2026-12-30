# Installation

Copy the contents of this folder into your public `fujiharuu/fujiharuu` profile repository, preserving `.github/workflows/snake.yml` and the `assets` folder. Commit and push to the default branch.

To generate the contribution snake, open **Actions → Contribution Snake → Run workflow** once; the SVGs are published in the `output` branch and refreshed daily. The snake image becomes available after the first successful run. No custom secret is needed. The workflow's separate publishing job needs repository contents write permission.

The typing text, badges, visitor counter, stats and activity graph use third-party public image services and depend on their availability. This package is configured for the current username `fujiharuu`.

The selectable main banner is intentionally omitted for now. When you select it, save it as `assets/banner.png` and uncomment the image line at the top of `README.md`.
