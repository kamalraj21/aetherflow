# AetherFlow ✦

A bioluminescent sound bath you play with your hands. Wave a hand in front of the camera, or glide a finger across the screen, to chime floating orbs, weave glowing strings between them, and bloom mandalas of light.

## Play

Open the hosted page on any phone or laptop. Choose **Begin with camera** for hand tracking, or **Touch only**.

- **Sweep through orbs** to chime them. Each orb you chime links to the last one with a string you can pluck.
- **Open your palm** to cast a mandala and swell the ambient chord. On touch, rest two fingers on the screen.
- **Pinch** your thumb and index finger to spark a star. On touch, tap the empty sky.
- **Keep five strings glowing** at once for a constellation bloom.
- **Capture** a photo or a 20-second clip with sound, and share it from your phone.

Desktop shortcuts: `T` mood, `C` mirror/cosmos, `S` photo, `R` record, `M` mute, `H` help.

## Host on GitHub Pages

1. Put `index.html` at the root of a public repository.
2. Go to **Settings → Pages**, set the source to **Deploy from a branch**, and choose `main` and `/ (root)`.
3. After a minute, open `https://<your-username>.github.io/<repo-name>/`.

Camera mode needs HTTPS, which GitHub Pages provides. Opening the file directly from your device works in touch mode only.

## Privacy

Hand tracking runs entirely in the browser using Google's MediaPipe. No video leaves the device.
