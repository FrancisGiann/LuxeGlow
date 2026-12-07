# LuxeGlow — Astrid Nails & Beauty Bar

LuxeGlow is the salon’s online storefront and appointment workspace, built for
Astrid Nails & Beauty Bar in Lucena City. Guests can explore treatments and
available appointment times, while customers and staff use dedicated spaces
to manage visits and daily salon operations.

![Astrid Nails & Beauty Bar storefront](docs/screenshots/storefront.webp)

## The experience

- **Salon storefront** with treatment details, published customer reviews, salon
  information, FAQs, and direct paths into booking.
- **Appointment booking** with service selection, date and time availability,
  optional staff preference, a final booking review, and explicit confirmation
  before submission. Sign-in is required when a customer submits the booking.
- **Customer workspace** for appointment history, eligible rescheduling and
  cancellation, notifications, profile details, and visit reviews.
- **Staff workspace** for appointment queues and history, service and homepage
  curation, schedule settings, team accounts, and review moderation.

## Tech stack

- **Frontend:** React 19, JavaScript, React Router 7, Tailwind CSS 4
- **Build:** Vite 8
- **Backend:** Supabase Auth, PostgreSQL, row-level security, RPCs, and Edge
  Functions
- **Media:** Cloudinary for staff-managed service images

## Project notes

- [Design system](DESIGN.md)
- [Supabase architecture and data model](database/supabase/README.md)
- [Edge Function responsibilities](supabase/functions/README.md)
