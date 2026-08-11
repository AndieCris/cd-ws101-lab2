# WS101 – Web Systems and Technologies 1

## Week 2 Laboratory: Typed React Components

---

## 1. Laboratory Objectives

By the end of this lab, students should be able to:

1. Create functional components with typed props.
2. Build reusable UI components (ProfileCard, Button, Input).
3. Compose components with typed children.
4. Build a registration form with fully typed state.
5. Style components using CSS modules or inline styles.
6. Catch type errors at compile time with TypeScript.

---

## 2. Prerequisites

- Completed Week 1 lab (Vite + TypeScript project)
- Familiarity with React functional components
- Basic CSS knowledge

---

## 3. Laboratory Tasks

### Task 1: Scaffold the Project

Start from your Week 1 project (or create a fresh one):

```bash
npm create vite@latest ws101-lab2 -- --template react-ts
cd ws101-lab2
npm install
npm run dev
```

Clean up src/App.tsx and src/App.css.

---

### Task 2: Typed Button Component

Create src/components/Button.tsx:

```typescript
interface ButtonProps {
  label: string
  variant?: "primary" | "secondary" | "danger"
  disabled?: boolean
  onClick: () => void
}
```

---

### Task 3: Typed Input Component

Create src/components/Input.tsx:

```typescript
interface InputProps {
  label: string
  name: string
  type?: "text" | "email" | "password" | "number"
  value: string | number
  placeholder?: string
  error?: string
  onChange: (e: React.ChangeEvent<HTMLInputElement>) => void
}
```

---

### Task 4: Typed ProfileCard Component

Create src/components/ProfileCard.tsx:

```typescript
interface ProfileCardProps {
  name: string
  course: string
  year: number
  avatarUrl?: string
  children?: React.ReactNode
}
```

---

### Task 5: Build a Registration Form

Create src/components/RegistrationForm.tsx:

```typescript
interface RegistrationData {
  fullName: string
  email: string
  password: string
  confirmPassword: string
}
```

---

### Task 6: Compose Everything in App.tsx

Render the ProfileCard and RegistrationForm in App.tsx.

---

### Task 7: Verify Type Safety

Run the type checker:

```bash
npx tsc --noEmit
```

Expected: Zero errors in the final code.

---

### Task 8: Submit to GitHub

```bash
git init
git add .
git commit -m "Week 2 Lab — Typed React Components"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ws101-lab2.git
git push -u origin main
```

---

## 4. Laboratory Output

Submit the following:

1. GitHub repository link
2. Screenshot of the app running in the browser
3. Screenshot of npx tsc --noEmit showing zero type errors
4. Brief reflection on how TypeScript helped catch mistakes

---

## 5. Notes / Tips

- Define interface ComponentNameProps right above each component
- Use React.CSSProperties for inline style objects
- Use optional props (?) for values with sensible defaults
- children is always typed as React.ReactNode
- Run npx tsc --noEmit after every component to catch errors early

---

## End of Week 2 Laboratory

> A typed component is a self-documenting, self-validating building block. Compose with confidence.
