# Tailwind CSS: In-Class Coding Questions

Module: **Mastering Tailwind CSS** (Web Essentials Basics 1 — Lab)

Each question is solved in a single `index.html` file using the Tailwind CSS CDN and Tailwind utility classes only.

## Contents

1. [Build & Debug a Custom-Themed Dashboard Stats Panel](#q1)
2. [Build a Newsletter Signup Section](#q2)
3. [Build a Responsive Navbar with Mobile Menu Toggle](#q3)
4. [Build a Testimonial Card](#q4)

---

<a id="q1"></a>

## 1. Build & Debug a Custom-Themed Dashboard Stats Panel

### Problem Statement

A company dashboard needs a responsive statistics panel to display key business metrics.

Build a responsive dashboard containing three KPI cards: **Revenue**, **Users**, and **Growth**. The layout should adapt to different screen sizes, and the **Growth** value should use a custom brand colour defined using Tailwind's configuration.

### Requirements

- Create a responsive grid containing **three** KPI cards.
- Include the **Tailwind CSS CDN**.
- Use **only Tailwind CSS utility classes** for styling.
- Define a custom colour named **brand** using `tailwind.config` in an inline `<script>`.
- Set the **600** shade of the custom **brand** colour to **#0d9488**.

#### Card Content Requirements

Each card must contain a **label** followed by its corresponding **value** using the exact text below.

##### Card 1

- **Label:** Revenue
- **Value:** $12,400

##### Card 2

- **Label:** Users
- **Value:** 3,204

##### Card 3

- **Label:** Growth
- **Value:** +18%

#### CSS Requirements

- Apply a **gray-100** background colour to the `<body>`.
- Add **padding of 8** to the `<body>`.
- Create a responsive grid with:
  - **1 column** on small screens.
  - **3 columns** on medium screens and larger.
- Add a **gap of 4** between the grid items.
- Center the grid horizontally and limit its maximum width to **4xl**.
- Style each KPI card with:
  - a **white** background,
  - **large rounded corners**,
  - **padding of 6**,
  - a **medium shadow**.
- Increase the shadow when the user hovers over a card.
- Add a **transition** for a smooth hover effect.
- Display each label using:
  - a **small** font size,
  - **gray (700)** text colour.
- Display each value using:
  - an **extra-large (2xl)** font size,
  - **bold** text.
- Display the **Revenue** and **Users** values using the default text colour.
- Display the **Growth** value using the custom **brand-600** text colour.

#### Output Requirements

Display a responsive dashboard containing **three KPI cards**. On smaller screens, the cards should appear in a single column. On medium and larger screens, they should appear side by side in three columns.

---

<a id="q2"></a>

## 2. Build a Newsletter Signup Section

### Problem Statement

A blog wants to grow its subscriber list by encouraging visitors to join its newsletter.

Build a responsive newsletter signup section containing a heading, a short description, an email input field, and a **Subscribe** button. The text and form should appear side by side on larger screens and stack vertically on smaller screens.

### Requirements

- Create a full-width newsletter signup section.
- Include the **Tailwind CSS CDN**.
- Use **only Tailwind CSS utility classes** for styling.

#### Content Requirements

The newsletter section must contain the following content.

##### Text Content

- **Heading:** Stay in the Loop
- **Description:** Get weekly updates, tutorials, and product news directly in your inbox.

##### Form Content

- **Email Placeholder:** Enter your email
- **Button:** Subscribe

#### CSS Requirements

- Apply a **gray-100** background colour to the `<body>`.
- Style the newsletter section with:
  - a **blue-100** background,
  - **padding of 8**.
- Center the section content horizontally and limit its maximum width to **6xl**.
- Arrange the text content and form:
  - **vertically** on small screens,
  - **horizontally** on medium screens and larger.
- Add a **gap of 6** between the text content and the form.
- Display the form:
  - **vertically** on small screens,
  - **horizontally** on medium screens and larger.
- Limit the maximum width of the form to **md**.
- Add a **gap of 3** between the input field and the button.
- Style the heading using:
  - **3xl** font size,
  - **bold** text.
- Display the description using:
  - **top margin of 2**,
  - **gray (600)** text colour.
- Style the email input with:
  - a **gray-300** border,
  - **large rounded corners**,
  - **horizontal padding of 4**,
  - **vertical padding of 2**,
  - a **blue-500** focus ring.
- Style the **Subscribe** button with:
  - a **blue-600** background,
  - **white** text,
  - **large rounded corners**,
  - **horizontal padding of 5**,
  - **vertical padding of 2**.
- Add the following interactive states to the button:
  - a **hover** state,
  - a **focus-visible** state.
- Apply a **transition** with a **duration of 300ms** to the button.

#### Output Requirements

Display a responsive newsletter signup section where the text content and form appear **stacked on smaller screens** and **side by side on medium and larger screens**.

---

<a id="q3"></a>

## 3. Build a Responsive Navbar with Mobile Menu Toggle

### Problem Statement

A company website needs a responsive navigation bar that adapts to different screen sizes.

Build a navigation bar with a brand name on the left and navigation links on the right. On smaller screens, hide the navigation links and display a hamburger menu icon instead.

### Requirements

- Create a full-width navigation bar.
- Include the **Tailwind CSS CDN**.
- Use **only Tailwind CSS utility classes** for styling.

#### Navigation Content Requirements

The navigation bar must contain the following elements.

##### Brand

- **Brand Name:** Brand

##### Navigation Links

- Home
- About
- Contact

##### Mobile Menu

- Display a **hamburger menu icon (☰)**.

#### CSS Requirements

- Style the navigation bar with:
  - a **white** background,
  - **padding of 4**,
  - a **medium shadow**.
- Center the navigation content horizontally and limit its maximum width to **6xl**.
- Arrange the brand and navigation items in a single row with space between them.
- Display the brand name using:
  - **extra-large (xl)** font size,
  - **bold** text.
- Display the navigation links:
  - **horizontally** on **medium** screens and larger,
  - with a **gap of 6** between them.
- Hide the navigation links on screens smaller than **md**.
- Display the hamburger menu icon only on screens smaller than **md**.
- Hide the hamburger menu icon on **md** screens and larger.
- Add a **blue-600** text colour when the user hovers over a navigation link.

#### Output Requirements

Display a responsive navigation bar where:

- The **Brand** appears on the left.
- The navigation links appear on the right on **medium** and larger screens.
- A **hamburger menu icon** replaces the navigation links on smaller screens.

---

<a id="q4"></a>

## 4. Build a Testimonial Card

### Problem Statement

A marketing website wants to showcase positive customer feedback.

Build a centered testimonial card containing a customer profile photo, testimonial quote, customer name, and job role. The card should have a clean design with subtle hover effects.

### Requirements

- Create a centered testimonial card.
- Include the **Tailwind CSS CDN**.
- Use **only Tailwind CSS utility classes** for styling.

#### Card Content Requirements

The testimonial card must contain the following content.

- **Avatar:** Placeholder profile image. 
    Link : `https://placehold.net/avatar.svg `
- **Quote:** "This platform has completely transformed the way our team collaborates and delivers projects."
- **Customer Name:** Jane Doe
- **Role:** Product Manager

#### CSS Requirements

- Apply a **gray-100** background colour to the `<body>`.
- Center the testimonial card both **horizontally** and **vertically** on the page.
- Make the page occupy at least the full height of the viewport.
- Limit the maximum width of the card to **md**.
- Arrange the card content using **Flexbox** or **Grid**, placing the avatar **above or beside** the text.
- Style the card with:
  - a **white** background,
  - **extra-large rounded corners**,
  - **padding of 8**,
  - a **medium shadow**.
- Style the avatar image with:
  - **width of 24**,
  - **height of 24**,
  - a **fully rounded** shape,
  - **object-cover**.
- Display the testimonial quote using:
  - **italic** text,
  - **gray (700)** text colour.
- Display the customer name using:
  - **large (lg)** font size,
  - **bold** text.
- Display the customer role using:
  - **small** font size,
  - **gray (500)** text colour.
- Apply appropriate spacing between the avatar, quote, customer name, and role.
- Increase the shadow when the user hovers over the card.
- Apply a **transition** with a **duration of 300ms** for smooth hover effects.

#### Output Requirements

Display a centered testimonial card containing a customer avatar, testimonial quote, customer name, and job role.

###### Refer to the image below for the expected output.
![Avatr](https://eufiejefslcyrgminhag.supabase.co/storage/v1/object/public/content-assets/editor-images/0a948449-9e2a-438b-9396-c26f8a5d02c6/avatr.jpeg)
