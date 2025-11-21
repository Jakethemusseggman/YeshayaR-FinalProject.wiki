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


## Relevant Implications

1. Name 2. Describe 3. Address

### Relevant Implication 1


### Relevant implication 2


* SCREENSHOTS of website complete
* SCREENSHOTS of testing / trialling






