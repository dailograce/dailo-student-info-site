# Student Information Website

Activity 2 - Build Your Own Reusable Components (Nuxt + Tailwind CSS)

```bash
npm install
npm run dev
```

## Components (`app/components/`)
| Component | Purpose | Props |
|---|---|---|
| AppHeader.vue | Website navigation | none |
| AppFooter.vue | Website footer | none |
| StudentCard.vue | Displays student information | name, studentId, course, yearLevel, email (optional) |
| InfoCard.vue | Displays a title and description | title, description |
| AppButton.vue | Reusable button | label, color, to (optional) |

Pages: `/` (index.vue) and `/students` (students.vue).
The header and footer are placed once in `app/layouts/default.vue` and used on both pages.
