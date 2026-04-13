# Recommended Architecture (Lightweight SaaS)

## Authentication Flow

- Free analysis: allow one analysis without signup.
- Email code system: send 6-digit codes via email (service like Resend or SendGrid).
- Local storage: store user session tokens in `localStorage` (no database needed for early MVP).
- Rate limiting: track usage with simple `localStorage` counters.

## Monetization Strategy

- Freemium model: 1 free analysis, then pay-per-analysis or subscription.
- Stripe integration: direct payment processing.
- Email marketing: capture emails for future monetization.
