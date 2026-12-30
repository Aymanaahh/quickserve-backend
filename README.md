# QuickServe Backend

Django REST API for QuickServe, a marketplace connecting customers with
home-service and roadside-assistance providers (water delivery, gas refill,
doorstep car wash, roadside help).

BSCS Final Year Project, Team 17, Fall 2026. Supervisor: Miss Nida Akram.

## Setup

```powershell
python -m venv qsvenv
qsvenv\Scripts\Activate.ps1
cd quickserve
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```