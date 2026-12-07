# PayGov Developer Portal

Integrate your application with PayGov's hosted checkout. Your application supplies the payment request; the payer enters payment details on PayGov's payment page.

**Use PayGov Secure for new integrations.** Classic POST remains available for existing integrations.

## Choose Your Integration

| Method | Use it for | Start here |
|--------|------------|------------|
| PayGov Secure | New integrations using server-side Microsoft Entra authentication | [Secure quickstart](API_DOCUMENTATION.md#paygov-secure-quickstart) |

**Try working code:** [Secure Node.js example](examples/secure/README.md) - no packages required; runs locally against QA.

## What Is a TTID?

A **Transaction Type ID**, also called a **TID** or **TTID**, is a number PayGov assigns to a configured payment type for your agency. Send it in the `ttid` request field so PayGov knows which payment setup and form to use.

For example, an agency may have one TTID for utility payments and another for permit fees. Each can have different [form fields supplied by PayGov](FORM_ENTITY_REFERENCE.md). Use the TTID provided for your payment type and environment; do not choose your own.

A TTID identifies the **type of payment**, not an individual payment or order. It is not a password or a substitute for authentication.

## Before You Start

Contact PayGov Integration Support through your established support channel to obtain your environment-specific setup values:

- Transaction Type ID (TID), sent as `ttid`.
- Secure authentication details: token URL, scope, client ID, and client secret.
- The exact form fields and requirements supplied for your TID.

Begin in QA. Production access and credentials are provisioned separately.

## How Secure Checkout Works

Your server authenticates and starts checkout; the payer's browser opens PayGov's payment page.

```mermaid
sequenceDiagram
    participant Browser as Payer's browser
    participant Server as Your server
    participant Entra as Microsoft Entra ID
    participant PayGov as PayGov
    Browser->>Server: Start payment
    Server->>Entra: Request token using client credentials
    Entra-->>Server: Access token
    Server->>PayGov: Submit token, ttid, amount, and payment fields
    PayGov-->>Server: Checkout redirect Location
    Server-->>Browser: Redirect to verified PayGov checkout URL
    Browser->>PayGov: Open checkout and enter payment details
```

The client secret and access token stay on the server. Opening the payment page is not confirmation that a payment succeeded.

## Fields Sent by Your Server

A Secure integration sends two form-encoded requests from your server:

| Request | Fields | Purpose |
|---------|--------|---------|
| Entra token request | `grant_type=client_credentials`, `client_id`, `client_secret`, `scope` | Obtain an access token. These values go to the token endpoint, not in the PayGov payment form. |
| Secure payment request | `AccessToken`, `ttid`, `paymentAmount`, `successURL` | Required fields: the server-obtained token, PayGov-assigned Transaction Type ID, server-validated amount, and your HTTPS browser-return URL. |
| Optional payment fields | `orderToken`, `CancelURL`, payer name/address/contact details | Include only the values your integration uses. `orderToken` is your own saved order reference, not an idempotency key. |
| TID-specific fields | Exact names supplied by PayGov for your TID | Field names, required status, and formats vary by TID. Copy the supplied names exactly; do not invent or interpret them. |

Use the [request field reference](API_DOCUMENTATION.md#request-fields) for the complete Secure field list and [your TID's field guide](FORM_ENTITY_REFERENCE.md) for assigned fields. Keep the token and client secret server-side, and calculate and validate payment amounts on a trusted server.

### Variable Data for Your TID

You can submit additional data with each payment request using the fields PayGov supplies for that TID. For example, a utility payment may include an account number, while a permit payment may include a permit number. The values can vary by payment, but the field names, requirements, and formats must match those PayGov provides for the selected TID.

Include those fields alongside the standard fields in the form-encoded Secure request. Do not reuse names from another TID or change their required status; contact PayGov to add or change a field.

## Integration Steps

1. Follow the [Secure quickstart](API_DOCUMENTATION.md#paygov-secure-quickstart) from your application's server.
2. Send the payment request and direct the payer to hosted checkout.
3. Complete a PayGov-approved sandbox payment.
4. Arrange authoritative payment-status access before going live.

### Payment Results

The `successURL` you provide is the payer's return address after checkout. Depending on the payment type's configuration, PayGov may redirect the browser automatically or provide a return link. The return may include your `orderToken`, but it is not proof of payment and may never reach your application if the payer closes the browser.

PayGov's payment application also has a separate, configuration-dependent server-to-server postback that can send payment details, including `orderToken`, without waiting for the browser return. It is not the Classic POST endpoint used to start checkout. Contact PayGov to confirm whether the postback is available for your TID and to agree on its security and delivery behavior; do not treat it alone as final payment confirmation.

The [payment results reference](API_DOCUMENTATION.md#payment-results) lists the fields observed in each path, including order and transaction IDs, amounts, and payer information. These fields are not a guaranteed contract for every deployment; protect the data and confirm the behavior in QA.

Use the authenticated PayGov status/report lookup to confirm live payment status before marking an order paid. Client access, automated lookup availability, and correlation instructions are pending.

## Reference

- [Endpoints and setup values](API_DOCUMENTATION.md#endpoints-and-setup-values)
- [Request fields](API_DOCUMENTATION.md#request-fields)
- [Fields supplied for your TID](FORM_ENTITY_REFERENCE.md)
- [Token expiration and reacquisition](API_DOCUMENTATION.md#token-expiration-and-reacquisition)
- [Troubleshooting](API_DOCUMENTATION.md#troubleshooting)
- [Go-live checklist](API_DOCUMENTATION.md#go-live-checklist)
- [Support and PCI guidance](API_DOCUMENTATION.md#support)

Classic HTML examples remain for existing integrations; they are not Secure integration templates.
