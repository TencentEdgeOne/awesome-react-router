
# Awesome React Router [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources, libraries, tutorials, and open-source projects for [React Router](https://reactrouter.com/).

React Router is the standard routing library for React. The latest version, **v7**, unifies React Router and Remix, bringing framework-level capabilities like SSR, streaming, and first-class type safety to any React application.

## 📋 Contents

- [Official Resources](#official-resources)
- [Ecosystem & Libraries](#ecosystem--libraries)
  - [File-Based Routing](#file-based-routing)
  - [Type Safety](#type-safety)
  - [Deployment Adapters](#deployment-adapters)
  - [Hooks & Utilities](#hooks--utilities)
  - [Integration](#integration)
- [Tutorials & Articles](#tutorials--articles)
  - [Getting Started](#getting-started)
  - [Deep Dives (Data Router, Loaders, Actions)](#deep-dives-data-router-loaders-actions)
  - [Migration (v6 to v7)](#migration-v6-to-v7)
  - [Migration (v5 to v6)](#migration-v5-to-v6)
- [Videos & Talks](#videos--talks)
- [Real World Examples](#real-world-examples)
- [Contributing](#contributing)

---

## Official Resources

*   [React Router Website](https://reactrouter.com/) - The official documentation, featuring the latest API references and tutorials.
*   [GitHub Repository](https://github.com/remix-run/react-router) - The source code, hosted by the Remix team.
*   [Remix](https://remix.run/) - Remix and React Router have merged in v7. Remix is now effectively React Router v7.
*   [Release Notes](https://github.com/remix-run/react-router/blob/main/packages/react-router/CHANGELOG.md) - Stay up to date with the latest changes.

## Ecosystem & Libraries

Tools and libraries that extend the functionality of React Router.

### File-Based Routing
*Tools that generate routes based on your file structure, similar to Next.js or Nuxt.*

*   [Generouted](https://github.com/h_arry/generouted) - Generated file-based routing for React Router v6 (and others). Supports layouts, loaders, and actions.
*   [Vite Plugin Pages](https://github.com/hannoeru/vite-plugin-pages) - File system based routing for Vite, compatible with React Router.

### Type Safety
*   **[React Router v7 Type Safety](https://reactrouter.com/start/framework/type-safety)** - v7 includes first-class type safety for params, loader data, and actions via `typegen`.
*   [typesafe-routes](https://github.com/krrishch/typesafe-routes) - An opinionated library to generate type-safe routes, preventing broken links and invalid parameters.
*   [routes-gen](https://github.com/sandiiarov/routes-gen) - Route path generator for React Router v6 to ensure TypeScript safety.

### Deployment Adapters
*Deploy React Router v7 applications to various hosting platforms with SSR support.*

*   **[Vercel](https://vercel.com/docs/frameworks/frontend/react-router)** - Deploying to Vercel with edge functions and serverless support.
*   **[EdgeOne Pages](https://pages.edgeone.ai/document/framework-react-router)** - This adapter allows React Router to deploy your hybrid or server rendered site to EdgeOne Pages.
*   **[Netlify](https://docs.netlify.com/build/frameworks/framework-setup-guides/react-router/)** - Adapter for Netlify with edge functions and serverless deployment.
*   **[Cloudflare Pages](https://developers.cloudflare.com/workers/framework-guides/web-apps/react-router/)** - Deploy to Cloudflare Pages with Workers integration for edge computing.


### Hooks & Utilities
*   [use-query-params](https://github.com/pbeshai/use-query-params) - A library for managing state through URL query parameters.
    *   *Concept:* Syncs React state with the URL: $State_{React} \leftrightarrow URL_{Query}$.
*   [react-router-hash-link](https://github.com/rafgraph/react-router-hash-link) - Solves the issue of scrolling to hash elements (anchors) on a page when using React Router.
*   [use-react-router-breadcrumbs](https://github.com/icd2k3/use-react-router-breadcrumbs) - A hook that allows you to create automatic breadcrumbs based on your route config.

### Integration
*   [react-router-bootstrap](https://github.com/react-bootstrap/react-router-bootstrap) - Integration between React Router and React-Bootstrap UI components (LinkContainer).
*   [framer-motion](https://www.framer.com/motion/animate-presence/) - While not a router library, it is the standard for animating route transitions (AnimatePresence) in React Router apps.

## Tutorials & Articles

### Getting Started
*   [Official Tutorial](https://reactrouter.com/en/main/start/tutorial) - The best place to start. Builds a "Contacts" app using the modern Data Router APIs.
*   [W3Schools React Router](https://www.w3schools.com/react/react_router.asp) - A simple, step-by-step introduction for absolute beginners.

### Deep Dives (Data Router, Loaders, Actions)
*   [Understanding the Data Router](https://remix.run/blog/react-router-v64) - An essential read by the Remix team explaining *why* v6.4 introduced Loaders and Actions.
*   [Protected Routes in React Router v6](https://www.robinwieruch.de/react-router-private-routes/) - A comprehensive guide by Robin Wieruch on handling authentication and private routes.
*   [Handling 404 Pages](https://ui.dev/react-router-v6-404) - How to create catch-all routes for "Not Found" pages in v6.

### Migration (v6 to v7)
*   [Upgrading from v6](https://reactrouter.com/upgrading/v6) - The official guide for upgrading from React Router v6 to v7.
*   [Adopting Framework Features](https://reactrouter.com/upgrading/component-routes) - How to incrementally adopt new v7 framework features (SSR, data loading) in existing apps.

### Migration (v5 to v6)
*   [Migrating to v6 (Official Guide)](https://reactrouter.com/en/main/upgrading/v5) - The definitive guide for upgrading legacy applications.
*   [The Complete Guide to React Router v6 Migration](https://ui.dev/react-router-v6) - A detailed breakdown of the breaking changes.

## Videos & Talks

*   [Remixing React Router (React Conf)](https://www.youtube.com/watch?v=95B8mnhhVWQ) - Ryan Florence demonstrates the power of v6.4 Data APIs and how they eliminate "useEffect" waterfalls.
*   [React Router v6 in 1 Hour](https://www.youtube.com/watch?v=59IXY5IDrBA) - Web Dev Simplified provides a crash course on the v6 syntax.
*   [Why React Router v6 is a Game Changer](https://www.youtube.com/watch?v=zE9a_qIO6WE) - Michael Jackson (Co-creator) discusses the philosophy behind the rewrite.

## Real World Examples

Open-source projects that demonstrate React Router in production-grade architectures.

*   [Bulletproof React](https://github.com/alan2207/bulletproof-react) - A simple, scalable, and powerful architecture for building React applications. Shows how to organize routes cleanly.
*   [Jira Clone](https://github.com/oldboyxx/jira_clone) - A high-quality clone of Jira using React and React Router.
*   [TakeNote](https://github.com/taniarascia/takenote) - A web-based note-taking app that uses React Router for navigation.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

1.  Fork the repository.
2.  Create a branch for your edit.
3.  Add your resource to the appropriate section (alphabetical order is preferred).
4.  Submit a Pull Request.

---

## License

This project is licensed under the MIT License - see the <a href="https://opensource.org/licenses/MIT" target="_blank">LICENSE</a> file for details.