# CinePlex Movie Booking – Deep File-by-File Walkthrough

This guide explains the repository as if you are onboarding and reading each important file in order.

---

## 1) Project root

### `README.md`
- Describes the product as a full-stack movie booking platform.
- Lists core features (browse movies, showtimes, seats, payment, booking history).
- Includes local setup steps for backend (`manage.py`) and frontend (`npm run dev`).

### `CODEBASE_EXPLANATION.md`
- This file.
- Purpose: provide technical orientation, architecture notes, and improvement priorities.

---

## 2) Backend walkthrough (`movie_apis/`)

## `movie_apis/manage.py`
- Standard Django entrypoint for management commands.
- You use this for migrations, local server start, creating superusers, etc.

## `movie_apis/movie_apis/settings.py`
- Django global configuration.
- Controls installed apps, middleware, DB connection, media/static behavior, and third-party settings (e.g., Razorpay keys via environment).
- This is where production-hardening changes usually begin (security, CORS, env split, debug flags).

## `movie_apis/movie_apis/urls.py`
- Main URL router for Django project.
- Includes app-level routes from `api/urls.py`.

## `movie_apis/api/apps.py`
- Registers the Django app config (`api`).

## `movie_apis/api/models.py`
This is your core domain model layer.

### `Movie`
- Fields: name, description, language (`langauge` typo), genre, duration, cast, director, release_date, image, timestamps.
- Represents the catalog entry users browse.

### `Theatre`
- Fields: name, address, contact, timestamps.
- Represents physical venue.

### `Show`
- FK to `Movie` via `related_name='currentshow'`.
- FK to `Theatre`.
- Holds schedule fields (`date`, `time`) and `price`.
- This model is the actual sellable showtime slot.

### `Booking`
- FK to `User`, `Movie`, and `Show`.
- Stores booked seats as a comma-separated `CharField`.
- Stores payment amount and status.
- This is the transaction record.

## `movie_apis/api/serializers.py`
Converts model objects to JSON and validates incoming API payloads.

### `TheatreSerializer`
- Returns theatre basics.

### `ShowSerializer`
- Embeds theatre data (`theatre = TheatreSerializer(read_only=True)`).
- This makes frontend showtime display easier.

### `MovieSerializer`
- Embeds all related shows with `currentshow = ShowSerializer(many=True, read_only=True)`.
- Lets frontend get one movie + all showtimes in one response.

### `BookingSerializer`
- Handles booking creation payload format.

### `UserSerializer`
- Adds write-only password field.
- Uses `set_password()` in `create()` so passwords are hashed properly.

## `movie_apis/api/views.py`
Main REST behavior lives here.

### Read APIs
- `MoviesListView`: all movies ordered by newest.
- `MovieDetailView`: single movie by ID.
- `ShowsListView`: all show objects.

### Write APIs
- `SeatBooking`: creates booking row.
- `UserCreateView`: user registration.

### Auth API
- `CustomAuthToken`: accepts credentials, returns DRF token + user metadata.

### Utility APIs
- `BookedSeatsAPIView`: given movie/theatre/date/time, returns normalized list of already booked seats.
- `BookingHistoryApi`: finds user by email and returns booking history payload.

### Payment API
- `CreateRazorpayOrderAPIView`: creates order via Razorpay SDK using amount in paise.

### AI APIs
- `metaai_recommend`:
  - builds prompt from booking history + unseen movies,
  - calls Meta AI,
  - parses returned JSON IDs,
  - returns serialized movie records.
- `ai_agent_test`:
  - sends user message + memory to LangChain agent,
  - returns assistant reply.

## `movie_apis/api/urls.py`
- Maps route paths to view classes/functions.
- This file currently has import inconsistencies (documented in improvements section).

## `movie_apis/api/tools.py`
- Defines LangChain tool `fetch_movies` for AI agent.
- Tool queries movie + theatre + showtime data and returns formatted rows.
- This is the "database function" the conversational agent can call.

## `movie_apis/api/ai_agent.py`
- Configures HuggingFace endpoint model and wraps it into a LangChain agent.
- Adds strict system prompt requiring JSON-only outputs and restricting supported intent.
- Holds in-memory chat history object.

## `movie_apis/api/tests.py`
- Placeholder test module. Currently minimal and a strong opportunity area.

## `movie_apis/api/migrations/*`
- Schema change history.
- Keep this linear and clean in team workflows.

## `movie_apis/media/*`
- Uploaded/stored movie images for poster rendering.

---

## 3) Frontend walkthrough (`frontend/movie_booking/`)

## `frontend/movie_booking/package.json`
- NPM scripts and dependency manifest for Vite + React app.

## `frontend/movie_booking/vite.config.js`
- Vite build/dev server config.

## `frontend/movie_booking/src/main.jsx`
- React entrypoint; mounts `App`.

## `frontend/movie_booking/src/App.jsx`
Main app shell.

### Responsibilities
- App-wide state: selected movie, showtime, seats, trailer state, errors.
- Initial movies fetch from backend.
- Route definitions for all pages.
- Login and registration handlers.
- Layout composition with `Header`, `Footer`, and central `Routes`.

### Important observation
- API base URLs are hardcoded (`http://127.0.0.1:8000`), which is okay for local dev but not scalable.

## `frontend/movie_booking/src/pages/HomePage.jsx`
- Landing page experience.
- Typically highlights featured/new movies and action buttons.

## `frontend/movie_booking/src/pages/MoviesPage.jsx`
- Catalog listing UI.
- Usually receives movie array from `App.jsx` and renders `MovieCard` components.

## `frontend/movie_booking/src/pages/MovieDetailsPage.jsx`
- Detailed movie view.
- Connects detail page interactions to booking/trailer flows.

## `frontend/movie_booking/src/pages/SeatSelectionPage.jsx`
This is the most transaction-critical UI file.

### What it does
- Builds 10x12 seat map IDs (`A1..J12`).
- Fetches movie details by route param.
- Fetches current user ID from email in local storage.
- Displays showtime buttons from `movie.currentshow`.
- Calls backend for booked seats per selected show.
- Prevents selecting occupied seats.
- Calculates total using selected show price × seat count.
- Loads Razorpay checkout script dynamically.
- Creates backend Razorpay order, opens payment modal.
- On payment success, posts booking to backend.
- Shows e-ticket-style success card.

### Important observation
- A `useEffect` for user lookup runs on every render due to missing dependency array; this causes repeated API calls.

## `frontend/movie_booking/src/pages/BookingHistory.jsx`
- Pulls and displays user booking records.

## `frontend/movie_booking/src/components/Header.jsx`
- Main navigation and page switching controls.

## `frontend/movie_booking/src/components/Footer.jsx`
- Footer layout/content.

## `frontend/movie_booking/src/components/MovieCard.jsx`
- Reusable movie summary card with actions (details/book/trailer).

## `frontend/movie_booking/src/components/LoginForm.jsx`
- Login UI.
- Sends form payload to handler passed from `App.jsx`.

## `frontend/movie_booking/src/components/RegisterForm.jsx`
- Registration UI.
- Reuses handler pattern with registration mode.

## `frontend/movie_booking/src/components/TrailerModal.jsx`
- Modal UI for trailer display.

## `frontend/movie_booking/src/assets/AgentWidget.jsx` and `.css`
- AI assistant widget UI layer.
- Can be expanded with stronger state + structured response rendering.

## Styles (`App.css`, `style.css`, `index.css`)
- Global and component/page styling.
- Includes seat-map and booking visual behavior.

---

## 4) End-to-end request flow (how files connect)

1. App boot: `main.jsx` mounts `App.jsx`.
2. `App.jsx` fetches movie list from `/api/movies/`.
3. User navigates to seat selection route.
4. `SeatSelectionPage.jsx` fetches movie detail `/api/movies/:id/`.
5. User picks showtime.
6. Frontend fetches booked seats from `/api/booked-seats/`.
7. User selects seats and clicks payment.
8. Frontend requests `/api/create-razorpay-order/`.
9. Razorpay success callback posts `/api/seat-booking/`.
10. User can later view `/api/booking-history/?email=...` through booking history page.

---

## 5) Practical codebase improvement suggestions (prioritized)

## A) Correctness and bug fixes (high priority)
1. **Fix URL import issues in `api/urls.py`**
   - Currently imports/uses symbols inconsistently (`meta_ai_response`, `ai_agent_test`).
   - Can cause server start/import errors.

2. **Fix repeated API call loop in `SeatSelectionPage.jsx`**
   - Add dependency array to user lookup effect.
   - This will reduce unnecessary network traffic and re-renders.

3. **Harden booking history/user lookup error handling**
   - `User.objects.get(email=email)` can throw if missing.
   - Return clean 404/400 responses instead of server errors.

## B) API design and maintainability (high priority)
4. **Introduce API versioning + consistent route naming**
   - Example: `/api/v1/movies/`, `/api/v1/bookings/`.

5. **Move hardcoded URLs to env config in frontend**
   - Use `import.meta.env.VITE_API_BASE_URL`.
   - Makes dev/staging/prod deployment manageable.

6. **Normalize seat storage**
   - Current comma-separated string works but is fragile.
   - Better: separate `BookedSeat` model or JSON field with validation.

## C) Security and auth (high priority)
7. **Protect booking APIs with authentication/permissions**
   - `seat-booking` endpoint should generally require authenticated user.

8. **Do not trust client-side user ID/email blindly**
   - Derive user from auth token server-side instead.

9. **Use environment secrets + production-safe settings split**
   - Separate dev/prod settings, enforce secure defaults when DEBUG=False.

## D) Performance and scalability (medium priority)
10. **Optimize queryset patterns**
    - Use proper `select_related` / `prefetch_related` combinations.
    - In AI tools file, reverse relation optimization should be adjusted.

11. **Add pagination for movie/show lists**
    - Future-proofs when catalog grows.

12. **Add caching for mostly-read endpoints**
    - E.g., movie list and showtime list.

## E) Testing and developer experience (medium priority)
13. **Add backend API tests**
    - Start with: auth, movies list/detail, booked-seats, booking create, booking history.

14. **Add frontend integration tests**
    - Cover login, seat selection behavior, payment-order request preconditions.

15. **Add linting + formatting automation**
    - Python: `ruff`/`black`.
    - Frontend: ESLint + Prettier (some already present; enforce in CI).

16. **Add CI pipeline**
    - Run tests + lint on every PR.

## F) Product/UX improvements (nice-to-have)
17. **Show loading and retry states uniformly**
    - Especially seat map, booked seats, booking history.

18. **Improve auth UX**
    - Add persistent session check + route guards (currently scaffolded comments exist).

19. **Booking conflict handling**
    - Revalidate seats server-side atomically before confirming booking to avoid race conditions.

---

## 6) Suggested reading order for a new contributor

1. `README.md`
2. `movie_apis/api/models.py`
3. `movie_apis/api/serializers.py`
4. `movie_apis/api/views.py`
5. `movie_apis/api/urls.py`
6. `frontend/movie_booking/src/App.jsx`
7. `frontend/movie_booking/src/pages/SeatSelectionPage.jsx`
8. `frontend/movie_booking/src/pages/BookingHistory.jsx`
9. `movie_apis/api/ai_agent.py` + `movie_apis/api/tools.py`

This order gives you: data model → API shape → UI wiring → critical booking flow → optional AI extension.
