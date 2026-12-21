# Web Development Practicals

## Dikesh Sahu
**B.Tech CSE (AI & ML)**
Rungta International Skills University, Bhilai, Chhattisgarh

- **Course:** Web Development: HTML, CSS, and JavaScript
- **Course Code:** RU-100-01-00002-V2
- **Practical Set:** Set B, Five Practicals, One from Each Unit
- **Repository:** https://github.com/dikeshsahu-dev/WEB-DEVELOPMENT-PRACTICAL-

## Design approach

Every page is self-contained and works offline in a classroom: no external fonts, CDNs or
hot-linked images. The pages share a restrained editorial system (deep green ink, cool paper,
serif display type) but each practical has its own character: a travel-magazine layout, a
split-screen registration desk, an academic course catalogue, a tactile calculator device and
a bold fest poster site. Layouts are responsive, keyboard focus is visible, and text contrast
is kept high on every screen size.

Start at `index.html`, the hub page linking all five practicals.

## Practical 1 - Unit 1: HTML Fundamentals
### Create a Simple Travel Information Webpage
**File:** `practical1-travel.html`

A travel-magazine page on Chitrakote Falls, Chhattisgarh:
- Complete HTML5 document structure with page title and main heading
- Two descriptive paragraphs about the tourist place
- Three places to visit in an unordered list, plus an ordered things-to-carry list
- Heading levels h1 to h3, line break and horizontal rules
- Text formatting tags: strong, em, mark, u, small, del, ins and sub
- Travel information table with caption and header cells
- HTML comment describing the purpose of the webpage
- CSS-drawn waterfall artwork, so the page needs no image files

## Practical 2 - Unit 2: HTML5 Web Page Development
### Create an Online Event Registration Page
**File:** `practical2-event-registration.html`

A RUVERSE Techfest registration desk with a dark event panel beside the form:
- Heading and description of the college event, with venue and category facts
- Participant name, email, phone number and date of birth fields
- Suitable input types: text, email, tel, date and a grouped select dropdown
- A label connected to every field, required validation, 10-digit phone pattern
- Event category selection with radio buttons, styled as selectable cards
- Checkbox to accept the event terms and conditions
- Submit and Reset buttons, with a personalised success message via JavaScript

## Practical 3 - Unit 3: CSS
### Design a Responsive College Course Page
**Files:** `practical3-courses.html`, `practical3-style.css`

An academic course catalogue with six programme sections:
- All styling in the external CSS file: colours, fonts and backgrounds
- Borders, margins, padding and suitable widths on every course section
- CSS Grid layout: three columns on desktop
- Hover pseudo-class on course sections, navigation and programme links
- Media queries: two columns on tablet, one column on mobile
- Why-Rungta and admission sections complete the page

## Practical 4 - Unit 4: JavaScript Fundamentals
### Create an Interactive Simple Calculator
**File:** `practical4-calculator.html`

A tactile calculator device beside an explanation of how it works:
- Two number input fields accepting decimals and negatives
- Buttons for addition, subtraction, multiplication and division
- Separate JavaScript functions: `addNumbers`, `subtractNumbers`, `multiplyNumbers`, `divideNumbers`
- Conditional statements for empty input and division by zero
- `addEventListener()` handles every button click
- Result, expression and calculation history displayed using DOM methods
- Clear button resets inputs, display and history

## Practical 5 - Unit 5: Web Hosting and Deployment
### Publish a College Event Website Using GitHub Pages
**Files:** `practical5-event-website/index.html`, `practical5-event-website/style.css`, `practical5-event-website/images/event-banner.svg`

A complete RUVERSE college event website:
- Event name, date information, venue, schedule table and contact details
- About, major events, schedule and contact sections with sticky responsive navigation
- Organised folder structure: HTML, CSS and an images folder with poster artwork
- Published through GitHub Pages from this repository; links, images and layout tested

## Folder Structure
```text
WEB-DEVELOPMENT-PRACTICAL-/
|-- index.html
|-- README.md
|-- practical1-travel.html
|-- practical2-event-registration.html
|-- practical3-courses.html
|-- practical3-style.css
|-- practical4-calculator.html
|-- practical5-event-website/
|   |-- index.html
|   |-- style.css
|   |-- images/
|       |-- event-banner.svg
```

## How to Run
Open `index.html` in any browser and follow the links, or open a practical file directly.
For Practical 3, keep `practical3-courses.html` and `practical3-style.css` in the same folder.
For Practical 5, open `practical5-event-website/index.html` so the CSS and image paths resolve.
No internet connection is required for any page.
