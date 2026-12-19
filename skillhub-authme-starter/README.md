# Skill Hub — paczka startowa

Zawartość:
- `index.html` — strona główna (pakiety coachingowe, proces, FAQ)
- `auth.html` — prosty szablon logowania
- `styles.css` — ciemny motyw

## Uwagi dot. AuthMe i domeny
1. Aby podpiąć własną domenę w AuthMe, musisz być jej zarejestrowanym właścicielem.
2. W Cloudflare dla domeny głównej ustaw rekord `CNAME` wskazujący na `app.authme.cc` (na czas weryfikacji/SSL najlepiej `DNS only` — szara chmurka) i podmień nameservery u rejestratora.
3. Formularz w `auth.html` jest tylko makietą UI — podepnij go pod swoje API lub ustawienia aplikacji AuthMe.
