# Murshid engineering brief

[Founder profile](https://github.com/moathhajaj) ·
[Product and investor overview](https://github.com/moathhajaj/moathhajaj/blob/main/murshid.md) ·
[Request a technical walkthrough](mailto:moath@murshid.me?subject=Murshid%20technical%20walkthrough)

Murshid is a pre-launch MVP with an Arabic–English mobile app and a separate
web console. The mobile app supports discovery, mentor booking and session
preparation, communities, and event registration. The console supports mentor
review, moderation, catalog curation, and access management.

## Architecture

| Area | Implementation |
| --- | --- |
| Mobile and operator workflows | React Native with Expo for the mobile app and Next.js for the web console. |
| Backend | Supabase Postgres, Auth, Storage, and Edge Functions. Database policies and server-side checks enforce access. |
| Data access and types | Feature modules own data access behind public interfaces. Both apps use TypeScript and consume generated database types. |
| Operator access | Server-side role checks evaluate access when a protected operation is requested. |
| Localization | Parity checks cover shared Arabic and English dictionary keys. |

## Recorded local checks

These results were recorded on **11 September 2026** on the private codebase.

| Check | Recorded result | Scope |
| --- | --- | --- |
| Repository health | 17 checks passed | Workspace structure, feature inventory, and dependency boundaries. |
| Booking and currency | 30 tests passed | Price and time calculations, client-side overlap checks, and formatting. |
| Operator access | 10 tests passed | Missing sessions, denied or revoked roles, lookup failures, and repeated checks with mocked responses. |
| Translation parity | 5 tests passed | Alignment of shared Arabic and English dictionary keys. |

## Release validation

- Test core flows on physical iOS and Android devices in Arabic and English,
  including right-to-left layout and translated copy.
- Check native media and payment flows with their providers, including
  end-to-end validation before enabling live payments.
- Verify authorization against the hosted backend, including operator role
  removal, and complete the release checks before a pilot.

For an implementation walkthrough, email
[moath@murshid.me](mailto:moath@murshid.me?subject=Murshid%20technical%20walkthrough).
