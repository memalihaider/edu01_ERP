# ExamPro — Exam Generation & Preparation System

ExamPro is a comprehensive exam generation and preparation system designed for educational institutes. This repository contains the frontend scaffolding, documentation, and TypeScript types to kickstart development with Next.js (App Router), TailwindCSS, and a mock API surface for fast frontend work.

## Table of Contents
1. Project Overview
2. Technology Stack
3. Application Structure
4. User Roles & Permissions
5. Features Breakdown
6. Mock Data Structure
7. Component Architecture
8. Pages Structure
9. API Routes (Mock)
10. Development Roadmap
11. Key Implementation Details

## Project Overview

ExamPro provides role-based portals for Principals (Admin), Teachers, and Students, enabling management of academic operations, automated exam paper generation, and student performance tracking.

## Technology Stack

- Framework: Next.js 14+ (App Router)
- Styling: Tailwind CSS
- Authentication: NextAuth.js (mock for development)
- UI Components: shadcn/ui (or equivalent)
- State Management: Zustand or Context API
- Forms: React Hook Form + Zod
- Tables: TanStack Table
- Charts: Recharts or Chart.js
- File Handling: Custom Excel parser (mock)

## Application Structure

```
exampro-app/
├── app/
│   ├── (public)/
│   │   ├── page.tsx          # Landing page
│   │   ├── features/
│   │   ├── pricing/
│   │   └── contact/
│   ├── (auth)/
│   │   ├── login/
│   │   └── layout.tsx
│   ├── admin/
│   │   ├── dashboard/
│   │   ├── teachers/
│   │   ├── students/
│   │   └── finances/
│   ├── teacher/
│   │   ├── dashboard/
│   │   ├── subjects/
│   │   ├── exam-generator/
│   │   ├── assignments/
│   │   └── announcements/
│   ├── student/
│   │   ├── dashboard/
│   │   ├── exams/
│   │   ├── quizzes/
│   │   └── profile/
│   └── api/ (mock APIs)
├── components/
│   ├── ui/                   # Reusable UI components
│   ├── layout/               # Layout components
│   ├── forms/                # Form components
│   └── role-specific/        # Role-based components
├── lib/
│   ├── auth.ts              # Authentication config
│   ├── utils.ts             # Utility functions
│   └── mock-data.ts         # Mock data generators
├── types/
│   └── index.ts             # TypeScript definitions
└── public/
    └── assets/
```

## User Roles & Permissions

### Principal/Admin
- Full system access
- Teacher management (add, edit, assign subjects)
- Student management (add, view details, upload documents)
- Financial management (fees, salaries)
- Dashboard with analytics
- System configuration

### Teacher
- Subject-specific access
- Student management for assigned classes
- Exam and assignment generation
- Marks upload and management
- Announcements
- Question bank management

### Student
- View assigned exams and quizzes
- Take online quizzes
- View marks and progress
- Access announcements
- Profile management

## Features Breakdown

### Public Features
- Landing Page: Feature showcase, pricing, contact form
- Feature Details: Complete system capabilities
- Contact System: Inquiry form with institute details

### Principal Portal
1. Dashboard: Student/Teacher statistics, financial overview, recent activities
2. Teacher Management: Add/Edit teachers, assign subjects and classes, set roles
3. Student Management: Bulk upload, profiles, document management, attendance
4. Financial Management: Fee structures, salary management, payment tracking

### Teacher Portal
1. Dashboard: Assigned subjects, upcoming exams, student performance
2. Question Bank: Manual add, AI-generated, bulk upload, chapter/topic organization
3. Exam Generation: Topic selection, question types, random selection, templates
4. Assignment & Quiz Management: Create and schedule quizzes, mark submissions

### Student Portal
1. Dashboard: Upcoming exams/quizzes, announcements, performance
2. Exams & Quizzes: View assigned exams, take quizzes, view results
3. Profile: Personal info, academic records, documents

## Mock Data Structure

See `types/index.ts` for comprehensive TypeScript interfaces used across the frontend.

## Component Architecture

Core UI components: Button, Input, Select, Modal, Table, Card, Badge, Alert, Toast; Form components with validation.

Layout components: PublicLayout, DashboardLayout, Sidebar, Header.

Feature components: QuestionBankManager, ExamGenerator, PaperPreview, StudentProfile, FinancialDashboard.

## Pages Structure

Public: `/app/(public)/` with landing, features, contact
Auth: `/app/(auth)/login`
Admin: `/app/admin/*`
Teacher: `/app/teacher/*`
Student: `/app/student/*`

## API Routes (Mock)

Mock API endpoints live under `app/api/mock/` for front-end development without a backend.

Example endpoints:
- `GET/POST /api/mock/auth/login`
- `GET /api/mock/admin/dashboard`
- `GET/POST /api/mock/admin/teachers`
- `GET /api/mock/teacher/questions`
- `POST /api/mock/teacher/exams/generate`
- `GET /api/mock/student/exams`

## Development Roadmap

Phase 1: Foundation (Week 1-2)
- Project setup, UI components, auth mock, public pages, routing

Phase 2: Principal Portal (Week 3-4)
- Admin dashboard, teacher & student management, basic finances

Phase 3: Teacher Portal (Week 5-6)
- Teacher dashboard, question bank, exam generation, assignment system

Phase 4: Advanced Features (Week 7-8)
- Advanced exam generator, template system, AI integration, bulk upload

Phase 5: Student Portal & Polish (Week 9-10)
- Student features, quiz interface, responsive polish, testing

## Key Implementation Details

- Authentication: Role-detection on login, NextAuth.js mock provider for development, role-based route protection
- Exam Generation: Subject/chapter selection, question type selection, manual/random allocation, template customization and preview
- Responsive Design: Mobile-first, accessible components, print-friendly exam papers
- State Management: Global auth state, local form state, context for role data, URL state for multi-step flows

## Next Steps & Suggestions

- Scaffold a Next.js app with Tailwind and shadcn/ui (or Radix + Tailwind) for fast UI development.
- Implement NextAuth.js with a credential provider that uses `app/api/mock/auth/login` in development.
- Build a small mock data generator in `lib/mock-data.ts` to seed the UI during development.
- Add unit tests for critical utilities and core components.

Design guidance: aim for a clean, futuristic UI with generous spacing, soft colors, and clear data visualization for dashboards.

---

Generated on 2025-10-21.
# edu01_ERP
# edu01_ERP
