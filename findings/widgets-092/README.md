# Pictures for the widget design check (0.9.2)

The pictures named in Kalzit's `docs/quality/ui/widgets-092.md`: every panel type on a dashboard
with fixed test data, German, light and dark. They are no baselines and no test compares against
them; they live here so Kalzit's history carries only the text of the findings.

- `contact-*.png`: all 23 panel types at the same size (typical data, many long names, a unit
  with thresholds, 4 x 4 cells, the smallest tile, an empty answer, a failed query, phone, 2560 px).
- `W-<nn>-*.png`: the picture of the finding with that id.

Made by `ui/e2e/widgets/widgets.shots.ts` (`npx playwright test -c e2e/widgets.config.ts`) on
Kalzit's branch `ux/kit-all-2` at `465a70c19`, on Linux with Chromium.
