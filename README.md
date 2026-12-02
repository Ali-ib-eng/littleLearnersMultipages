# 🎓 Little Learners Academy

A pixel-faithful, fully responsive, six-page kindergarten website built from a Figma design using React and TypeScript.

## ✨ Highlights

- **Six pages, one codebase:** Home, About, Academics, Admissions, Student Life, and Contact, routed with React Router.
- **Responsive design:** Built to match the Figma design across desktop, laptop, and mobile screen sizes, with breakpoints at 992px, 768px, and 576px.
- **Built from scratch, without UI libraries:**
  - A reusable slider for testimonials, awards, and the room gallery, with smooth transitions and circular navigation.
  - A filterable gallery (All / Classrooms / Library / ...) managed with a single `useState`.
  - A FAQ accordion animated with CSS.
  - A vertical timeline, a fee table that can be swiped on mobile, and a controlled contact form.
- **Data-driven UI:** Each section renders typed data from `Data.ts` files, so content can be updated without changing JSX.
- **Strict TypeScript:** Typed props, form fields, and icons using `IconType`.
- **Reusable components:** `SectionHeader`, `Badge`, `Slider`, and `BenefitsSection` are reused across pages with different data.

## 🛠 Tech Stack




Category: Framework
Technology: React 19

Category: Language
Technology: TypeScript

Category: Build tool
Technology: Vite

Category: Routing
Technology: React Router

Category: Styling
Technology: CSS Modules and CSS variables

Category: Icons
Technology: react-icons

Category: Deployment
Technology: GitHub Pages


## 🧠 Architecture

text
src/
├── assets/
│   ├── Components/    # Section components, CSS Modules, and data files
│   ├── pages/         # Home, About, Academics, Admissions, StudentLife, and Contact
│   └── interfaces/    # Shared TypeScript types
├── App.tsx            # Application routes
└── main.tsx           # Application entry point


- **Single responsibility:** Each component has a clear responsibility.
- **Reusable components:** Components receive props to avoid duplication. For example, the same component can render different content with `<BenefitsSection {...EXTRACURRICULAR_DATA} />`.
- **Design tokens:** CSS variables define shared values such as page gutters, content width, and backgrounds.

## 🚀 Getting Started

bash
git clone https://github.com/Ali-ib-eng/littleLearnersMultipages.git
cd littleLearnersMultipages
npm install
npm run dev


To create a production build or deploy to GitHub Pages:

bash
npm run build
npm run deploy


## 📚 What I Practiced

- Translating Figma specifications—including spacing, borders, and hard shadows—into precise CSS.
- Designing a reusable, strongly typed component architecture.
- Building interactive UI with `useState`, `useRef`, and `useEffect`.
- Creating responsive layouts with CSS Grid, Flexbox, and media queries.
- Implementing client-side routing and deploying a single-page application to GitHub Pages.

## 👤 Author

**Ali Sliman Ibraheem**  
Final-year Informatics Engineering student specializing in Software Engineering and Information Systems at the University of Latakia. Seeking a Junior Software Engineer or Front-End Developer (React.js) role.

[LinkedIn](https://www.linkedin.com/in/ali-ibraheem-86253b440) · [GitHub](https://github.com/Ali-ib-eng) · [Email](mailto:ali.sliman.ibraheem@gmail.com)

⭐️ If you like this project, please give it a star!