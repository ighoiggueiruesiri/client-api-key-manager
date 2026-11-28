# Client API Key Manager

A Django REST API for managing client records and **issuing each client its own API key**. Protected endpoints only answer requests that carry a valid client key.

## Features

- Client CRUD: list, get one, create, update, delete
- **Per-client API keys** generated with `djangorestframework-api-key`, stored hashed
- Protected endpoints using a custom key permission
- Lookups against an external client table that return **JSON or XML**
- Login test endpoint

## Endpoints

| Route | Purpose |
|---|---|
| `clients/`, `client/<id>` | List / get clients |
| `create_client/`, `update_client/<id>`, `delete_client/<id>` | Manage clients |
| `api_key/<client_id>` | Issue an API key for a client |
| `specific_client/` | Key-protected client lookup |
| `check_client_js/`, `check_client_xl/` | Client check, JSON or XML response |
| `login_test/` | Credential check |

## Stack

Python · Django 4.1 · Django REST Framework · djangorestframework-api-key · MySQL · XML (ElementTree)

## Run it locally

```bash
python -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

---

Built by [Iruesiri Igho-Iggue](https://github.com/ighoiggueiruesiri) · [Portfolio](https://www.resourcexity.com/portfolio)
