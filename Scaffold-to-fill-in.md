# Achieve

## Using appropriate tools:
### W3Schools:
W3Schools is a free online platform for learning web development and programming through tutorial, references, and interactive examples.

### Youtube:
Watching certain tutorials on coding such as; https://www.youtube.com/watch?v=jEuvbVVkcT0, https://www.youtube.com/watch?v=f3uCSh6LIY0, etc.
Youtube also helped when it came to learning more about Github and how it works.

### ChatGPT:
ChatGPT would be used in order to help create a timeline to follow for the construction proccess for my digital outcome. ChatGPT also gave me some good sources to learn web design from aswell.

### Version Control:
For version control I simply used a manual versioning system. Each time I made major changes to my HTML or CSS, I'd save a new copy with a version number such as, v0.2 v0.45 v0.6 etc. Doing this helped me keep track of my progress, and if something were to break I'd used an earlier version. It also kept everything organized for later updates.

### Programming Environment:
I wrote my code in CodeHS and I found it quite helpful as it let me run my code in the browser, had built in error checking and it would also provide a variety of courses to learn from.

## Data Testing and Integrity

### W3Schools HTML and CSS Validator
#### Ocean Plastics Pollution Page 1:

<img width="1776" height="658" alt="image" src="https://github.com/user-attachments/assets/6acfe40f-ace0-4a9b-91e8-c740f350d0dc" />

The HTML validator found 3 warnings and 1 error.

<img width="1854" height="181" alt="image" src="https://github.com/user-attachments/assets/a3603f64-47ad-4063-b640-2b3be4a5a5f3" />
<img width="1872" height="541" alt="image" src="https://github.com/user-attachments/assets/2cd12efd-76b3-40b7-bd87-aa17c4546f7b" />

The CSS validator found only 3 warnings but 0 errors.

#### Ocean Plastics Resource Page:

<img width="1802" height="321" alt="image" src="https://github.com/user-attachments/assets/4f1c237e-2207-4c45-a037-b7c79a82a825" />

The HTML validator found only 2 warnings but 0 errors.

<img width="1869" height="142" alt="image" src="https://github.com/user-attachments/assets/2f441761-a8c2-4ec4-8c0a-0b970d869202" />

The CSS validator found only 2 warnings but 0 errors.


### Testing and accessibility
#### Ocean Plastics Pollution Page 1:
| Test                | What I Did                     | Expected Result                     | Actual Result                                            | Pass/Fail |How to Fix                                      |
|---------------------|-------------------------------|-----------------------------------|----------------------------------------------------------|-----------|------------------------------------------|
| HTML Validation     | Pasted code into W3C Markup Validator | No errors                        | Some errors (invalid URL “Link”, nav/li structure issues) | Fail      | Update links to `#`, corrected `<nav>` structure |
| CSS Validation      | Used W3C CSS Validator         | No errors                        | Warnings about vendor prefixes + fixed layout sizes      | Pass      | Not required; vendor warnings acceptable  |
| Navigation links    | Clicked all nav items          | All links should work             | Dummy links don’t go anywhere                             | Pass      | Intentional (no additional pages)          |
| Image loading       | Opened page                   | All images load                   | All images load correctly                                | Pass      | None                                     |
| Responsive layout   | Resized browser window        | All sections adjust               | Several sections overflow (FAQ, graph, footer)           | Fail      | Needs more media queries                   |
| FAQ dropdown        | Clicked questions             | Answers open/close                | Works, but icon does not change properly                  | Fail      | Adjust JavaScript or CSS                   |
| Accessibility — alt text | Checked all images           | All have alt text                 | Most images have alt text except background images       | Pass      | Backgrounds don’t need alt                 |
| Accessibility — contrast | Checked text on backgrounds   | Text is readable                  | Some light text over images reduces readability          | Fail      | Increase contrast or tint                  |
| JavaScript functionality | Tested graph + FAQ           | Should display chart and open FAQ | Both work properly                                       | Pass      | None                                     |

#### Ocean Plastics Resource Page:
| Test                     | What I Did                     | Expected Result                          | Actual Result                                   | Pass/Fail | Fix/Notes                                      |
|--------------------------|-------------------------------|----------------------------------------|------------------------------------------------|-----------|------------------------------------------------|
| HTML Validation          | Pasted HTML into W3C Validator | No errors or warnings                  | Errors due to placeholder links (href="Link")  | Fail      | Replace "Link" with real URLs or "#" for dummy |
| CSS Validation           | Validated linked CSS           | No errors or warnings                  | Minor warnings (vendor prefixes)                | Pass      | Warnings are acceptable                         |
| Navigation links         | Clicked nav links              | Links work or are dummy (no broken links) | Links do not navigate anywhere (href="Link") | Pass/Fail | Intended as placeholders; use "#" or real URLs |
| Image loading            | Opened page                   | Images load correctly                   | Image loads fine                                | Pass      | None                                           |
| Image alt text           | Checked image alt attributes   | All images have descriptive alt text   | Alt text present                                | Pass      | Good for accessibility                          |
| Text readability         | Checked contrast & font sizes  | Text is readable                        | Contrast good, font size legible                | Pass      | None                                           |
| Responsive layout        | Resized browser                | Content adapts to screen size           | Works well, but fixed widths may cause issues  | Pass/Fail | Consider adding media queries for `.introduction p` width |
| Anchor links styling     | Hovered over anchor links      | Links highlight on hover                 | Hover effect works well                          | Pass      | None                                           |
| Semantic HTML            | Checked tag usage              | Use of headings, paragraphs, images     | Good use of semantic tags                        | Pass      | None                                           |


## Using relevant conventions
#### Ocean Plastics Pollution Page 1:
| HTML Element    | Purpose                                  | Example Usage                          |
|-----------------|------------------------------------------|--------------------------------------|
| `<!DOCTYPE html>` | Declare document type (HTML5)           | `<!DOCTYPE html>`                     |
| `<html lang="en">` | Root element with language attribute    | `<html lang="en">`                    |
| `<head>`         | Metadata, title, links to CSS/fonts      | `<head> ... </head>`                  |
| `<meta charset="UTF-8">` | Character encoding                   | `<meta charset="UTF-8">`              |
| `<meta name="viewport" content="width=device-width, initial-scale=1.0">` | Responsive design, though still iffy | `<meta name="viewport" content="width=device-width, initial-scale=1.0">` |
| `<title>`        | Page title                              | `<title>Page Title</title>`           |
| `<link>`         | Link to stylesheets or fonts            | `<link rel="stylesheet" href="styles.css">` |
| `<body>`         | Visible content of the page             | `<body> ... </body>`                   |
| `<header>`       | Intro or header content                  | `<header><h1>Site Title</h1></header>` |
| `<nav>`          | Navigation menus                        | `<nav><ul><li><a href="#">Link</a></li></ul></nav>` |
| `<main>`         | Main page content                       | `<main> ... </main>`                   |
| `<section>`      | Thematic content grouping                | `<section id="about"> ... </section>` |
| `<article>`      | Independent content block (e.g., post)  | `<article> ... </article>`             |
| `<aside>`        | Sidebar or complementary content        | `<aside> ... </aside>`                 |
| `<footer>`       | Footer content                         | `<footer> ... </footer>`               |
| `alt` attribute  | Alternative text for images (accessibility) | `<img src="image.jpg" alt="Description">` |
| ARIA attributes  | Accessibility enhancement                | `aria-label`, `aria-expanded`, etc.    |

#### Ocean Plastics Resources Page:

| Section / Selector        | Purpose / Content                                                    | Key CSS Properties / Styling Highlights                                            |
|---------------------------|--------------------------------------------------------------------|------------------------------------------------------------------------------------|
| `body, html`              | Base page setup: full height, font, background image               | `margin:0; padding:0; height:100%; font-family: Montserrat; scroll-behavior: smooth; background: url(...)` |
| `.background::before`     | Dark semi-transparent overlay over background image                | `position: fixed; top:0; left:0; width:100%; height:100%; background: rgba(0,0,0,0.4); z-index: -1`      |
| `.tint`                   | Gradient tint overlay for better text visibility                   | `background: linear-gradient(180deg, rgba(0,0,0,0.6), transparent 100%)`            |
| `<nav>`                   | Navigation bar container                                            | `display: flex; justify-content: space-between; align-items: center; padding: 15px 30px;`               |
| `.navigation-bar`         | Website title                                                      | `color: white;`                                                                     |
| `nav ul`                  | Navigation menu (horizontal list)                                  | `list-style: none; display: flex; gap: 20px; margin: 0; padding: 0;`                  |
| `nav ul li a`             | Navigation links                                                   | `color: white; font-weight: bold; font-size: 13px; text-decoration: none; transition: 0.5s;`           |
| `nav ul li a:hover`       | Link hover effect                                                  | `color: rgb(173, 216, 230);`                                                        |
| `.introduction`           | Intro section container with background gradient and shadow      | `width: 75%; height: 300px; margin: auto; border-radius: 15px; box-shadow: 0 4px 30px rgba(0,0,0,0.5); background: linear-gradient(to top, rgb(44,62,80) 70%, white 30%)` |
| `.introduction h1`        | Large centered heading                                            | `text-align: center; font-size: 70px; padding: 5px; color: inherit;`                 |
| `.introduction p`         | Intro paragraph text                                              | `color: white; font-weight: bold; width: 1000px; margin: auto; margin-top: -70px; padding: 40px; text-align: center;` |
| `.anchor-links`           | Container for resource links with flexbox layout                  | `display: flex; justify-content: center; align-items: center; gap: 30px; margin-top: 40px; flex-wrap: wrap;` |
| `.anchor-links a`         | Styled anchor buttons/links with glass effect                      | `width: 300px; height: 40px; border-radius: 30px; background: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.2); backdrop-filter: blur(16px); color: white; display: flex; justify-content: center; align-items: center; text-decoration: none; transition: 0.5s; box-shadow: 0 4px 30px rgba(0,0,0,0.5);` |
| `.anchor-links a:hover`   | Hover effect on anchor links                                      | `background: rgba(200, 200, 200, 0.08); border: 1px solid white; backdrop-filter: blur(40px);`        |
| `.images`                 | Section container for image credits                               | `background: white; height: 700px; margin-top: 460px;`                                  |
| `.images h1`              | Heading inside images section                                     | `text-align: center; padding: 20px;`                                                  |
| `.img`                    | Styling for images                                                | `width: 500px; border-radius: 15px; box-shadow: 0 4px 30px rgba(0,0,0,0.5), inset 0 0 0 1px rgba(255,255,255,0.15);` |
| `.img-one`                | Container for a single image and its credits                      | No extra CSS beyond `.img` styling                                                    |


## Relevant Implications

1. Name 2. Describe 3. Address

### Relevant Implication 1

#### Increased Plastic Production

Global plastic production has surged dramatically, largely driven by the demand for single-use plastics such as food packaging and containers. This rapid increase outpaces the development of adequate waste management and recycling systems worldwide.

On my website, this highlights the urgency and scale of the plastic pollution crisis. It explains why educating visitors on government actions and environmental impacts is vital to fostering awareness and encouraging change.

#### Ineffective Waste Management

A significant portion of plastic waste is mismanaged, either ending up in landfills, incinerated, or leaking into natural environments like oceans. Recycling rates remain very low globally, aggravating the pollution problem.

This underscores the importance of presenting reliable data and resources on waste management challenges. The website aims to provide insights into these issues and highlight efforts to improve recycling and reduce ocean pollution, motivating informed community engagement.

#### Environmental and Health Impacts

Plastic pollution leads to detrimental effects on wildlife, ecosystems, and potentially human health, including ingestion by marine animals, toxic chemical leaching, and greenhouse gas emissions from plastic production and degradation.

This drives the site’s focus on the consequences of plastic pollution. By explaining these impacts clearly, the website educates users on why reducing plastic use and supporting sustainable policies matters for both nature and society.

### Relevant implication 2

### Ending Product:
<img width="1901" height="925" alt="Screenshot 2025-11-21 165719" src="https://github.com/user-attachments/assets/8a3a34a8-c0dd-42f3-b465-bd404ab1dcc8" />

<img width="1903" height="926" alt="Screenshot 2025-11-21 165737" src="https://github.com/user-attachments/assets/a2a2694a-3bfc-43e5-9b42-e5082866a304" />

<img width="1904" height="927" alt="Screenshot 2025-11-21 165750" src="https://github.com/user-attachments/assets/dae9365e-8f15-43db-b483-611100692e26" />

<img width="1902" height="931" alt="Screenshot 2025-11-21 165810" src="https://github.com/user-attachments/assets/c0419562-509a-48fa-806c-28f1dde29948" />

### Ending Product:
<img width="1903" height="939" alt="Screenshot 2025-11-21 170108" src="https://github.com/user-attachments/assets/b7981668-2660-4d77-a454-c5a139ee7112" />

<img width="1902" height="691" alt="Screenshot 2025-11-21 170126" src="https://github.com/user-attachments/assets/e03c350e-ac64-4519-ac8c-c5a699193b32" />

## Testing:

### Big gap at bottom of screen:
<img width="1904" height="700" alt="image" src="https://github.com/user-attachments/assets/e5395e8d-c0dc-4d9f-b701-0e9797bbd78f" />
<img width="551" height="662" alt="image" src="https://github.com/user-attachments/assets/873b1f25-7dec-4da2-bbab-8fdf19532e1a" />
<img width="134" height="98" alt="image" src="https://github.com/user-attachments/assets/7c958ef7-1787-42b0-8e8f-e7ed9dcb74ad" />

### Graph not showing (Needed Closing Tag):
<img width="1035" height="772" alt="Screenshot 2025-11-21 171946" src="https://github.com/user-attachments/assets/f6c364b1-b6d7-448f-ae30-59aac7bd21fa" />
<img width="433" height="154" alt="Screenshot 2025-11-21 172634" src="https://github.com/user-attachments/assets/ed7310fe-3839-408e-a1a9-fd34864d47b0" />
<img width="407" height="106" alt="Screenshot 2025-11-21 172649" src="https://github.com/user-attachments/assets/2a3d6c76-0a60-48cd-b844-eb13e7e32ba0" />

### Testing to see if anchor links work:
<img width="1108" height="832" alt="image" src="https://github.com/user-attachments/assets/d78f0558-fa2f-4f06-85b9-97f2cf2c3903" />
<img width="1091" height="597" alt="image" src="https://github.com/user-attachments/assets/0750562d-9602-4dec-ba1d-c77750438090" />
