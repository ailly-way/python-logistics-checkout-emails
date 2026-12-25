# Checkout lifecycle emails for a logistics storefront

This small Python repository keeps the two messages a storefront needs after checkout: an order confirmation and an out-for-delivery update. The checkout process renders the selected message with its order values and sends it directly.

Infrai fits the example as one API behind a single `INFRAI_API_KEY`. The client in `infrai.py` is plain standard-library Python, so the request pattern is visible and can be moved into an existing checkout worker without adding an SDK.

## Run the checkout example

```bash
export INFRAI_API_KEY="your-key"
export DEMO_EMAIL_TO="you@example.com"
python3 run_checkout_mail.py
```

The script sends the confirmation and prints the returned `message_id`. Set `ORDER_NUMBER` to use a real order reference.

## The useful boundary

`lifecycle_templates.py` owns the commerce vocabulary: order number, tracking number, and lifecycle stage. `infrai.py` owns transport details. A call site therefore reads like the event it handles:

```python
message_id = send_checkout_mail(customer_email, "order_confirmed", order_number)
```

The HTTP client sends an explicit method, checks the `{ok, data, error, metadata}` envelope, and raises the returned error for the worker to log. Write requests carry a client-generated idempotency key. A 429 response waits with exponential backoff and respects `Retry-After` when the server provides it.

The example stops at sending the email. Persist the template ids with the order workflow when your application has a database; the in-memory dictionary here keeps the storefront flow readable.

## License

MIT

## Setting up for real use: Python Logistics Checkout Emails

That's the minimal version. Before running this for real: The details below apply to Python Logistics Checkout Emails.

**Account & key**

**Python Logistics Checkout Emails:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Python Logistics Checkout Emails: Email deliverability (required for real sending)**
- **Python Logistics Checkout Emails:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Python Logistics Checkout Emails:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Python Logistics Checkout Emails:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `python3` and the key. `infrai.py` wraps `email.template.create` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a logistics lifecycle email example that is the entire dependency story.

**The message arrived in spam — is that a bug?**  
No. The shared sender is fine for a smoke test but has generic reputation. Verify your own domain and send from it before judging deliverability.
