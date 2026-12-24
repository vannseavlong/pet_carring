# Paw Care (pet_carrying_app)

> **Status: paused** (reviewed 2026-12-24). No new features are planned until the project
> restarts. The code is kept as is. The full status and restart conditions are in
> `docs/PAW_STATUS.md` in the private `backend_paw` repository.

Flutter customer app for the Paw pet-service booking project: sign in, browse and search
shops, view a shop's services and products, and request a booking. Bookings are requests
only; the app takes no payments.

## Run it

Needs Flutter 3.38.4 or newer.

```bash
flutter pub get
flutter run -t lib/main_dev.dart --flavor dev    # local backend on port 3000
flutter analyze
flutter test
```

`test/widget_test.dart` is still Flutter's default counter test and fails, because this app
has no counter. The search screen tests pass.

Flavours, architecture and release signing are described in [CLAUDE.md](./CLAUDE.md).
