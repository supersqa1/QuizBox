# QuizBox

QuizBox is a teaching app for a beginner Python course. Students create flashcards and quiz questions, then use a real API to explore dictionaries, nested lists, authentication and SQL. See the [original teaching brief](QuizBox-PRD.md) for the plan, including ideas that were not implemented.

A question can be text, true/false or multiple choice. The dashboard separates the current user's questions from the administrator's examples. A useful first lesson is to request the default questions and compare a text answer with a multiple-choice answer containing `options` and `correct` lists.

## Start a fresh local demo

Use Docker with Compose v2. The two Python Flask services and MySQL run in containers. No hosted account or external API key is required. Use a trusted development machine and disposable data only: the Compose file includes development defaults, publishes ports and runs debug servers. Do not enter real passwords or personal information. Debug logs can contain request bodies and keys.

```bash
git clone https://github.com/supersqa1/QuizBox.git
cd QuizBox
docker compose -p quizbox-demo up -d --build
docker compose -p quizbox-demo ps
```

Use a new Compose project name for a fresh database. `quizbox-demo` avoids the original `quizbox` project's volume. The container names and ports are fixed, so do not run two stacks at once. A previously used project name can reuse an existing volume.

1. Wait for the backend to become healthy. Run `curl -fsS http://127.0.0.1:5050/health` and `curl -fsS http://127.0.0.1:5050/setup/status`. An empty installation reports `needs_setup: true`.
2. Visit `http://127.0.0.1:5151/setup` to create the first administrator. [Database initialization](backend/init_db.py) creates the tables, not an administrator or sample questions. `backend/schema.sql` alone is incomplete.
3. Add the optional sample data **once** after setup. The [seed script](backend/populate_default_quizzes.py) normally expects MySQL on host port 3307. This command runs inside the backend container and points it at the internal MySQL service instead:

```bash
docker compose -p quizbox-demo exec -T backend python -c 'import populate_default_quizzes as seed; seed.DB_CONFIG.update(host="mysql", port=3306); seed.populate_default_quizzes()'
curl -fsS http://127.0.0.1:5050/themes
curl -fsS http://127.0.0.1:5050/quizzes/default
```

On a fresh database, expect four sample questions across Geography, Science and Programming. Repeating the seed inserts duplicate questions. Register a second, non-admin user to practice creating private questions. Stop with `docker compose -p quizbox-demo down`; the named MySQL volume persists separately from the source folder.

## API and Postman

Use `http://127.0.0.1:5050` as the API base. The [backend routes](backend/app.py) are authoritative. For protected quiz calls, sign in with a session or supply the `x-api-key` header using the key shown in Settings. Keep it out of Git and screenshots.

| Purpose | Backend route |
| --- | --- |
| First administrator | `GET /setup/status`, `POST /setup` |
| Accounts | `POST /register`, `POST /login`, `GET /me`, `GET /logout` |
| User keys | `GET /me/api-key`, `POST /me/api-key/refresh` |
| Themes and admin examples | `GET /themes`, `GET /quizzes/default` |
| Personal questions | `GET /quizzes`, `POST /quizzes`, `GET /quizzes/<id>` |
| By theme | `GET /themes/<id>/quiz` |

For example, `POST /quizzes` accepts **one question per request**, not an array of questions. Replace `theme_id` with an ID from `GET /themes`:

```json
{
  "quiz_type": "multiple_choice",
  "question_text": "Which are Python collections?",
  "answer_text": {"options": ["list", "tuple", "print"], "correct": ["list", "tuple"]},
  "theme_id": 1
}
```

The frontend serves Swagger UI at `http://127.0.0.1:5151/api/` and a JSON specification at `/api/swagger.json`. Its [documentation handlers](frontend/api_docs.py) are stubs, and their models and paths differ from the running backend. For Postman exercises use the backend routes above, not the generated frontend requests.

## Backend tests

**Use an isolated, disposable MySQL server.** The [test fixtures](backend/tests/conftest.py) drop and recreate `quizbox_test`. They do not just read data. Do not point them at a shared instance. In a throwaway Compose stack, use the internal port and override the application database name:

```bash
docker compose -p quizbox-demo exec -T -e DB_NAME=quizbox_test -e DB_PORT=3306 backend python -m pytest -q tests
```

For a host-side run, create a Python 3.11 virtual environment at the repo root, then install the backend requirements. In a clean shell without inherited `DB_*` variables:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
cd backend
python -m pip install -r requirements.txt
cp -n .env.test.example .env.test
# Fill the two blank values and check the disposable database host and port.
python -m pytest -q tests
```

[`.env.test.example`](backend/.env.test.example) is for host-side pytest, not a Compose override. `DB_PASSWORD` must match the disposable server; generate a new `SECRET_KEY` locally. The application and Compose use separate development defaults. Keep `.env.test` private and outside Docker builds. Browser tests under `frontend/tests/` are separate and need a running application and Selenium.

## Where to resume

The [frontend](frontend/app.py) renders templates and calls the backend at `quizbox-backend:5050`. Start by aligning Swagger with the real routes and testing the create-and-read flow for all three question types. Before any shared deployment, remove sensitive logging, turn off debug mode, replace development credentials and review dependencies and access control.

Recovery check: all 14 backend tests passed on an isolated MySQL 8.0.45 instance. With a fresh schema, the Flask test client created an admin and retrieved four seeded questions and three themes. This did not exercise the browser or the full Compose startup.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.