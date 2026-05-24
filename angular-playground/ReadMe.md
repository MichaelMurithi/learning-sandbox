# Angular Playground

Focused Angular learning projects built over time to practice framework fundamentals and app architecture.

## Project Structure

```mermaid
flowchart TD
    A[angular-playground] --> B[APM]
    A --> C[stock-market]
    A --> D[AngCommerce]
    A --> E[AngularAuth]
    A --> F[ngrx-counter]
    A --> G[youtube-live-clone]
    A --> H[cool-snippets]
```

## Projects And Concepts

| Project | Primary Concepts |
| --- | --- |
| `APM` | Components, services, HTTP, forms, modular structure |
| `stock-market` | Data-driven UI, reusable components, app organization |
| `AngCommerce` | Feature composition, routing, e-commerce style flows |
| `AngularAuth` | Authentication flow, route protection, app state basics |
| `ngrx-counter` | NgRx fundamentals, store/actions/reducers/selectors |
| `youtube-live-clone` | Rich UI composition and larger Angular app structure |
| `cool-snippets` | Reusable examples and quick concept references |

## Learning Goals Covered

- Angular CLI and workspace conventions.
- Component-driven architecture.
- Services and dependency injection.
- Routing and navigation patterns.
- Reactive patterns and state management basics.
- Test-ready project organization.

## Typical Commands

Run these commands inside the target project folder:

```bash
npm install
ng serve
ng test
ng build
```

## Recommended Study Order

```mermaid
flowchart LR
    A[APM] --> B[stock-market]
    B --> C[AngCommerce]
    C --> D[AngularAuth]
    D --> E[ngrx-counter]
    E --> F[youtube-live-clone]
```

## Notes

- Project-level README files contain setup details specific to each app.
- Commits can be used as a timeline of concept progression.

