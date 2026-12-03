# Sign-Up & Sign-In UI

A clean, responsive split-card authentication interface built with HTML and CSS.

## Features

- **Split-Screen Card Layout**: Two-column CSS Grid layout pairing a form panel with a call-to-action welcome panel.
- **Sign-Up & Sign-In Pages**:
  - **Create Account (`sign-in.html`)**: Name, Email, and Password fields with social login buttons (`Facebook`, `Google`, `LinkedIn`) and a link to switch to Sign In.
  - **Sign In (`sign-up.html`)**: Email and Password fields, "Forget your password?" prompt, social login buttons, and a link to switch to Sign Up.
- **Responsive Design**: Automatically stacks into a single-column layout on screens `768px` and below.
- **Smooth Entrance Animation**: Subtle upward fade-in (`reveal`) keyframe animation on card load.
- **Typography**: Styled with the **Montserrat** font via Google Fonts.

## Project Structure

```text
signup page/
├── sign-in.html   # Create Account (Sign Up) page
├── sign-up.html   # Sign In page
└── style.css      # Shared layout, theme (#f0481d), animations, and responsive styles
```

## Getting Started

1. Clone or download this repository.
2. Open `sign-in.html` (Create Account) or `sign-up.html` (Sign In) directly in any web browser.

## Built With

- HTML5
- CSS3 (Grid, Flexbox, Keyframe Animations, Media Queries)
- [Google Fonts – Montserrat](https://fonts.google.com/specimen/Montserrat)
