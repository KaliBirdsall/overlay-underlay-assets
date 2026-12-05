# Overlay / Underlay

A web AR experience that reveals the hidden first version of Jacques Louis David's portrait of the Lavoisiers at The Met. Point your phone at the marker, play a short narration, and tap to reveal the conservation imaging underneath. It runs in the phone's browser, with no app to install.

[Live demo](ADD-LINK-HERE) · [Case study](https://www.kalibirdsall.com/overlay-underlay)

![Overlay / Underlay screenshot](ADD-IMAGE-PATH-HERE)

*Independent student project created at Pratt Institute. Not affiliated with or endorsed by The Metropolitan Museum of Art.*

## How it's built

- **A-Frame 0.8.0** for the AR scene and **AR.js 1.6.0** for marker tracking in the browser
- A custom **pattern marker** made from an image of the painting
- The hidden layer is an `<a-image>` on the marker that the overlay button shows and hides
- **JavaScript** for the narration and interface states (play, pause, replay, reset), and **CSS** for the control bar

I designed the interactions and interface, then used Claude Code to write and debug the code and refined it through testing on my phone.

## Try it

1. Open the [live demo](ADD-LINK-HERE) on your computer and scan the QR code with your phone.
2. Point your phone at the marker, tap **Play**, then tap the overlay button.

## Credits

**Painting:** Jacques Louis David, *Antoine Laurent Lavoisier (1743–1794) and Marie Anne Lavoisier (Marie Anne Pierrette Paulze, 1758–1836)*, 1788. The Metropolitan Museum of Art (1977.10). Public domain.

**Technical images:** Infrared reflectogram and macro X-ray fluorescence images courtesy of The Metropolitan Museum of Art, from research by The Met's conservators and scientists. See [Refashioning the Lavoisiers](https://www.metmuseum.org/perspectives/david-lavoisier-conservation).

Designed and built by [Kali Birdsall](https://www.kalibirdsall.com).
