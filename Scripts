/* =====================================================================
   SCRIPT.JS = THE BEHAVIOR (what the page does when people interact)

   JavaScript follows a simple pattern:
     1. FIND an element on the page          (document.querySelector)
     2. LISTEN for an event on it            (.addEventListener("click", ...))
     3. CHANGE something when it happens     (classList, textContent, etc.)

   You rarely need to edit this file to personalize the site.
   It's here so you can see how interactivity works.
   ===================================================================== */


/* ---------- Footer year ----------
   "const" declares a variable that won't be reassigned.
   querySelector("#year") finds the element with id="year" (same selector syntax as CSS).
   textContent sets its text. This keeps the copyright year current automatically. */
const yearSpan = document.querySelector("#year");
yearSpan.textContent = new Date().getFullYear();


/* ---------- Mobile menu ----------
   On click, toggle the "open" class on the menu list.
   toggle() adds the class if missing and removes it if present.
   The CSS rule ".nav-links.open" is what actually shows the menu. */
const menuButton = document.querySelector("#menu-toggle");
const navLinks = document.querySelector("#nav-links");

menuButton.addEventListener("click", () => {
  navLinks.classList.toggle("open");
});

// Close the menu after tapping a link (querySelectorAll returns every match).
document.querySelectorAll("#nav-links a").forEach((link) => {
  link.addEventListener("click", () => navLinks.classList.remove("open"));
});


/* ---------- Dark mode ----------
   We set data-theme="dark" on the <html> element, which triggers the
   [data-theme="dark"] rules in style.css that swap the color variables.
   localStorage saves the choice in the visitor's browser so it's remembered. */
const themeButton = document.querySelector("#theme-toggle");
const root = document.documentElement;   // the <html> element

function applyTheme(theme) {
  root.setAttribute("data-theme", theme);
  themeButton.textContent = theme === "dark" ? "☀️" : "🌙";
}

// On load: use the saved choice, otherwise follow the device's own light/dark setting.
const savedTheme = localStorage.getItem("theme");
const prefersDark = window.matchMedia("(prefers-color-scheme: dark)").matches;
applyTheme(savedTheme || (prefersDark ? "dark" : "light"));

themeButton.addEventListener("click", () => {
  const next = root.getAttribute("data-theme") === "dark" ? "light" : "dark";
  applyTheme(next);
  localStorage.setItem("theme", next);
});


/* ---------- Project filter ----------
   Each button has data-filter="software" (etc.); each card has data-category="software".
   Clicking a button shows only matching cards by adding/removing the "hidden" class.
   Read data attributes in JavaScript with .dataset.filter / .dataset.category. */
const filterButtons = document.querySelectorAll(".filter");
const cards = document.querySelectorAll(".card");

filterButtons.forEach((button) => {
  button.addEventListener("click", () => {
    // Move the "active" highlight to the clicked button.
    filterButtons.forEach((b) => b.classList.remove("active"));
    button.classList.add("active");

    const selected = button.dataset.filter;

    cards.forEach((card) => {
      const matches = selected === "all" || card.dataset.category === selected;
      // toggle(name, true/false) forces the class on or off.
      card.classList.toggle("hidden", !matches);
    });
  });
});
