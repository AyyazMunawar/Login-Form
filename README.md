# Login Form

A glassmorphism-style login form UI built with pure HTML and CSS — frosted-glass card over a background photo, floating labels, and icon inputs. A learning project from my web development practice series.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Live Demo:** https://ayyaz-login-form.vercel.app

## Screenshot

![Live demo screenshot](https://image.thum.io/get/width/1200/https://ayyaz-login-form.vercel.app/)

## Features

- Frosted-glass login card (`backdrop-filter` blur) over a full-screen background image
- Username and password fields with icons and floating labels
- "Remember me" checkbox and "Forgot Password?" link
- Register prompt for new users
- Proper form semantics: labels, `required`, `autocomplete`, and `method="post"` so credentials never land in the URL
- Visible focus styles, `prefers-reduced-motion` support, and a responsive layout

> Note: this is a front-end UI exercise — there is no backend, so submitting doesn't authenticate anyone.

## Tech Stack

- HTML5
- CSS3 (glassmorphism, transitions)
- Boxicons and the Poppins font (CDN)

## How to Run

```bash
git clone https://github.com/AyyazMunawar/Login-Form.git
cd Login-Form
```

Then open `index.html` in your browser. No build step or server needed.

## Project Structure

```
Login-Form/
├── index.html   # Login form markup
├── style.css    # Glassmorphism styling and responsive rules
└── bg.jpg       # Background photo
```

## What I Learned

- Creating a glassmorphism effect with transparency and `backdrop-filter`
- Floating-label inputs using CSS sibling selectors and transitions
- Form accessibility basics: real labels, autocomplete hints, focus-visible states
- Why login forms must use POST, never GET

## Future Improvements

- Show/hide password toggle
- Client-side validation messages with JavaScript
- Compress the background image for faster loading

## Author

**Ayyaz Munawar** — BSIT student learning web development
GitHub: [@AyyazMunawar](https://github.com/AyyazMunawar)

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).
