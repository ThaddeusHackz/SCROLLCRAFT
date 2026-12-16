![ScrollCraft](wave.svg)

# ScrollCraft · Scroll-driven storytelling

Build a page where scrolling controls a scene. Start with an HTML template, separate the layers in CSS, then tune the JavaScript motion until it works in both directions.

[Start here](START-HERE.txt) · [Source guide](SOURCE-README.md) · [Agent skill](SKILL.md) · [Changelog](CHANGELOG.md) · [MIT](LICENSE)

## Make one transition feel right

| Step | Open | Change one thing |
|---|---|---|
| 1 · Structure | [Template](template.html) | Choose a subject and a background. |
| 2 · Depth | [CSS](scrollcraft.css) and [hero depth](hero-depth.md) | Adjust how far each layer travels. |
| 3 · Timing | [Runtime](scrollcraft.js) and [motion notes](feel.md) | Tune the point where the subject settles. |
| 4 · Verify | [Device notes](devices.md) and [checklist](verify.md) | Compare touch, trackpad and wheel input. |

## The halfway test

Scroll halfway, stop, reverse and resize the viewport. The subject should stay aligned with the text. Then enable reduced motion and check that the page still tells the same story without relying on movement.

If a layer jumps, report the browser, viewport, input device and exact reversal point. A short recording with the scroll bar visible is especially useful.

[Asset preparation](assets.md) · [World flight](worldflight.md) · [Device diagnostics](device-diag.html)
