# Mobproxy Analyzer Web

**A browser dashboard for traffic captured by [MobSafeSuite](https://github.com/Ripzecops/MobSafeSuite).** It reads the traffic log and lists requests that expose sensitive data.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)

<img src="https://github.com/user-attachments/assets/0de56d44-d53b-4531-bbec-1c8b983476fa" alt="Mobproxy Analyzer Web screenshot" width="100%">

<img src="https://github.com/user-attachments/assets/dd327152-0b7d-4001-b2c9-16f03e4983f6" alt="Mobproxy Analyzer Web screenshot" width="100%">


## What it flags

- Unencrypted `http://` requests
- Passwords, API keys and email addresses in request bodies
- Possible card numbers in request bodies

## Run it

```bash
git clone https://github.com/Ripzecops/Mobproxy-analyzer-web.git
cd Mobproxy-analyzer-web
python3 -m venv venv
source venv/bin/activate
pip install flask
mkdir -p logs
cp ../MobSafeSuite/logs/traffic.json logs/
python app.py
```

Open `http://localhost:5000`. The `cp` line assumes MobSafeSuite sits in the folder next to this one.

## Endpoints

| Path | Returns |
|---|---|
| `/` | Dashboard |
| `/analyze` | Alerts as JSON |

This is a local tool that runs in Flask debug mode. Do not expose it to a network. Only analyse traffic you have permission to capture.

## Author

Rifnas IM · [GitHub](https://github.com/Ripzecops) · [LinkedIn](https://www.linkedin.com/in/rifnas-mohd-924990352/)
