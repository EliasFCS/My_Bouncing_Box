<p align="center">
<img src="./Readme_assets/Banner.gif" alt= "Banner" width="100%" height="auto" />
</p>

<br />

<div align="center">

<a href="https://developer.mozilla.org/fr/docs/Web/HTML" target="_blank" rel="noopener">
  <img src="./Readme_assets/HtmlBadge.svg" alt="HTML Badge" width="150" height="40" />
</a> 
<a href="https://developer.mozilla.org/fr/docs/Web/CSS" target="_blank" rel="noopener">
  <img src="./Readme_assets/CssBadge.svg" alt="CSS Badge" width="140" height="40" />
</a> 
<a href="https://developer.mozilla.org/fr/docs/Web/JavaScript" target="_blank" rel="noopener">
  <img src="./Readme_assets/JavaScriptBadge.svg" alt="JavaScript Badge" width="230" height="40" />
</a>

</div>

<br />
<br />
<br />
<br />
<br />
<br />

<div align="center">

# My Bouncing Box

<br />

<img src="./Readme_assets/ReadmeRessource.gif" alt="DVD Bouncing Logo" width="300" align="center" />

<br/>

*"Classic DVD Screensaver (Inspired by the iconic bouncing logo animation)"*

</div>

<br />
<br />

<div align="center">

## {🗂️}\ Summary

<br />

<h3>
  <a href="#context" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Context</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#guide" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Guide</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#more-information" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">More Information</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#download" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Download</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#future" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Future</kbd>
  </a>
</h3>

<br />

<h3>
  <a href="#credits" style="text-decoration: none;">
    <kbd style="font-size: 0.9em; padding: 0.3em 0.6em; font-weight: bold;">Credits</kbd>
  </a>
</h3>

<br />
<br />

> Clickable Buttons !

</div>

<br />
<br />

<div align="center">

<h2 id="context">{📚}\ Context</h2>

</div>

<br />

> ---
>
> Inspired by the **classic DVD screensaver** where a logo endlessly bounces across the screen and rebounds off the edges of the display, **My Bouncing Box** recreates this nostalgic visual effect directly inside a **web browser**.
>
> The goal is to manipulate the **DOM (Document Object Model)** in real time to animate an HTML element smoothly across the viewport and detect screen boundaries dynamically.
>
> **Consequently, I developed a lightweight web page combining HTML, CSS and JavaScript to bring this bouncing box to life.**
>
> ---

<br />

<div align="center">

<img src="./Readme_assets/ReadmeRessource1.jpg" alt="Logo JavaScript" width="200" align="center" />

<br />

*"JavaScript Logo"*

<br />
<br />

<h2 id="guide">{📖}\ Guide</h2>

</div>

<br />

> <a href="https://developer.mozilla.org/fr/docs/Web/HTML" target="_blank" rel="noopener">
>  <img src="./Readme_assets/HtmlBadge.svg" alt="HTML Badge" width="150" height=auto" />
> </a>
> &nbsp;
> and
> &nbsp;
> <a href="https://developer.mozilla.org/fr/docs/Web/CSS" target="_blank" rel="noopener">
>  <img src="./Readme_assets/CssBadge.svg" alt="CSS Badge" width="130" height="auto" />
> </a>
> <br>
> <br>
>
> The page structure is built in **"HTML"** with inline **"CSS"** styling.
> We set a full **`black`** background on the `<html>` tag and create a `<div>` container with the ID **`"my_bouncing_box"`** displaying **`"EliasFCS"`**.
> The box uses **`position: absolute`** starting at coordinates **`left: 0px`** and **`top: 0px`**, with a **`blue`** background, rounded corners (`border-radius: 3px`) and a minimum size of **`100px x 100px`**.

```html
<html style="background-color: black">
    <div
        id="my_bouncing_box"
        style="background-color: blue; border-radius: 3px; position: absolute; left: 0px; top: 0px; min-width: 100px; min-height: 100px; text-align: center; font-weight: bold; color: #999;"
    >
        EliasFCS
    </div>
```

<br />
<br />
<br />

> <a href="https://developer.mozilla.org/fr/docs/Web/JavaScript" target="_blank" rel="noopener">
>  <img src="./Readme_assets/JavaScriptBadge.svg" alt="JavaScript Badge" width="250" height="auto" />
> </a>
>
> <br>
> <br>
>
> The animation logic is coded in **"JavaScript"** inside a `<script>` tag.
> First, we target the HTML element using **`document.getElementById('my_bouncing_box')`**.
> Then, we initialize the starting coordinates (**`posX`** and **`posY`**) at **`0`** and define the movement velocity on both axes: **`speedX = 20`** pixels and **`speedY = 10`** pixels per frame.

```javascript
    const box  = document.getElementById('my_bouncing_box');

    let posX = parseFloat(box.style.left) || 0; 
    let posY = parseFloat(box.style.top) || 0;

    let speedX = 20;
    let speedY = 10;
```

<br />
<br />
<br />

> The **`animation()`** function handles the real-time movement and collision detection:
>
> * It retrieves the box's current dimensions (**`offsetWidth`**, **`offsetHeight`**) and the browser window's viewport dimensions (**`window.innerWidth`**, **`window.innerHeight`**).
> * It increments **`posX`** and **`posY`** by their respective speeds at each step.
> * When the box hits the **left/right** or **top/bottom** edges of the window, **`speedX`** or **`speedY`** is inverted (`-speedX` / `-speedY`) to create a bounce effect.
> * Finally, **`setInterval(animation, 37)`** executes this function every **`37` milliseconds** (around 27 frames per second).

```javascript
    function animation(){ 
        const BoxWidth = box.offsetWidth;
        const BoxHeight =  box.offsetHeight;
        const WindowWidth = window.innerWidth;
        const WindowHeight = window.innerHeight;

        posX += speedX;
        posY += speedY;

        if (posX + BoxWidth >= WindowWidth || posX <= 0) {
            speedX = -speedX
        }
        if (posY + BoxHeight >= WindowHeight || posY <= 0) {
            speedY = -speedY
        }

        box.style.left = posX + "px";
        box.style.top = posY + "px";
    }

    setInterval(animation, 37);
    </script>
</html>
```

<br />
<br />
<br />
<br />

<div align="center">

<h2 id="more-information">{🗞️}\ More Information</h2>

<em>Technical overview of the main JavaScript methods, properties and animation logic.</em>

<br />

</div>

> ---
>
> **`document.getElementById()`:** Selects and returns a reference to the HTML element matching the specified `id` attribute (`'my_bouncing_box'`).
>
> **`parseFloat()`:** Parses a string argument (`"0px"`) and returns a floating-point number (`0`) so mathematical operations can be performed on coordinates.
>
> **`box.offsetWidth` / `box.offsetHeight`:** Read-only properties returning the layout width and height of the HTML element in pixels (including padding and borders).
>
> **`window.innerWidth` / `window.innerHeight`:** Return the interior width and height of the browser's viewport in pixels, adapting dynamically if the user resizes the window.
>
> **`box.style.left` / `box.style.top`:** Dynamically updates the inline CSS positioning properties of the element to move it across the screen.
>
> **`setInterval(function, delay)`:** Repeatedly calls a function (`animation`) with a fixed time delay (`37` ms) between each call.
>
> <br>
>
> The **collision detection** relies on two boundary conditions checked at every frame:
>
> * **Horizontal Bounce (`X-axis`)**: Triggered when `posX + BoxWidth >= WindowWidth` (right edge reached) or `posX <= 0` (left edge reached), reversing `speedX`.
> * **Vertical Bounce (`Y-axis`)**: Triggered when `posY + BoxHeight >= WindowHeight` (bottom edge reached) or `posY <= 0` (top edge reached), reversing `speedY`.
>
> ---

> [!NOTE]
> **Running the project**:
> <br/>
> <br/>
>
> Since this is a standalone client-side file, **no server or compilation is required**. You can open **`my_bouncing_box.html`** directly with any modern web browser (Chrome, Firefox, Edge, Safari) by clicking on it.

<br />
<br />

> [!WARNING]
> **Window Resizing**: If you shrink the browser window aggressively while the box is near the bottom-right corner, the box may briefly get trapped past the boundary condition until the window is resized back or reloaded.

<br />
<br />
<br />

<div align="center">

<h2 id="download">{📥}\ Download</h2>

</div>

<br />

> ---
> #### Prerequisites:
>
> Make sure you have **installed** a modern **Web Browser** supporting:
>
> <br>
>
> <a href="https://developer.mozilla.org/fr/docs/Web/HTML" target="_blank" rel="noopener">
> <img src="./Readme_assets/HtmlBadge.svg" alt="Html Badge" width="100" height="auto" />
> </a>
>  ,
> &nbsp;
> <a href="https://developer.mozilla.org/fr/docs/Web/CSS" target="_blank" rel="noopener">
> <img src="./Readme_assets/CssBadge.svg" alt="Css Badge" width="80" height="auto" /> 
> </a> 
> &nbsp;
> and 
> &nbsp;
> <a href="https://developer.mozilla.org/fr/docs/Web/JavaScript" target="_blank" rel="noopener">
> <img src="./Readme_assets/JavaScriptBadge.svg" alt="JavaScriptBadge" width="180" height="auto" />
> </a>
>
> <br>
> <br>
> <br>
> <br>
>
> **The project can also be directly downloaded on GitHub.**
>
> ---

<br />
<br />
<br />

| File | Description | 
|:---:|:---:|
|**my_bouncing_box.html**|The **core** of the **project**, containing the **HTML structure**, **CSS styling** and **JavaScript animation engine**.|

<br />
<br />

```text
{🗂️}: My_Bouncing_Box/
|
├── [📁]Readme_assets/
│   └── *All the assets of the "[📖]/README.md"*
|
├── [📄]/my_bouncing_box.html
└── [📖]/README.md
```

<br />
<br />

<div align="center">

```mermaid
flowchart TB
    HTML["my_bouncing_box.html (HTML Structure)"] --> DOM["div ‘#my_bouncing_box‘ "]
    CSS["Inline CSS (Black BG & Blue Box)"] --> DOM
    JS["Embedded JavaScript (animation & setInterval)"] --> DOM

    style HTML fill:#e44d26,stroke:#F5F5F0,stroke-width:2px,color:#fff
    style CSS fill:#264de4,stroke:#F5F5F0,stroke-width:2px,color:#fff
    style JS fill:#FFD700,stroke:#F5F5F0,stroke-width:2px,color:#232323
    style DOM fill:#232323,stroke:#F5F5F0,stroke-width:2px,color:#83F06A
```

*"Project Composition"*

</div>

<br />
<br />
<br />
<br />
<br />
<br />

<div align="center">

<h2 id="future">{🌌}\ Future</h2>

</div>

<br />

> ---
>
> **Beyond a Single Bouncing Box: Towards an Interactive Canvas & Physics Playground**
>
> The current version of **My Bouncing Box** provides a clean, lightweight implementation of DOM-based 2D movement and boundary collision. The next step is to expand this single-element script into a **richer, customizable, and smoother animation experience**.
>
> The planned improvements include:
>
> * **Dynamic Color Shifting on Impact (JavaScript & CSS):** Change the box's background color randomly every time it hits a screen edge, faithful to the original DVD screensaver behavior.
> <br>
>
> * **Smooth Rendering with `requestAnimationFrame`:** Replace `setInterval` with `window.requestAnimationFrame()` for hardware-accelerated 60+ FPS animations and better browser tab performance.
> <br>
>
> * **Separation of Concerns (External `.css` and `.js` Files):** Refactor the inline styles and embedded script into dedicated `style.css` and `script.js` files for cleaner maintainability.
> <br>
>
> * **Interactive Control Panel (UI Controls):** Add sliders and buttons allowing users to adjust speed (`speedX`, `speedY`), box dimensions, text content, or spawn multiple bouncing boxes simultaneously.
> <br>
>
> * **Corner-Hit Counter & Sound Effects:** Track and display how many times the box hits an exact corner of the screen, accompanied by retro sound effects.
> <br>
>
> **The ultimate goal is to evolve this classic screensaver recreation into a fun, customizable browser physics toy.**
>
> ---

<br />
<br />
<br />
<br />
<br />
<br />

<div align="center">

<h2 id="credits">{📌}\ Credits</h2>

</div>

<br />

<p align="center">

<a href="https://github.com/EliasFCS" target="_blank" rel="noopener">
  <img src="./Readme_assets/CreditBadge.svg" alt="EliasFCS Badge" width="450" height="54" />
</a>

</div>