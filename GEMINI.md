# Project Overview: Spec-Kit Tutorial

This is a Next.js project that serves as a tutorial or demonstration for a development methodology called "Spec-Kit". While the web application itself is a standard starter template, the project's key feature is the structured, specification-driven development workflow enforced by a set of shell scripts and templates located in the `.specify` directory.

The development process is designed to be rigorous and organized, with each new feature being managed in its own branch and having an associated "specification" file.

## Key Technologies

*   **Framework**: [Next.js](https://nextjs.org/) (React)
*   **Language**: [TypeScript](https://www.typescriptlang.org/)
*   **Styling**: [Tailwind CSS](https://tailwindcss.com/)
*   **Linting**: [ESLint](https://eslint.org/)
*   **Workflow**: Custom shell scripts ("Spec-Kit")

## Building and Running the Web Application

The project includes standard npm scripts for managing the Next.js application.

*   **Run development server:**
    ```bash
    npm run dev
    ```
    The application will be available at [http://localhost:3000](http://localhost:3000).

*   **Create a production build:**
    ```bash
    npm run build
    ```

*   **Run production server:**
    ```bash
    npm run start
    ```

*   **Lint the code:**
    ```bash
    npm run lint
    ```

## Development Conventions & Workflow (Spec-Kit)

The core of this project is the "Spec-Kit" development workflow. It standardizes the process of creating new features.

### Creating a New Feature

To start a new feature, use the `create-new-feature.sh` script. This script automates the setup process.

**Usage:**

```bash
./.specify/scripts/bash/create-new-feature.sh "<feature_description>"
```

**Example:**

```bash
./.specify/scripts/bash/create-new-feature.sh "Add a new landing page hero section"
```

This command will:
1.  Generate a descriptive branch name from your description (e.g., `001-add-landing-hero`).
2.  Create and check out the new git branch.
3.  Create a corresponding directory in `specs/` (e.g., `specs/001-add-landing-hero/`).
4.  Copy the `spec-template.md` into the new directory as `spec.md`, which is intended to be filled out with the feature's requirements.

### Development Principles

The `.specify/memory/constitution.md` file contains a template for defining the project's core development principles. While it's not filled out in this project, the template's examples suggest a focus on:
*   Test-Driven Development (TDD)
*   Creating features as standalone, testable libraries
*   Exposing library functionality via CLIs
*   Thorough integration testing
*   Clear versioning and release practices
