# Accessible Practice

A self-paced course for therapists on building a practice disabled clients can find, enter, and use. Created by Cort Craven, part of Creative Mode Counseling. Cort is a counselor, not a lawyer; nothing here is legal advice.

Planned address: https://access.creativemodecounseling.com/

## Build

```
pip install -r requirements.txt
python build.py            # builds _site/
python build.py --serve    # builds, then serves at http://localhost:8000
```

Every push to `main` builds and deploys through GitHub Actions. See `PROJECT-GUIDE.md` for how the course is organized.
