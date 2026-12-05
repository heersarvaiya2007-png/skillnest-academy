# SkillNest Computer Academy

A responsive static website for SkillNest Computer Academy, a computer training institute in Bhavnagar, Gujarat.

## Screenshot

<!-- Replace this placeholder with a screenshot of the finished website. -->
_Screenshot placeholder: add a screenshot of the home page here before publishing._

## Features

- Responsive home, about, courses, contact, FAQ, gallery, and policy pages
- Course search, category filters, and course-detail modal
- Enquiry form with client-side validation and optional Formspree submission
- FAQ search and category filters
- Filterable image gallery with keyboard-accessible lightbox controls
- Shared navigation and footer across pages
- WhatsApp and back-to-top floating actions
- Dark-mode toggle and scroll animations
- Custom 404 page

## Tech Stack

- HTML5, CSS3, and vanilla JavaScript
- Bootstrap 5 and Bootstrap Icons
- AOS (Animate On Scroll)
- Formspree for optional form delivery (requires a configured endpoint)
- Canvas Confetti for the contact form success effect

## Folder Structure

```text
skillnest-academy/
├── 404.html
├── about.html
├── contact.html
├── courses.html
├── faq.html
├── gallery.html
├── index.html
├── privacy-policy.html
├── refund-policy.html
├── terms.html
├── PRD.md
├── README.md
├── css/
│   └── style.css
└── js/
    ├── components.js
    ├── contact.js
    ├── courses.js
    ├── faq.js
    ├── gallery.js
    └── main.js
```

## Run Locally

1. Download or clone this project and keep its folder structure unchanged.
2. Open the project folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and choose **Open with Live Server**.
5. The site opens in your browser. You can also open `index.html` directly, but Live Server is recommended for consistent local behavior.

Before using the enquiry form for real submissions, replace `YOUR_FORM_ID` in `js/contact.js` with the endpoint from your Formspree account. Review and replace all sample contact details and policy text before publishing.

## Live Demo

[Open the live website](https://YOUR-USERNAME.github.io/skillnest-website/)

## Credits

Built by MY NAME while learning at TICL Academy
