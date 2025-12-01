# Guide to our project setup

## Colors

### Variants
| Variant   | Description |
|-----------|------------|
| var(--dark-2)    | Even darker than dark-1 |
| var(--dark-1)    | Slightly darker than original |
| var(--Original)  | Base color |
| var(--light-1)   | Slightly lighter than original |
| var(--light-2)   | Even lighter than original |

### Color List

| Color Name          | --dark-2 | --dark-1 | Original | --light-1 | --light-2 |
|--------------------|--------|--------|----------|---------|---------|
| `--primary`         |        |        |<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/3aa3fb6e-050e-40f5-9cc8-966367595834" />|         |         |
| `--dark`            |        |        |<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/ebba4093-1a8f-44c8-86c1-1cd38a928d68" />|         |         |
| `--neutral`         |<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/3a316063-0e4f-43e3-8487-e11c49311bd3" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/ee08c07f-0d81-4696-98bc-90c04533736e" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/ea621b0f-a77e-4fe7-ba89-279607d7ec8d" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/d105e9f1-b1cf-4d7e-b324-f0c11e1c5667" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/4a6290d4-c91f-4c10-86ad-0f62edea712a" />|
| `--accent-primary`  |<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/365770ab-296d-46c7-a4a2-bf242f209e83" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/b84a7d14-b679-4360-8c6d-31e6948b4648" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/7ce35ed3-1d54-4407-b054-29849502b296" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/5d1970d4-6ab9-44dc-ad44-9ae2e99df748" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/79f5318d-e947-4458-bb2f-e23f21a0b035" />|
| `--accent-secondary`|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/caa03c2d-9f72-4905-b5e2-aff523bdb47a" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/6418aa76-48c5-4772-9c6b-efc4c07b95fa" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/a96a3a96-3f36-44f9-832e-6425bfca9493" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/eefd0872-e050-4cda-93e0-bfffd6f999ac" />|<img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/afa95a2f-088f-4a3e-bad0-87a1f354488f" />|


[Live demo on CodePen](https://codepen.io/vrsh/pen/emZVWQw)





### Which color for what?
We follow the color scheme of the original [Humanvalues website](https://humanvaluesforsmartercities.nl/) and use the colors in the same way.  

- **`--primary`**: White, mainly used for text on dark backgrounds.  
- **`--dark`**: Black, mainly used for text on light backgrounds.  
- **`--neutral`**: Dark blue, used as the background color in the project filter section. Its variants are used for project cards.  
- **`--accent-primary`**: Used for highlights: hover effects, active states, etc.  
- **`--accent-secondary`**: Used as the background for the header and footer.  


### How to use?

#### Original colors
You can use the original colors anywhere by referencing their custom property name.

#### Variant colors
1. Add the class for the color to the HTML element.  
   The class name matches the custom property: `neutral`, `accent-primary`, `accent-secondary`.  
   Note: `neutral` and `dark` do not have variants.  
2. Use all variants via their variant names, e.g: `var(--dark-1)` or `var(--light-2)`.  

| Variant   | Description |
|-----------|------------|
| --dark-1    | Slightly darker than the original |
| --dark-2    | Even darker |
| --light-1   | Slightly lighter than the original |
| --light-2   | Even lighter |

You can see an example of how it’s used in practice in [this component](https://github.com/fdnd-agency/designingforrecognition/blob/dev/src/lib/components/ProjectCard.svelte).






## Typography
### Headings
We use the `Geomanist` font family.  
For this font, we use the regular, bold, and italic styles.

[Font-Regular.webm](https://github.com/user-attachments/assets/887dccea-dcd6-4e1c-8510-065d56efd9af)

[Font-Bold.webm](https://github.com/user-attachments/assets/432b6274-99aa-4782-968c-20f1124008b0)

[Font-Italic.webm](https://github.com/user-attachments/assets/ad260d2c-859a-46f0-ba82-9b26e9d9685a)

#### Font Family
We use the `Geomanist` font family.  
For this font, we use the regular, bold, and italic styles.

### Font Sizes
The font sizes are made responsive using `clamp()`:

- **`--font-size-primary`**: 18px (not responsive)  
  - Default font size for body text.
- **`--font-size-title-page`**: 48px – 64px  
  - Used for page titles.
- **`--font-size-title-section`**: 36px – 48px  
  - Used for section titles, e.g: filter section title or about section title.
- **`--font-size-title-card`**: 32px – 36px  
  - Used for project card titles.
- **`--font-size-title-paragraph`**: 22px – 28px  
  - Used for paragraph titles on the details page.

### Font Weights
There are only two options:

- **`--font-weight-regular`**: 400 (default)  
  - Used for normal text, This one is used by default.
- **`--font-weight-bold`**: 600  
  - Used for bold text.

### Font Style
To use the italic font in CSS, simply write:
```css
font-style: italic;
```






## Components - Atomic Design
In this project, we work with components following the principles of [Atomic Design](https://atomicdesign.bradfrost.com/chapter-2/).  
We make use of **atoms**, **molecules**, and **organisms**.

### Atoms
Atoms are the smallest UI elements.  
They cannot be broken down further without losing their function.

Examples:
- Buttons  
- Icons  
- Input fields  
- Labels  
- Color variables  
- Font styles  

### Molecules
Molecules are groups of atoms working together as a single functional component.

Examples:
- Search bar (input + button)  
- Form field (label + input + error text)  
- Card header (title + icon)  

### Organisms
Organisms are more complex components made up of multiple molecules and atoms.  
They form distinct sections of the interface.

Examples:
- Navigation bar  
- Footer  
- Project card  
- Filter section  
- Header section  





## Routes
For this project, we use two routes:  
- one for the **home page**,  
- and one **dynamic route** for the details page.

In all `+page.svelte` and `+layout.svelte` files, only components are loaded, no HTML is written directly.  
The CSS in these files is only used for **layout purposes**, not for styling the components themselves.


### How do I load components?

All components are exported through `src/lib/index.js`.  
This makes it easier to import them in any `+page.svelte` or `+layout.svelte` file.

Example export:

```js
export { default as Logo } from './components/Logo.svelte';
```
Logo is the component name.
We keep the exported name the same as the component’s filename (Logo.svelte) for consistency.

### Component Naming Convention
We use PascalCase (also known as UpperCamelCase) for Svelte components:  
Component names always start with a capital letter.  
Each new word also starts with a capital letter.

Examples:
- Logo
- SponsorCarousel
- ProjectCard

### Importing Components
To use a component inside a page or layout, import it in the <script> tag:  
```JS
import { Logo, SponsorCarousel } from '$lib';
```
You can import multiple components on one line by separating them with commas.
This keeps imports clean and avoids repeating $lib in multiple import statements.

### Using Components
Once imported, you can use the component as an HTML-like tag:
```HTML
<Logo />
```

This will render the component inside your +page.svelte or +layout.svelte file.
