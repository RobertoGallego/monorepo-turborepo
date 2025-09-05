# Monorepo Design System

This repository contains a **monorepo setup** for a modern frontend stack, including a **Design System**, **Next.js applications**, and shared **UI components**. The project is structured to enable fast development, isolated component testing, and scalable architecture.

## Project Structure

- `apps/design-system`  
  Hosts **Storybook 9**, showcasing co-located stories from `packages/ui`. Includes fully configured addons like **Docs**, **Actions**, and **Vitest** support.  

- `apps/next-app`  
  A Next.js application consuming the shared UI library (`@repo/ui`) for fast prototyping.  

- `packages/ui`  
  Contains all reusable UI components, written in **TypeScript** and ready for Storybook usage. Stories are co-located with components for simplicity.  

- `packages/eslint-configs`  
  Shared ESLint rules and TypeScript linting configurations for consistent code quality across the monorepo.

---

## Key Features

- **Monorepo with Turborepo:** Easy task orchestration, caching, and building multiple apps/packages.  
- **Design System + Storybook 9:** Isolated component development and documentation.  
- **Next.js integration:** Ready-to-use production-ready frontend applications.  
- **TypeScript support:** Strong typing for UI components and app logic.  
- **Shared ESLint configs:** Unified coding standards across the monorepo.  
- **Co-located stories:** Components and their stories live together for maintainability.  

---
