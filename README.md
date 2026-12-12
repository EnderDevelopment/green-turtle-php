# GreenTurtlePHP — Turtle Hoodie Girl Character Art Pack

GreenTurtlePHP is an open source character art pack featuring a full-body, chibi-style 3D-look girl with dark green hair, bright green eyes, and an oversized plush turtle hoodie whose hood forms a turtle head with stitched eyes above her face. The project ships a hand-authored SVG illustration, a complete character specification sheet with the full color palette, and a ready-to-use image generation prompt with negative prompt and styling tips, so you can use the vector art directly, restyle it via its CSS variables and hex palette, or regenerate variations of the character with your favorite AI image tool. It is designed for games, avatars, stickers, web decoration, and any project that needs a cute, cosy turtle-themed mascot.

## Install

1. Download or clone the repository:

   ```
   git clone https://github.com/EnderDevelopment/GreenTurtlePHP.git
   ```

   Or install it through the EnderDevelopment marketplace.

2. No build step or dependency is required. The pack is plain SVG, Markdown, and text files.

3. Copy the files into your project, for example:

   ```
   assets/character_turtle_hoodie.svg
   docs/character_spec.md
   docs/generation_prompt.md
   ```

## Use

1. **Use the SVG directly.** Drop `character_turtle_hoodie.svg` into an HTML page with an `img` tag, or inline it to style parts of it with CSS:

   ```html
   <img src="assets/character_turtle_hoodie.svg" width="400" alt="Turtle hoodie girl">
   ```

2. **Recolor the character.** All colors are plain hex values in the SVG and documented in `character_spec.md` (hair #1f5c33 / #2e7d46, eyes #3ddc5c, hoodie #2e7d46, belly plate #cfe8c9, shell scutes #6b4a2f / #8a663f). Edit them in any text editor to create palette variants.

3. **Generate AI variants.** Open `generation_prompt.md`, copy the prompt (and negative prompt if your tool supports one), and paste it into your image generator. The file includes a back-view variant tip, an aspect ratio suggestion (2:3), and matching style keywords such as "clay render" and "Pixar-like cute".

4. **Reference the spec.** Use `character_spec.md` as the authoritative style guide when commissioning, modeling, or drawing new poses and expressions of the character.

---

More open source project projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/e8f69630-0df3-4b49-8fd1-611774168151?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=e8f69630-0df3-4b49-8fd1-611774168151
