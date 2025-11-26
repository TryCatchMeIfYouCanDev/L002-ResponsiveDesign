# Lesson 02 – Optimising Web Performance Through Fonts and Icon Fonts #

## 1. Introduction ##
Improving page loading times is essential for modern web performance. Every element present on a webpage must be downloaded by the browser, and each request contributes to the total loading time. Reducing both the number of elements and the file size of each resource is fundamental to achieving high‑performance websites.

Large companies highlight the importance of performance optimisation. For example, Amazon reported that a delay of only 100 milliseconds in page loading can reduce sales by around 1%. With annual revenues surpassing hundreds of billions of dollars, even a single‑second delay can translate into millions in losses. This underscores how critical performance improvements are: every millisecond matters.

## 2. Reducing Requests and File Sizes ##
To improve load times, it is useful to:
- Minimise HTTP/HTTPS requests
- Remove unnecessary redirects
- Reduce file sizes
- Optimise and compress resources
- Use light, efficient font formats

These techniques are essential when applying a **Mobile‑First** strategy and contribute significantly to better user experience and SEO.

## 3. Understanding Web Fonts ##
Every operating system (Windows, macOS, Linux) includes its own default fonts, meaning the same CSS font family may appear differently across devices. To ensure consistent typography, developers often load **web fonts**.

### 3.1 Fallback Font Stacks ###
When a browser cannot load a font, it moves to the next option in the stack. Example:
```css
font-family: "Franklin Gothic Medium", "Arial Narrow", Arial, sans-serif;
```
This ensures the text is always displayed, even if custom fonts fail to load.

### 3.2 Loading External Fonts ###
Services like **Google Fonts** provide ready-to-use font imports. Example HTML link:
```html
<link href="http://fonts.googleapis.com/css?family=Oleo+Script+Swash+Caps" rel="stylesheet" type="text/css">
```
Example CSS usage:
```css
p {
  font-family: "Oleo Script Swash Caps", sans-serif;
  font-size: 16pt;
}
```

## 4. The @font-face Rule ##
### 4.1 What @font-face Does ###
`@font-face` allows websites to load custom fonts even when the user does not have them installed locally. The browser downloads the font files and renders the typography accordingly.

### 4.2 How It Works ###
Before any other CSS rule, define at least:
- `font-family`: an arbitrary font name
- `src`: paths to the available font formats

Example:
```css
@font-face {
    font-family: "Kash";
    src: url("font/kaushanscript-regular-webfont.woff2") format("woff2"),
         url("font/kaushanscript-regular-webfont.woff") format("woff"),
         url("font/KaushanScript-Regular.otf") format("opentype");
}
```
Then apply the font:
```css
h1, h2 {
    font-family: "Kash", "Courier New", Courier, monospace;
}
```
### 4.3 Why Multiple Formats? ###
Providing several formats ensures **compatibility and fallback**. The browser attempts to load them in order:
1. `.woff2` – most compressed and preferred
2. `.woff` – widely supported
3. `.otf` / `.ttf` – older, heavier formats
4. `.eot` – used only by very old versions of Internet Explorer

### 4.4 Recommended Folder Structure ###
Organise files for clarity:
```
project/
  css/
    style.css
    font/
      myfont.woff2
      myfont.woff
      myfont.otf
```

## 5. Font Formats Overview ##
| Format | Description                                 | Notes                             |
| ------ | ------------------------------------------- | --------------------------------- |
| TTF    | TrueType Font                               | Older, heavier; still supported   |
| OTF    | OpenType Font                               | More modern than TTF              |
| EOT    | Embedded OpenType                           | Legacy (IE only)                  |
| SVG    | Outdated vector font format                 | Obsolete                          |
| WOFF   | Web Open Font Format                        | Compressed, optimised for the web |
| WOFF2  | Newer, even more compressed version of WOFF | Best choice for performance       |

Fonts should be provided primarily in **WOFF** and **WOFF2** for maximum performance.

## 6. Icon Fonts (Web Icon Fonts) ##
### 6.1 What Are Icon Fonts? ###
Icon fonts are font files that contain icons instead of traditional glyphs (letters and numbers). These icons are vector‑based, meaning they:
- Scale without losing quality
- Have very small file sizes
- Can be styled just like text (colour, size, shadows, etc.)

This makes them useful for simple scalable icons such as social media symbols.

### 6.2 How Icon Fonts Work ###
Each icon corresponds to a **character**. By typing the associated character (e.g., "f"), the browser displays the corresponding icon instead.

Example usage in HTML:
```html
<li>f</li>
```
Where "f" has been assigned to a specific icon.

### 6.3 Creating a Custom Icon Font ###
Tools like **Fontello**, **Font Awesome**, **IcoMoon**, and **Iconly** allow you to:
- Select icons from ready-made sets
- Upload your own SVG icons
- Assign characters to icons
- Export font files in WOFF, WOFF2, TTF and supporting CSS

### 6.4 Example: Using Fontello ###
1. Search and select the desired icons
2. Assign characters in the *Customizer Codes* section
3. Set the font name
4. Download the package
5. Extract only the needed font files (woff2, woff, ttf)
6. Place them in your project’s `font` folder
7. Import them in CSS:

```css
@font-face {
    font-family: "social";
    src: url("font/social.woff2") format("woff2"),
         url("font/social.woff") format("woff"),
         url("font/social.ttf") format("truetype");
}
```
Apply the icons:
```css
ul li {
    font-family: "social";
    font-size: 1.5rem;
    width: 40px;
    height: 40px;
    border: 2px solid black;
    border-radius: 50%;
    background-color: red;
    display: flex;
    justify-content: center;
    align-items: center;
}
```

### 6.5 Styling Icon Fonts ###
Because icon fonts behave like text, they support:
- `font-size`
- `color`
- `background` and gradients
- `transform` (e.g., `scale`, `rotate`)

Example of a gradient background:
```
background: linear-gradient(321deg, rgba(2,0,36,1) 0%, rgba(9,9,121,1) 34%, rgba(68,85,208,1) 43%, rgba(0,212,255,1) 100%);
```

## 7. Pixel (px) vs Point (pt) ##
| Unit | Description                                   | Usage                         |
| ---- | --------------------------------------------- | ----------------------------- |
| px   | Absolute unit representing one device pixel   | Web layout and precise design |
| pt   | 1/72 of an inch, traditional typographic unit | Print design, PDFs            |

Use **px** for web design and **pt** for print-like documents.

## 8. Unicode and Character Mapping ##
Each character in a font corresponds to a Unicode code such as `U+0041` for the capital letter "A". Tools such as *Character Map* (Windows) or *Font Book* (macOS) allow you to inspect these mappings.

This concept is essential when assigning characters to icons in custom icon fonts.

**Useful Links**
- https://simplecss.eu/pxtoems.html
- https://www.fontsquirrel.com/
- https://fontello.com/
- https://fontawesome.com/
- https://iconly.pro/
- https://icomoon.io/
- https://cssgradient.io/
- https://www.colorzilla.com/gradient-editor/
- https://mycolor.space/gradient