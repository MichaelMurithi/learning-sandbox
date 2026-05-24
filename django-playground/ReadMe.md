# Django Playground

Collection of Django projects built to learn server-rendered web development patterns and core framework features.

## Project Map

```mermaid
flowchart TD
	A[django-playground] --> B[comfortCafe]
	A --> C[travelo]
	A --> D[wisdom-pets]
```

## Projects And Focus

| Project | Learning Focus |
| --- | --- |
| `comfortCafe` | Typical CRUD and app-structure fundamentals |
| `travelo` | Multi-page app flow, templates, and user interaction |
| `wisdom-pets` | Content-driven site structure and reusable Django patterns |

## Core Django Concepts Practiced

- Project and app structure.
- URL routing and views.
- Templates and rendering.
- Models and persistence patterns.
- Forms and request handling.
- Admin-driven development basics.

## Typical Local Workflow

Run commands inside a specific project folder:

```bash
python -m venv .venv
.venv\\Scripts\\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

If a project does not include `requirements.txt`, install Django directly for experimentation.

## Learning Flow

```mermaid
flowchart LR
	A[Read Existing App] --> B[Run Server]
	B --> C[Modify Views or Templates]
	C --> D[Add Model Changes]
	D --> E[Retest and Refactor]
```
