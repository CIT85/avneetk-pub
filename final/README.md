# u have to be specify every single thing that u are doing
## opening and closing is required as sentence is meanless without it
### most elements are straighforward
#### correct elements can make websites too 
##### Headings
###### I learned how to use HTML headings to organize content on a webpage.HTML has six heading levels, from <h1>to<h6>.The <h1> heading is the largest and most important, while <h6> is the smallest. Headings help make a webpage easier to read and understand.

## Week 4: Design and Layout
COLORS
**Primary Color:** dark green
**Accent Color:** orange
**Background Color:** white
HEX CODE
**Primary Color:**#2A4B3C
**Accent Color:**#E06A3B
**Text Color:**#F7F7F4

I chose dark green because it represents nature,trees,and outdoor activities,which connects well with my hiking topic.I chose orange as my accent color because it adds a bright touch and makes important details stand out.Finally,I chose white for the text because it contrasts nicely with dark green and makes the website easy to read.Overall,I wanted my website to feel natural,welcoming,and easy to navigate.

## FONT STACK
 font-family: Arial, Helvetica, sans-serif;

 ## Week 5: Accessibility & Layout

 ## Document Accessibility:
We switched from pixels (px) to REMs (rem) because REMs allow font sizes to adjust based on the user's browser font-size settings. This makes the website more accessible and easier to read for different users.

## Document the Box Model:
In my .cta-box, I used padding to create space inside the box between the text and the border. I used margin to create space outside the box and center it on the page using margin: 60px auto;.

# Week 5: Layout and box Model
 ## Inheritance
  Inheritance in CSS means that some styles from a parent element are automatically passed down to its child elements. For example, if the body has a font-family set, the text inside paragraphs and headings may use the same font unless another style overrides it. Inheritance is important because it helps reduce repeated CSS and makes the code easier to manage. Instead of writing the same style for every element, I can set it once on a parent element and let the child elements inherit it.  
## User Agent
User Agent Styles are the default CSS styles that a web browser applies to HTML elements. For example, headings may appear bold and paragraphs have default spacing even when I do not write any CSS. These styles provide a basic appearance for a webpage, but I can override them with my own CSS.
## User REM
REMs are a CSS unit that is relative to the root element’s font size. They are useful because they make it easier to create consistent and scalable text and spacing across a webpage. If the root font size changes, REM-based sizes can adjust accordingly. This can also help make websites more accessible and responsive.

### Why REMs?
REMs are helpful because they provide a consistent way to size elements without using fixed pixel values everywhere. They make it easier to manage font sizes and spacing, and users can adjust their browser’s font size while the website still scales properly.

## Dev Tools
- Dev Tools are built into the web browser and help developers inspect and test a webpage.
- To open Dev Tools, right-click on a webpage and select **Inspect**, or press **F12**.
- The **Elements** tab shows the HTML and CSS used on the page.
- The **Console** tab shows JavaScript messages and errors.
- The **Network** tab shows files and resources loading on the webpage.
- You can temporarily change HTML and CSS in Dev Tools to test how the page will look.
- Changes made in Dev Tools are temporary and do not permanently change the website files.

## Box Model
- The CSS box model explains how the size of an element is calculated.
- Every element is made up of **content, padding, border, and margin**.
- Understanding the box model helps control spacing and layout on a webpage.
- **Padding** adds space inside the element, while **margin** adds space outside the element.
- **Border** surrounds the content and padding.
- Understanding the box model makes it easier to fix spacing and sizing problems in CSS.

/* Layout Rule: Never set fixed heights on text containers */

## Padding
- Padding is the space between an element's content and its border.
- Padding adds space **inside** an element.
- You can set padding on all four sides or separately for the top, right, bottom, and left.
- Padding can be written using `padding`, `padding-top`, `padding-right`, `padding-bottom`, and `padding-left`.
- Padding can use values such as `px`, `em`, `rem`, or `%`.
- Adding padding makes content easier to read and creates space inside an element.

## Dif between margin and padding

Margin is the space outside an element. It creates distance between an element and other elements on the page.

Padding is the space inside an element, between its content and its border.

- **margin-block:** Controls spacing in the block direction (usually top and bottom).
- **margin-inline:** Controls spacing in the inline direction (usually left and right).

For example, `margin-block-start: 3rem;` adds space above an element, while `margin-inline: 2rem;` adds space to its left and right.

## CSS Reset

The universal selector `*` selects all elements on the webpage. The `box-sizing: border-box;` property makes the width and height include the content, padding, and border.

Without this reset, padding and borders are added to the declared width, which can make elements larger than expected. Using `border-box` makes box model calculations easier and helps keep the layout consistent.

## Use case for class & id

A class is used to style multiple HTML elements that share the same design. The same class can be reused on different elements and pages. An ID is used to identify one unique element on a page and should not be repeated. Classes are best for reusable styling, while IDs are best for unique elements. It is good practice to use classes for most CSS styling to keep the code organized and reusable.

## Use case for divs

A div is a container used to group related HTML elements together. It helps organize content and makes it easier to apply CSS styles to multiple elements at once. It is best to use divs when there is no more meaningful semantic HTML element available.


## a: pseudo-class(s)

The `a` selector styles the links on my website. I used `a:hover` to change the link color when the mouse is placed over a link. I also grouped `a:focus-visible` with `a:hover` so keyboard users can see the same visual change when they use the Tab key to select a link.

The order I used is the normal link state first, followed by the hover and focus-visible states. The `a:hover` pseudo-class applies when the mouse is over the link, while `a:focus-visible` applies when the link is selected using the keyboard. This makes the links easier to see and improves accessibility.

## background image

Kevin ended up using CSS background selectors and properties because the image is being used as a background for the section rather than as the main content. CSS allows him to control how the image fits and appears behind the text. The `background-size: cover` property makes the image cover the section, and `background-position: center` keeps the image centered. The padding adds space around the text, while the white text color makes the text easier to read.

## descendent selectors

A descendant selector is useful because it lets me target an element only when it is inside a specific section. For example, `.climber-bg strong` changes the color of the bold text only inside the `.climber-bg` section. This prevents the same style from affecting other `<strong>` elements on the page and gives more control over the design.

## Specificity

Specificity determines which CSS rule is applied when multiple rules target the same element. IDs have higher specificity than classes, and classes have higher specificity than element selectors. In our test, the ID made the heading purple even though the class made it orange. This helps us understand why some CSS rules override others and how specificity can impact the design of our website.

## Debugging with DevTools

I use Chrome DevTools to check my CSS when something on my website does not look right. I can inspect an element and look at the Styles panel to see which CSS rules are being applied. DevTools also shows when a rule is being overridden or crossed out. I can hover over a selector to check its specificity and understand why another CSS rule may be taking priority. This helps me find and fix CSS problems without having to guess.

## Styling list

When styling lists with CSS, I need to consider the appearance of the markers, spacing, readability, and how the list fits with the overall design of the website. The `li::marker` pseudo-element allows me to style the marker of a list item, such as the bullet in an unordered list or the number in an ordered list. For my hiking project, I used `li::marker` to change the marker color to orange so it matches the accent color of my theme. I can also use the `content` property to experiment with different markers, such as emojis, but I kept the final design simple and clean.

## Week 7 Engineering Notes

## CSS Specificity Audit

I used Chrome DevTools to check the specificity of `.climber-bg strong`. Its specificity score is 0-1-1 because it has one class selector and one element selector.

## How auto work and why not put this css on the body

The `.wrapper` is used to control the main content of the page. Using `margin: 0 auto` can center the wrapper when there is extra space on the screen. The `auto` value allows the browser to automatically calculate the space on the left and right sides.

We do not always put this CSS on the `body` because the body is the whole page, while the `.wrapper` lets us control only the content inside it. This makes it easier to set a specific width, spacing, border, or other styles for the main content.

Other things we can change using `.wrapper` include the width, max-width, padding, margin, border, background, and positioning of the content.

## responsive images

The `img` selector applies the styles to all images. `max-inline-size: 100%` makes sure the image does not become wider than its container, so the image can shrink when the screen gets smaller. `display: block` makes the image a block element and helps control how it sits in the page layout.

These rules make the images responsive and help prevent them from causing horizontal scrolling on smaller screens.

## Grid

CSS Grid allows us to arrange content into rows and columns. In this example, the grid is used to hold the image and the text as two separate columns. The `.two-column-layout` is the parent container, and its two direct children are the image and the text. Grid makes it easier to control how these two parts are placed on the page.

## flexbox justify-content

The `justify-content` property controls how items are spaced and positioned along the main axis of a flex container.

The different attributes are:

- `flex-start` – items start at the beginning.
- `flex-end` – items move to the end.
- `center` – items are centered.
- `space-between` – equal space is placed between the items.
- `space-around` – equal space is placed around the items.
- `space-evenly` – equal space is placed between and around the items.

## Week 8 Engineering Notes

### 1. The "Why" Behind the Breakpoint

I chose 700px for my grid breakpoint because the image and text look better side by side on wider screens. On smaller screens, they stack vertically so the content does not look too crowded. I also tested the layout by making my browser smaller to make sure it looked good at different screen sizes.

### 2. Alignment Logic

I removed the default margins and padding from the navigation `ul` because the browser adds extra space by default. This extra space was affecting the alignment of my header. Setting `margin: 0` and `padding: 0` helped the navigation line up better with the heading. I also used Flexbox to keep the heading and navigation aligned.

### 3. Nesting Benefits

Nesting the media queries inside the `h1` and `h2` selectors keeps the responsive styles close to the elements they change. This makes the CSS easier to read and understand. It is also easier to find and update the font sizes without searching at the bottom of the CSS file.

## Week 9 Sub Pages

I created two new subpages to give more information about topics already discussed on my main pages.

- **Trail Stewards:** This page connects to the About page. The About page explains how volunteers help protect and maintain hiking trails. The Trail Stewards page gives more details about their work, such as cleaning trails, repairing paths, protecting nature, and helping visitors. I added a link on the About page so visitors can open the Trail Stewards page.

- **Trail Safety:** This page connects to the Tips page. The Tips page shares basic hiking advice, while the Trail Safety page explains more ways to prepare for a hike and stay safe. I added a link on the Tips page so visitors can read the full Trail Safety Guide.