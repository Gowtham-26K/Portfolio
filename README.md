# Gowtham K — Professional Portfolio

A personal portfolio website built with **HTML5, CSS3, Bootstrap 5, JavaScript, and PHP** to showcase education, experience, technical skills, projects, and a contact form.

---

## Folder Structure & How Everything Works

```text
profile/
├── index.php                               # Main single-page portfolio
├── process_contact.php                     # Contact form POST handler & confirmation page
├── css/
│   └── style.css                           # Custom styles, animations, dark/light theme, responsive rules
├── js/
│   └── script.js                           # Theme toggle, scroll progress, ScrollSpy, reveal animations
├── assets/
│   ├── Gowtham_K_Resume_Combined.pdf       # Resume PDF (currently untracked in Git)
│   └── images/
│       └── profile_avatar_pro.jpeg         # Profile photo (Hero & mobile navbar)
├── favicon.png                             # Site favicon & touch icon
├── .gitignore                              # Ignores OS, IDE, log, and dependency folders
└── README.md                               # This project overview
```

### File-by-File Functionality
- **`index.php`**: Single-page layout using Bootstrap 5.3, FontAwesome 6.4, and Google Fonts (`Inter`). Includes:
  - Fixed navbar with section links, light/dark theme toggle, and a **Download Resume** button.
  - **Hero (`#home`)**: Introduction, CTA buttons, social links (LinkedIn, Email, GitHub), and profile image.
  - **About (`#about`)**: Bio summary, CGPA/project stats, and Education timeline.
  - **Experience (`#experience`)**: 3 experience cards, Leadership & Activities, and Certifications.
  - **Skills (`#skills`)**: Programming/Databases, Web Technologies/Tools, and Soft Skills.
  - **Projects (`#projects`)**: 4 project cards linking to GitHub, Google Sheets, and GitHub Pages.
  - **Contact (`#contact`)**: Contact details and a form that submits via `POST` to `process_contact.php`.
  - **Footer**: Social links and dynamic copyright year via `<?php echo date('Y'); ?>`.
- **`process_contact.php`**: Receives `POST` form data (`name`, `email`, `subject`, `message`), sanitizes it, attempts to send an email via PHP `mail()`, and renders a 5-second auto-redirect confirmation page.
- **`css/style.css`**: Implements CSS custom properties for light/dark themes (`[data-theme="dark"]`), scroll progress bar, card hover/parallax effects, `.reveal` scroll animations, and tablet/mobile responsive breakpoints.
- **`js/script.js`**: Persists theme preference in `localStorage`, runs `IntersectionObserver` for scroll-reveal animations, updates the scroll progress bar and navbar ScrollSpy, and handles smooth scrolling + mobile menu auto-close.

---

## What Is Working

- **UI & Responsive Layout**: All sections (`Home`, `About`, `Experience`, `Skills`, `Projects`, `Contact`, `Footer`) render cleanly across desktop, tablet, and mobile viewports.
- **Light / Dark Theme Toggle**: Persists across page reloads via `localStorage` and applies to both `index.php` and the `process_contact.php` confirmation page.
- **Scroll Effects & Navigation**: Top scroll progress bar, navbar shadow on scroll, active link highlighting (ScrollSpy), smooth anchor scrolling, and mobile menu auto-collapse all function properly.
- **Scroll Reveal Animations**: Elements animate into view via `IntersectionObserver` with an initial load-time fallback for elements already in the viewport.
- **External & Download Links**: LinkedIn, GitHub, email `mailto:`, project links, and the **Download Resume** button (`assets/Gowtham_K_Resume_Combined.pdf`) are wired up.

---

## What Is Not Working / Incomplete

1. **Contact Form Email Delivery & False Success Message (`process_contact.php`)**
   - Uses `@mail(...)` with error suppression and **never checks the return value (`$mail_sent`)**. Even when `mail()` fails (default on local XAMPP without SMTP/sendmail setup, and blocked on many hosts), it still shows *"Message Sent Successfully!"*.
   - Lacks server-side validation for empty fields or invalid email formats.
   - Uses a hardcoded `From: noreply@gowthamk.com` header, which can cause mail servers to reject or flag emails as spam.
2. **Cannot Be Hosted on Static Hosts (e.g., GitHub Pages)**
   - Because the site uses `index.php` and `process_contact.php`, static hosting platforms like GitHub Pages will not run the PHP code. It requires a PHP server (e.g., XAMPP locally or PHP hosting) — or converting `index.php` to `index.html` and using a form service (such as Formspree or EmailJS) for static hosting.
3. **Unused MySQL Stack Claim**
   - The "Professional Portfolio" card in `index.php` lists `PHP` and `MySQL` as its technologies, but no MySQL database or connection is implemented anywhere in the project.
4. **Git Working Tree State (`full-stack` branch)**
   - `assets/resume.pdf` is marked as deleted (unstaged) and `assets/Gowtham_K_Resume_Combined.pdf` is untracked.
