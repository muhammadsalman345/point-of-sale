# PointOfSale

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 19.1.7.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Karma](https://karma-runner.github.io) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
src/app/
│
├── core/                        # App-wide singleton logic
│   ├── guards/
│   │   └── auth.guard.ts
│   ├── interceptors/
│   │   ├── token.interceptor.ts
│   │   └── error.interceptor.ts  # Handles API errors globally
│   ├── services/
│   │   ├── auth.service.ts
│   │   ├── user.service.ts
│   │   ├── product.service.ts
│   │   └── order.service.ts
│   ├── models/                  # Shared TypeScript interfaces
│   │   ├── user.model.ts
│   │   ├── product.model.ts
│   │   └── order.model.ts
│   └── core.module.ts
│
├── shared/                      # Reusable UI & utilities
│   ├── components/
│   │   ├── header/
│   │   ├── footer/
│   │   ├── sidebar/
│   │   ├── toast/
│   │   └── modals/               # Confirmation dialogs, forms
│   ├── pipes/
│   ├── directives/
│   ├── utils/                     # Helper functions
│   └── shared.module.ts
│
├── features/
│   ├── auth/
│   │   ├── login/
│   │   ├── signup/
│   │   ├── forgot-password/
│   │   ├── auth-routing.module.ts
│   │   └── auth.module.ts
│   │
│   ├── dashboard/
│   │   ├── dashboard-home/
│   │   ├── dashboard-routing.module.ts
│   │   └── dashboard.module.ts
│   │
│   ├── products/
│   │   ├── product-list/
│   │   ├── product-detail/
│   │   ├── products-routing.module.ts
│   │   └── products.module.ts
│   │
│   ├── orders/
│   │   ├── order-list/
│   │   ├── order-detail/
│   │   ├── orders-routing.module.ts
│   │   └── orders.module.ts
│   │
│   └── reports/
│       ├── sales-report/
│       ├── inventory-report/
│       ├── reports-routing.module.ts
│       └── reports.module.ts
│
├── config/                        # App configuration & environment
│   ├── app.config.ts
│   └── environment.ts
│
├── app-routing.module.ts
├── app.module.ts
└── app.component.ts
