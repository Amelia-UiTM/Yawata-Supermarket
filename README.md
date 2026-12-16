# Yawata Supermarket — Corporate Website

Course: IMD318 — Introduction to Web Content Management and Design  
Assessment: Group Assignment (Corporate Website Design, Development & Deployment)  
Live Website: x
Repository: x

---

## 1. Project Purpose & Organisation Overview
This project is a corporate website created for Yawata Supermarket, designed to provide shoppers, suppliers, and the local community with clear, well-organised information about the supermarket's background, departments, weekly promotions, store hours, and customer enquiries.

> Disclaimer: Created for academic coursework under IMD318. Unless officially authorised, this website does not represent an official commercial portal of Yawata Supermarket.

---

## 2. Team Members & Roles
| Name | Student ID | Primary Responsibilities |
| :--- | :--- | :--- |
| [AMELIA SUSANTI BINTI ABU BAKAR] | [2024227206] | Project Lead, Home Page (index.html), GitHub & Release Coordination |

| [MUHAMMAD KHAIRUL IKHWAN BIN ABDULLAH] | [2024295708] | About Us (pages/about.html), Corporate Identity & Responsive CSS |

| [NURDAMIA' INSYIRAH BINTI JAAFAR] | [2024244682] | Departments (pages/departments.html) & Promotions (pages/promotions.html), Media Optimisation |

| [NUR KHAIRINA DAMIA BINTI MOHAMAD SOPIAN] | [2024237146] | Contact & Store Info (pages/contact.html), Form Validation, JS Enhancement & QA Testing |

---

## 3. Website Structure & Pages
The website consists of five connected HTML5 pages with responsive desktop and mobile layouts:

* **Home (index.html):** Welcome hero banner, featured weekly highlights, quick navigation to key departments, and store operating hours.

* **About Us (pages/about.html):** Company profile, history, vision & mission, and community commitment.

* **Departments (pages/departments.html):** Overview of grocery sections (Fresh Produce, Halal Meat & Seafood, Bakery, Household Essentials) and customer services.

* **Promotions & News (pages/promotions.html):** Seasonal highlights, member deals, and community announcements.

* **Contact & Store Info (pages/contact.html):** Branch location details, opening hours, and an accessible customer enquiry/feedback form.

---

## 4. Key Features & Technical Implementation
* Semantic HTML5 & Accessibility: Logical heading hierarchy, descriptive alt text on product/store imagery, keyboard-navigable menus, and readable colour contrast.

* Responsive CSS3: External stylesheets (css/styles.css) built with Flexbox and CSS Grid for seamless viewing across mobile and desktop screens.

* **Client-Side Enhancement (js/script.js):** Interactive mobile navigation toggle, promotion category filter / FAQ accordion, and client-side form validation feedback.

* Static-Hosting Note: Because this site is hosted on GitHub Pages, the contact form demonstrates proper HTML5 structure and client-side validation only and does not transmit live messages to a backend server.

---

## 5. Folder Structure
`text
├── index.html              # Main landing page
├── pages/
│   ├── about.html          # Supermarket profile & history
│   ├── departments.html    # Product sections & services
│   ├── promotions.html     # Deals & community updates
│   └── contact.html        # Store hours, location & enquiry form
├── css/
│   └── styles.css          # Main external stylesheet & responsive rules
├── js/
│   └── script.js           # Client-side interactivity & validation
├── images/                 # Optimised logos, banners & section photos
├── .gitignore              # Ignored OS/editor files
└── README.md               # Project documentation
