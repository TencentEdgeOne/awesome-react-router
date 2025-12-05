
# Awesome React Router [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources, libraries, tutorials, and open-source projects for [React Router](https://reactrouter.com/).

React Router is the standard routing library for React. The latest version, **v7**, unifies React Router and Remix, bringing framework-level capabilities like SSR, streaming, and first-class type safety to any React application.

## 📋 Contents

- [Official Resources](#official-resources)
- [Getting Started](#getting-started)
- [Ecosystem & Libraries](#ecosystem--libraries)
  - [File-Based Routing](#file-based-routing)
  - [Type Safety](#type-safety)
  - [Hooks & Utilities](#hooks--utilities)
  - [UI Components](#ui-components)
  - [Integration](#integration)
- [Deployment](#deployment)
  - [Deployment Adapters](#deployment-adapters)
- [Advanced Topics](#advanced-topics)
  - [Code Splitting & Lazy Loading](#code-splitting--lazy-loading)
  - [Authentication & Route Guards](#authentication--route-guards)
  - [Testing](#testing)
- [Learning Resources](#learning-resources)
  - [Tutorials & Articles](#tutorials--articles)
  - [Videos & Talks](#videos--talks)
- [Migration Guides](#migration-guides)
- [Examples & Starter Kits](#examples--starter-kits)
- [Real World Examples](#real-world-examples)
- [Community & Support](#community--support)
- [Contributing](#contributing)

---

## Official Resources

*   [React Router Website](https://reactrouter.com/) - The official documentation, featuring the latest API references and tutorials.
*   [GitHub Repository](https://github.com/remix-run/react-router) - The source code, hosted by the Remix team.
*   [Remix](https://remix.run/) - Remix and React Router have merged in v7. Remix is now effectively React Router v7.
*   [Release Notes](https://github.com/remix-run/react-router/blob/main/packages/react-router/CHANGELOG.md) - Stay up to date with the latest changes.

## Getting Started

*   [Official Tutorial](https://reactrouter.com/start/modes) - The best place to start. Builds a "Contacts" app using the modern Data Router APIs.
*   [W3Schools React Router](https://www.w3schools.com/react/react_router.asp) - A simple, step-by-step introduction for absolute beginners.

## Ecosystem & Libraries

Tools and libraries that extend the functionality of React Router.

### File-Based Routing
*Tools that generate routes based on your file structure, similar to Next.js or Nuxt.*

*   [Generouted](https://github.com/h_arry/generouted) - Generated file-based routing for React Router v6+ (and others). Supports layouts, loaders, and actions.
*   [Vite Plugin Pages](https://github.com/hannoeru/vite-plugin-pages) - File system based routing for Vite, compatible with React Router.

### Type Safety

*   **[React Router v7 Type Safety](https://reactrouter.com/start/framework/type-safety)** - v7 includes first-class type safety for params, loader data, and actions via `typegen`.
*   [typesafe-routes](https://github.com/krrishch/typesafe-routes) - An opinionated library to generate type-safe routes, preventing broken links and invalid parameters.
*   [routes-gen](https://github.com/sandiiarov/routes-gen) - Route path generator for React Router v6 to ensure TypeScript safety.

### Hooks & Utilities

*   [use-query-params](https://github.com/pbeshai/use-query-params) - A library for managing state through URL query parameters.
*   [react-router-hash-link](https://github.com/rafgraph/react-router-hash-link) - Solves the issue of scrolling to hash elements (anchors) on a page when using React Router.
*   [use-react-router-breadcrumbs](https://github.com/icd2k3/use-react-router-breadcrumbs) - A hook that allows you to create automatic breadcrumbs based on your route config.

### UI Components

*   [react-router-tabs](https://www.npmjs.com/package/react-router-tabs) - Tab components linked to React Router routes.
*   [react-breadcrumbs](https://www.npmjs.com/package/react-breadcrumbs) - Automated breadcrumb navigation.
*   [react-navigation-tabs](https://www.npmjs.com/package/react-navigation-tabs) - Mobile-friendly tab navigation (React Native + React Router Native).
*   [react-router-modal](https://www.npmjs.com/package/react-router-modal) - Modal routes (render modals as part of the route hierarchy).
*   [react-router-dropdown](https://www.npmjs.com/package/react-router-dropdown) - Dropdown menus with route links.

### Integration

*   [react-router-bootstrap](https://github.com/react-bootstrap/react-router-bootstrap) - Integration between React Router and React-Bootstrap UI components (LinkContainer).
*   [framer-motion](https://www.framer.com/motion/animate-presence/) - While not a router library, it is the standard for animating route transitions (AnimatePresence) in React Router apps.

## Deployment

### Deployment Adapters
*Deploy React Router v7 applications to various hosting platforms with SSR support.*

*   **[Vercel](https://vercel.com/docs/frameworks/frontend/react-router)** - Deploy to Vercel with edge functions and serverless support.
*   **[Netlify](https://docs.netlify.com/build/frameworks/framework-setup-guides/react-router/)** - Adapter for Netlify with edge functions and serverless deployment.
*   **[Cloudflare Pages](https://developers.cloudflare.com/workers/framework-guides/web-apps/react-router/)** - Deploy to Cloudflare Pages with Workers integration for edge computing.
*   **[EdgeOne Pages](https://pages.edgeone.ai/document/framework-react-router)** - Tencent's edge computing platform for deploying React Router apps globally with low latency.
*   [Node.js](https://reactrouter.com/start/deploying/node) - Deploy to any Node.js hosting environment (AWS, DigitalOcean, etc.).

## Advanced Topics

### Code Splitting & Lazy Loading

*   [React.lazy + Suspense](https://reactjs.org/docs/code-splitting.html#reactlazy) - Built-in React lazy loading for route components.
*   [loadable-components](https://github.com/gregberge/loadable-components) - Advanced code splitting with SSR support.
*   [@loadable/component](https://loadable-components.com/) - Modern replacement for react-loadable, with React Router integration.
*   [react-loadable](https://github.com/jamiebuilds/react-loadable) - Legacy (but still used) code splitting library for React Router.

### Authentication & Route Guards

*   [react-router-guards](https://www.npmjs.com/package/react-router-guards) - Declarative route guards for auth, role-based access, etc.
*   [react-router-auth](https://www.npmjs.com/package/react-router-auth) - Protect routes with authentication checks.
*   [clerk-react-router](https://clerk.com/docs/quickstarts/react-router) - Clerk's auth integration for React Router (user management, SSO).
*   [auth0-react](https://auth0.com/docs/libraries/auth0-react) - Auth0 integration for protected routes in React Router.
*   [next-auth](https://next-auth.js.org/) - Authentication library that works with React Router (and Next.js).

### Testing

*   [@testing-library/jest-dom](https://www.npmjs.com/package/@testing-library/jest-dom) - Test route changes with React Testing Library.
*   [react-router-test-context](https://www.npmjs.com/package/react-router-test-context) - Mock React Router context for unit tests.
*   [msw](https://mswjs.io/) - Mock API responses for routes that fetch data (works with React Router loaders).
*   [cypress-react-router](https://www.npmjs.com/package/cypress-react-router) - Cypress commands for testing React Router navigation.
*   [playwright-react-router](https://playwright.dev/docs/testing-library#react-router) - Test React Router with Playwright's E2E tools.

## Learning Resources

### Tutorials & Articles

*   [Protected Routes in React Router v6](https://www.robinwieruch.de/react-router-private-routes/) - A comprehensive guide by Robin Wieruch on handling authentication and private routes.
*   [Handling 404 Pages](https://ui.dev/react-router-v6-404) - How to create catch-all routes for "Not Found" pages in v6.
*   [Understanding the Data Router](https://remix.run/blog/react-router-v64) - An essential read by the Remix team explaining *why* v6.4 introduced Loaders and Actions.

### Videos & Talks

*   [React Router 7 Tutorial (framework mode)](https://www.youtube.com/watch?v=pw8FAg07kdo&t=2s) - Learn React Router v7 by building an address book app! This tutorial demonstrates core features, from setup and routing strategies to data fetching with loaders and actions.
*   [React Router V7 Tutorial - Routing, Nested Routes, Data Loading, Layouts...](https://www.youtube.com/watch?v=h7MTWLv3xvw) - In this comprehensive tutorial, dive deep into the new features of React Router version 7 and learn how to harness its power as a framework to build robust, data-driven React applications.
*   [React Router 6 – Tutorial for Beginners](https://www.youtube.com/watch?v=59IXY5IDrBA) - Web Dev Simplified provides a crash course on the v6 syntax.
*   [Remixing React Router (React Conf)](https://www.youtube.com/watch?v=95B8mnhhVWQ) - Ryan Florence demonstrates the power of v6.4 Data APIs and how they eliminate "useEffect" waterfalls.

## Migration Guides

*   [Upgrading from v6](https://reactrouter.com/upgrading/v6) - The official guide for upgrading from React Router v6 to v7.
*   [Upgrading from Remix](https://reactrouter.com/upgrading/remix) - The official guide for upgrading from Remix to React Router v7.
*   [Adopting Framework Features](https://reactrouter.com/upgrading/component-routes) - How to incrementally adopt new v7 framework features (SSR, data loading) in existing apps.
*   [Migrating to v6 (Official Guide)](https://reactrouter.com/en/main/upgrading/v5) - The definitive guide for upgrading legacy applications from v5 to v6.
*   [The Complete Guide to React Router v6 Migration](https://ui.dev/react-router-v6) - A detailed breakdown of the breaking changes.

## Examples & Starter Kits

*   [React Router Hybrid Rendering Template](https://github.com/TencentEdgeOne/react-router-mix-render-template) - A comprehensive React Router v7 starter template for EdgeOne Pages, showcasing various rendering modes and full-stack capabilities.
*   [React Router v6 Starter](https://github.com/remix-run/react-router/tree/main/examples/basic) - Official basic example (routes, nested routes, links).
*   [React Router + TypeScript Starter](https://github.com/vercel/next-learn/tree/main/react-foundations/learn-react-router) - Type-safe routing starter.
*   [React Router + Tailwind CSS Starter](https://github.com/tailwindlabs/tailwindcss-examples/tree/main/react-router) - Minimal app with routing and Tailwind.
*   [React Router + Redux Starter](https://github.com/reduxjs/redux-examples/tree/main/react-router) - Integrate React Router with Redux.
*   [Astro + React Router](https://github.com/withastro/astro/tree/main/examples/react-router) - Use React Router in an Astro project (cross-framework).
*   [React Router PWA Starter](https://github.com/cra-template-pwa/cra-template-pwa-typescript) - Progressive Web App with React Router.

## Real World Examples

Open-source projects that demonstrate React Router in production-grade architectures.

*   [Bulletproof React](https://github.com/alan2207/bulletproof-react) - A simple, scalable, and powerful architecture for building React applications. Shows how to organize routes cleanly.
*   [Jira Clone](https://github.com/oldboyxx/jira_clone) - A high-quality clone of Jira using React and React Router.
*   [TakeNote](https://github.com/taniarascia/takenote) - A web-based note-taking app that uses React Router for navigation.

## Community & Support

*   [React Router Discord](https://discord.gg/remix) - Chat with maintainers and other users.
*   [React Router GitHub Discussions](https://github.com/remix-run/react-router/discussions) - Share ideas and get support.
*   [Stack Overflow React Router Tag](https://stackoverflow.com/questions/tagged/react-router) - Ask and answer questions.
*   [Reddit r/reactjs](https://www.reddit.com/r/reactjs/) - Discuss React Router topics.
*   [Twitter #ReactRouter](https://twitter.com/search?q=%23ReactRouter) - Follow latest updates and community discussions.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

1.  Fork the repository.
2.  Create a branch for your edit.
3.  Add your resource to the appropriate section (alphabetical order is preferred).
4.  Submit a Pull Request.

---

## License

This project is licensed under the MIT License - see the <a href="https://opensource.org/licenses/MIT" target="_blank">LICENSE</a> file for details.