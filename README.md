# Flight Booking Engine

> One guarantee: **a seat is sold exactly once.**

Two requests reading "one seat left" in the same millisecond that race is
the whole project.

- [x] Oversell is **unrepresentable** : the seat hold is atomic and
      database-enforced
- [x] A declined payment leaves the hold intact, with an audit row
- [x] Abandoned holds are swept
- [x] CI proves the race against **real PostgreSQL** no mocks

Scar tissue: one big transaction once rolled back the FAILED-payment audit
record at the very moment the exception raised - evidence destroyed by the
code recording it. Compensating writes now commit *before* the raise, never
inside it.

**Django · Next.js · PostgreSQL**

Abdelali Saaid · [Portfolio](https://abdelalisaaid.com) ·
[LinkedIn](https://www.linkedin.com/in/abdelali-saaid)
