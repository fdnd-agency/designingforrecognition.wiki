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


## Text
