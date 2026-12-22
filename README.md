# TDSX.MEDIA

This repository contains a Flask social-site project under
`turnegg_flask_user_sidebar_highlight(1)/`.

## Install and run

Install Python 3, then run these commands from the repository root:

```sh
cd 'turnegg_flask_user_sidebar_highlight(1)'
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

The project does not define a separate build step. The current `app.py` has a
Python syntax error in its database setup, so the server will not start until
that issue is fixed.
