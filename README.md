# Animated ASCII Portrait

Transform an ordinary photograph into a **dynamic portrait built entirely from glowing ASCII characters**. Watch your portrait come to life with natural breathing movements, blinking eyes, cursor-based eye tracking, and individual hair strands flowing with the wind.

Built using plain HTML, CSS, JavaScript, and the HTML `<canvas>` element. No external libraries, build tools, installations, or servers are required. Everything runs locally in your browser, keeping your original photo on your own device.

Follow [confusewithsaurabh](https://www.instagram.com/confusewithsaurabh/) on Instagram for more creative projects and tech content.
---

## 1. Get Started in 30 Seconds

You can set up and run the project in just a few simple steps:

1. Download the repository using **Code → Download ZIP**, extract it, or clone it using Git.
2. Locate `index.html` and open it directly in Chrome, Edge, Firefox, or Safari.
3. Select **Choose a photo** to upload an image, or simply drag and drop a photo onto the webpage.
4. Press **`C`** to enter configuration mode. Click the left eye, right eye, and finally the bottom point of the chin.

Once these points are configured, blinking and eye-tracking functionality will become active.

That's it! Your animated ASCII portrait is now running directly inside your browser. Continue reading to learn how to save your portrait permanently and customize its appearance.

## 2. Embed Your Photo Permanently

If you want the project to automatically display your own portrait whenever it opens, you can embed your photograph into a JavaScript file.

Since browsers cannot directly access the pixel data of local image files without user interaction, the project includes a small Node.js script to convert your photograph into a JavaScript file.

You only need [Node.js](https://nodejs.org/). No additional packages are necessary.

**Follow these steps:**

1. Place your photograph inside the project directory. For example, `my-photo.jpg`.
2. Open the terminal in the project folder and execute:

   ```bash
   node tools/embed-photo.js my-photo.jpg
   ```

3. The script will generate a file named **`my-portrait.js`**, containing your embedded photograph and portrait configuration.
4. Open `index.html` and press **`C`** to configure the facial landmarks. Select both eyes and the bottom of your chin.
5. The application will generate the corresponding `eyes` and `face` configuration values and copy them to your clipboard.
6. Open `my-portrait.js` in a text editor and update the existing `eyes` and `face` settings using the newly generated values.
7. Save the file and reload the webpage.

> 🔒 **Your photograph remains private:** The `.gitignore` file already excludes `my-portrait.js` and image files. This prevents your embedded photograph from accidentally being included in Git commits or uploaded to GitHub.

## 3. Customize the Portrait

You can adjust the portrait's behaviour and appearance by editing the configuration values near the beginning of `my-portrait.js` or `portrait.js`.

Most coordinates are represented as normalized values (fractions of the original image dimensions):

- `x`: Horizontal position, where `0` represents the left edge and `1` represents the right edge.
- `y`: Vertical position, where `0` represents the top edge and `1` represents the bottom edge.

Press **`D`** while the application is running to display the photograph along with the configuration shapes. This makes it easier to identify and correct coordinate positions.

| Setting | Purpose | Example |
|---|---|---|
| `eyes` | Defines the eye positions and dimensions used for blinking and cursor-based gaze movement. | Configured using `C` |
| `face` | Specifies the facial boundary. Dark regions outside this area are interpreted as hair. | Configured using `C` |
| `wind` | Controls the direction in which the hair strands move. `x: 1` pushes right, `x: -1` pushes left, and `y: -0.2` adds a slight upward direction. | `{ x: 1, y: -0.2 }` |
| `body` | Identifies dark clothing regions so they respond to breathing instead of hair movement. | `[[[0.05,0.88],[0.2,0.87],[0.25,1],[0.05,1]]]` |
| `hand` | Defines the polygon outlining a visible hand in the photograph. | `[[0.23,0.55],[0.28,0.45],…]` |
| `fingers` | Represents individual fingers using lines connecting knuckles to fingertips. | `[[[0.23,0.55],[0.26,0.49],[0.29,0.46]], …]` |

For `body`, `hand`, and `fingers`, you can determine coordinates using an image viewer that displays cursor positions. Divide the horizontal cursor position by the image width and the vertical cursor position by its height.

Alternatively, adjust the values manually and press `D` to inspect the result. If your photograph does not require these configurations, simply leave their values as empty arrays (`[]`).

### Modify the ASCII Rendering

Additional visual properties can be changed directly inside `animated-ascii.js`.

| Constant | Default Value | Description |
|---|---|---|
| `CHAR_SIZE` | `9.5` | Determines the height of each ASCII character in pixels. Smaller values produce finer details, while larger values create a more pixelated appearance. |
| `RAMP` | `" .:-~=+*?!7%8@0"` | Defines the character sequence used to represent different brightness levels, from lighter to denser characters. |
| `REVEAL_SECONDS` | `3.4` | Sets the duration of the initial character-reveal animation in seconds. |

## Tips for Choosing a Good Photograph

The quality of the final animation depends significantly on the input photograph.

- **Background:** Images with a clean, white or light-coloured background generally produce better results. Transparent PNG images are also supported. Background removal is handled automatically, while isolated flyaway hairs are preserved as subtle strokes.
- **Lighting:** Choose a photograph with balanced lighting and a clearly distinguishable contrast between the face, hair, and background.
- **Composition:** Head-and-shoulder photographs work particularly well. Ideally, position the face around the upper-middle portion of the image.
- **Resolution:** An image approximately 700–1200 pixels wide is usually sufficient. Larger photographs can increase the size of the generated `my-portrait.js` file.

## Keyboard Shortcuts and Interactions

The project includes several controls that let you interact with and customize the animated portrait.

| Action | Function |
|---|---|
| Move the mouse | Creates subtle visual ripples and a moving spotlight. The portrait's eyes also track the cursor. |
| Click or tap | Generates a ripple effect across the ASCII portrait. |
| `C` | Opens configuration mode for selecting the eyes and chin. |
| `D` | Displays the original photograph and configuration boundaries using green shapes. |
| `T` | Changes the display between dark mode (coloured characters on black) and paper mode (coloured characters on white). |
| `S` | Exports the currently displayed animation frame as a PNG image. |
| `R` | Restarts the opening reveal animation. |
| Drag and drop a photo | Loads a different photograph into the portrait immediately. |

## What Makes the Portrait Interactive?

The project combines several rendering techniques and animation effects to create the illusion of a living photograph.

- **Full-screen cinematic presentation:** A borderless interface that gradually appears from a black screen. The animation initially focuses on the eyes before smoothly zooming out. The portrait blends into a moving ASCII background with lighting effects, vignettes, film grain, and soft glowing details.
- **Progressive character decoding:** ASCII characters initially appear scrambled and gradually resolve into the original photograph, spreading outward from the facial region.
- **Natural breathing animation:** The lower body area moves upward, expands slightly, and gently sways to simulate breathing.
- **Wind-driven hair animation:** Selected hair strands respond individually to wind forces, moving in the configured direction before gradually returning to their original positions.
- **Flyaway hair simulation:** Fine strokes using characters such as `-`, `/`, `|`, `\`, and `~` represent loose strands extending into the background.
- **Eye movement and blinking:** Facial landmarks are used to animate blinking and adjust pupil positions according to cursor movement.
- **Finger rendering:** Individual fingers receive bright central details, dark separation gaps, and subtle highlights for a more realistic appearance.
- **Additional visual effects:** Includes shimmering characters, floating dust particles, cursor-based ripples, click interactions, and support for reduced-motion accessibility preferences.

## Share Your Animated Portrait

There are two ways to distribute your finished project.

**Option 1: Share privately**

If you want to share your personalized portrait with someone without publishing your photograph online:

1. Include `my-portrait.js` and the required project files in a ZIP archive.
2. Send the archive to the intended recipient.
3. They can extract the folder and open `index.html` directly in their browser.

**Option 2: Publish using GitHub Pages**

You can also host the project as a publicly accessible webpage using GitHub Pages.

However, your embedded photograph will become accessible to anyone who can access the published project.

To publish it:

1. Open `.gitignore` and remove the entry that excludes `my-portrait.js`.
2. Commit and push the required files to your GitHub repository.
3. Navigate to **Settings → Pages** in your GitHub repository.
4. Configure deployment from the `main` branch.

Your animated portrait will then be available through your GitHub Pages website.

> **Privacy reminder:** Only publish `my-portrait.js` if you are comfortable making the embedded photograph publicly accessible.

## Project Structure

The repository contains the following important files:

| File | Description |
|---|---|
| `index.html` | Main HTML document responsible for loading the application. |
| `style.css` | Contains the page styling, introductory screen, layout, and interface messages. |
| `animated-ascii.js` | Core implementation containing image processing, ASCII conversion, animation logic, and user interactions. |
| `portrait.js` | Default portrait configuration without an embedded photograph. Safe to include in the repository. |
| `my-portrait.js` | Automatically generated file containing your photograph and personalized configuration. Excluded from Git by default. |
| `tools/embed-photo.js` | Node.js utility that converts a photograph into an embeddable JavaScript file. |

## Understanding the Working Mechanism

The animated portrait is created through a combination of image processing, brightness analysis, character mapping, and continuous canvas rendering.

### 1. Converting the Photograph into Pixel Data

The uploaded photograph is first rendered onto a small, hidden canvas. The image is reduced to a resolution where approximately one pixel corresponds to one ASCII character.

This significantly reduces the amount of image data that needs to be processed during rendering.

### 2. Mapping Brightness to ASCII Characters

The application examines the brightness of individual pixels and applies a local-contrast adjustment.

Based on the calculated brightness, it selects a character from the following sequence:

```text
 .:-~=+*?!7%8@0
```

Lighter regions are represented using less dense characters, whereas darker regions use denser characters. Each character also inherits the corresponding colour information from the original photograph.

A blurred version of the rendered characters is layered over the main output to produce the glowing appearance.

### 3. Removing the Background and Blending Edges

Transparent regions and connected white background areas are removed from the image.

The application also gradually reduces the opacity of characters near the portrait's boundaries over an approximate distance of 60 pixels. This creates a smooth transition between the portrait and the surrounding ASCII background instead of producing a sharp rectangular edge.

### 4. Animating the Portrait in Real Time

The canvas is continuously updated, with individual characters receiving small positional adjustments based on different animation parameters.

These adjustments simulate breathing, wind-driven hair movement, cursor interactions, and expanding ripple effects.

Eye-related characters are handled separately, allowing the pupils to change position and the eyelids to close during blinking animations.

By combining these techniques, a static photograph becomes an interactive ASCII portrait that continuously responds to its environment.

---

**Built with:** HTML · CSS · JavaScript · HTML Canvas · Node.js

**No frameworks. No external libraries. No build process. Just creative coding.**
