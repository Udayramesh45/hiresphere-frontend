

# HireSphere – Responsive Job Application Portal

## Overview
A clean, responsive job application portal where users can browse jobs, view details, and apply — built with React, TypeScript, and Tailwind CSS using reusable component architecture.

## Pages & Features

### 1. Landing / Home Page
- **Navbar** with logo and navigation links (Home, Dashboard)
- **Hero section** with tagline and search prompt
- **Job Listings Grid** showing job cards in a responsive grid (1 col mobile, 2 col tablet, 3 col desktop)

### 2. Job Card Component (Reusable)
- Displays job title, company name, location, and an "Apply" button
- Used on both Home and Dashboard pages (reusability pattern)

### 3. Job Details & Apply Modal
- Clicking a job card opens a modal with full job description
- **Apply Form** inside the modal with fields: Name, Email, Resume Link
- Client-side validation using Zod (required fields, email format, URL format)
- Success toast notification on submission

### 4. Dashboard Page
- Shows list of jobs the user has "applied to" (stored in local state)
- Each entry shows job title, company, and a mocked application status (Applied / Under Review / Interview)

### 5. Footer
- Simple footer with links and copyright

## Design & Responsiveness
- Mobile-first responsive layout using Tailwind's grid and flexbox utilities
- Works seamlessly on mobile, tablet, and desktop
- Clean, modern UI with the existing shadcn/ui component library

## Architecture
- **Container/Presentational pattern**: JobList handles logic, JobCard is pure UI
- **Single Responsibility**: each component does one thing
- **Props-driven design**: components are configurable and reusable
- **Mock data** from a local JSON file simulating an API response

## Data
- Mock `jobs.json` with ~6-8 sample job listings (id, title, company, location, description, type)
- Applied jobs tracked in React state (persisted in localStorage for demo purposes)

