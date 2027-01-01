# vue-responsive-navigation-component

## Previw link
- https://vue3-responsive-navigation-component.netlify.app/

## Screenshot
<img width="3840" height="3343" alt="Responsive navigation" src="https://github.com/user-attachments/assets/1a68f4aa-137a-4f61-b752-ade8b4d296ff" />

## Features

- **Responsive Navigation** — Desktop navigation bar and mobile hamburger dropdown menu
- **Scrolled Nav Effect** — Header styling changes on scroll (background and shadow)
- **Smooth Animations** — CSS transitions for nav links and mobile menu open/close
- **Vue Router** — Client-side routing for Home, About, Portfolio, and Contact pages
- **Scrollable Content Pages** — Rich content on About, Portfolio, and Contact pages to demonstrate responsive nav behavior while scrolling

## Project Structure

```
src/
├── App.vue
├── main.js
├── components/
│   └── VNavigation.vue      # Responsive navigation header
├── router/
│   └── index.js             # Vue Router configuration
└── views/
    ├── Home.vue             # Landing page with hero section
    ├── About.vue            # About page with story/mission/values
    ├── Portfolio.vue        # Portfolio page with project grid
    └── Contact.vue          # Contact page with form and details
```

## Project setup

```bash
yarn install
```

### Compiles and hot-reloads for development

```bash
yarn dev
```

### Compiles and minifies for production

```bash
yarn build
```

### Preview production build locally

```bash
yarn preview
```

## Pages

| Path | Name | Description |
|------|------|-------------|
| `/` | Home | Hero section with gradient background and lorem ipsum content |
| `/about` | About | Our Story, Our Mission, and Our Values sections |
| `/portfolio` | Portfolio | Responsive grid of 6 project cards with tags |
| `/contact` | Contact | Contact info, social links, and a demo contact form |

## Tech Stack

- [Vue 3](https://vuejs.org/) — Progressive JavaScript framework
- [Vite](https://vitejs.dev/) — Fast build tool and dev server
- [Vue Router 4](https://router.vuejs.org/) — Official router for Vue 3
- [SCSS](https://sass-lang.com/) — Stylesheet language
- [Font Awesome](https://fontawesome.com/) — Icons (mobile menu toggle)

### Customize configuration

See [Configuration Reference](https://vitejs.dev/config/).
