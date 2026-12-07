# PayGov Integration Reference

[Start here](README.md) | [Secure quickstart](#paygov-secure-quickstart) | [Request fields](#request-fields) | [Support](#support)

The Secure request starts PayGov-hosted checkout; it does not charge a card or confirm payment. Use Secure for new integrations. A short Classic POST compatibility note is retained for existing integrations.

## PayGov Secure Quickstart

Secure uses Microsoft Entra OAuth 2.0 client credentials. Run the following steps on your application's server; keep the client secret and access token out of the payer's browser.

**Working example:** [Run the Node.js QA sample](examples/secure/README.md). Its [checkout code](examples/secure/checkout.mjs) implements the token request, form encoding, and redirect checks below; [server code](examples/secure/server.mjs) shows the browser handoff.

### 1. Obtain Your Setup Values

Use the [setup reference](#endpoints-and-setup-values) and the environment-specific credentials provided by PayGov. Start in QA.

### 2. Acquire an Access Token

POST to the Token URL using `application/x-www-form-urlencoded`. These are illustrative HTTP requests, not executable browser forms. Replace URL labels and placeholders with your provisioned QA values; use a form encoder for every body value.

```http
POST {Token URL}
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id=YOUR_CLIENT_ID&client_secret=URL_ENCODED_CLIENT_SECRET&scope=URL_ENCODED_SCOPE
```

Check that the token request succeeded and returned an `access_token`. Keep it server-side and acquire a valid token before initiating checkout; do not continue after token acquisition fails.

PayGov validates the token's issuer, audience, lifetime, and signature against its Entra configuration. Audience validation is not a guarantee of caller authorization for every `ttid`; use the TID provisioned for your integration.

### Token Expiration and Reacquisition

The client-credentials grant does not issue a refresh token. If your server reuses access tokens, keep them only in a server-side cache and use the lifetime information returned by the token endpoint; request a replacement before the current token expires by repeating the same client-credentials request. Do not assume a fixed token lifetime. This replacement is sometimes called a token refresh, but it is a new client-credentials token acquisition, not a refresh-token exchange. See Microsoft's [client credentials flow guidance](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-client-creds-grant-flow).

The [Node.js example](examples/secure/checkout.mjs) obtains a new token for each checkout and does not cache tokens. Keep the client secret and access token out of the payer's browser and application logs.

### 3. Submit the Payment Request

POST to the Secure QA URL with `application/x-www-form-urlencoded`. Send the token in the **`AccessToken` form field**, not solely in a bearer header, a query string, or JSON.

```http
POST {Secure URL (QA)}
Content-Type: application/x-www-form-urlencoded

AccessToken=URL_ENCODED_ACCESS_TOKEN&ttid=YOUR_TEST_TTID&successURL=URL_ENCODED_HTTPS_RETURN_URL&paymentAmount=YOUR_VALIDATED_AMOUNT&orderToken=YOUR_ORDER_TOKEN
```

Use the [request field reference](#request-fields) for optional values and TID-specific fields. Configure your HTTP client **not to follow this request's redirect automatically**.

### 4. Redirect the Payer to Checkout

The handler passes the request to a database-backed service, receives a `postToken`, and redirects to `/EndUser/PaymentAgency.aspx?ttid=<ttid>&postToken=<guid>`.

Before redirecting the browser:

1. Check for an HTTP redirect with a `Location` header; treat a missing or unexpected response as an error.
2. Resolve a relative `Location` against the Secure endpoint URL.
3. Verify HTTPS, the exact PayGov origin for the selected environment, and the expected `/EndUser/PaymentAgency.aspx` destination with the submitted `ttid` and a GUID `postToken`.
4. Redirect the payer's browser to that verified URL. Never forward the token or client secret, proxy the payment page, or present a location-code/error page as successful checkout initiation.

These are client safeguards confirmed by PayGov, not boundaries the handler enforces on your application. See [payment results](#payment-results) for the next stage.

## Endpoints and Setup Values

| Endpoint | QA | Production |
|----------|----|------------|
| Secure URL | `https://qa-pay.paygov.us/api/securepost.aspx` | `https://pay.paygov.us/api/securepost.aspx` |

Use an HTTPS form-encoded POST. Use QA for development and PayGov-approved test payments.

| Setup value | Purpose |
|-------------|---------|
| Transaction Type ID (`ttid`) | Your assigned payment type and environment; see [what a TTID is](README.md#what-is-a-ttid) |
| Token URL (Secure) | `https://login.microsoftonline.com/60446fdc-fc00-4089-aa2e-d8670a2cc5f7/oauth2/v2.0/token` |
| Scope (Secure) | PayGov-provided resource scope |
| Client ID (Secure) | Your provisioned Entra client identifier |
| Client Secret (Secure) | Your server-side client credential |

Use the existing Token URL unless PayGov supplies different environment-specific configuration. Do not derive scope or credentials from example values.

## Request Fields

These are the documented field names for Secure. Send them in an `application/x-www-form-urlencoded` POST.

| Field | Required for | Value |
|-------|--------------|-------|
| `ttid` | Secure | PayGov-provided integer Transaction Type ID |
| `paymentAmount` | Secure | Payment amount computed and validated by your server |
| `successURL` | Secure | Your HTTPS browser-return URL |
| `AccessToken` | Secure only | Access token obtained server-side |
| `orderToken` | Optional | Your saved order or payment-attempt reference; see [tracking your order](#tracking-your-order-with-ordertoken) |
| `CancelURL` | Optional | Cancellation-return URL stored for downstream processing |
| `FirstName`, `LastName` | Optional | Payer name |
| `Address1`, `City`, `State`, `ZipCode` | Optional | Payer address |
| `Phone`, `Email` | Optional | Payer contact details |
| TID-specific fields | As supplied by PayGov | See [fields for your Transaction Type](FORM_ENTITY_REFERENCE.md) |

**Client safeguards:** validate required values, amounts, and return URLs on a trusted server. The handlers check required-field presence, not non-empty values; invalid `paymentAmount` parsing becomes zero. Decimal parsing uses the server's current culture, so confirm your amount format in QA.

### Tracking Your Order with `orderToken`

`orderToken` is an optional string **your application supplies** to connect the PayGov payment request to an order, invoice, or payment attempt in your own system. PayGov does not generate it for you; the request passes it to storage for downstream processing.

For example, send `orderToken=YOUR_STORED_PAYMENT_REFERENCE` alongside the payment fields. In your application:

1. Create an opaque payment-attempt reference, or use an existing order reference, and save its relationship to your order **before** submitting checkout.
2. Send that saved value as `orderToken`. A UUID is suitable if you save it against the order; a freshly generated value with no saved relationship cannot help you reconcile the payment.
3. If it appears in a browser return, use it only to locate your order. Confirm payment through the authenticated status/report lookup using the correlation instructions supplied by PayGov.

It is not the `ttid` (payment type), `postToken` (PayGov's checkout token), or `AccessToken` (authentication token). It is also **not an idempotency key**: the supplied handlers do not enforce uniqueness or prevent duplicate payment requests when a value is reused.

**Client safeguard:** use a non-sensitive reference, not names, email addresses, card details, or credentials; a downstream browser return or postback may expose it. The initial handlers do not define a guaranteed return-query format.

## Payment Results

### Browser return

The initial Secure and Classic POST handlers store `successURL`, `CancelURL`, and `orderToken` for downstream processing. In the reviewed payment application source, the confirmation page constructs a link to `successURL` that can include `OrderId` and `OrderToken`. Automatic redirection depends on the payment type's configuration; otherwise the payer may need to follow the return link. Other checkout flows may behave differently, and the source alone does not establish a deployed return-query contract. Confirm the behavior for your integration in QA.

For the reviewed confirmation-page path, the following query parameters are constructed. They are not a guarantee of fields, ordering, or formatting for every deployed flow:

| Parameter | Value in the reviewed source |
|-----------|------------------------------|
| `OrderId` | PayGov order ID |
| `TransId` | Payment transaction ID |
| `authcode` | Literal `SUCCESS`; not the gateway authorization code |
| `OrderToken` | The application-supplied order reference, if present in the session |
| `CCNumber` | Card-number value from the payment profile |
| `Amount` | Payment total from the payment profile |
| `CardType` | Card type |
| `FullName` | Cardholder name |
| `Email` | Payer email |
| `ServiceFee` | Service fee from the payment profile |
| `PaymentMethod` | Payment method, with spaces removed |

If the payer closes the browser before returning, your return page may never be reached. Treat return parameters as untrusted, informational correlation values, **not proof of payment**. The reviewed confirmation page also includes payment and payer information in its constructed URL; avoid logging full return URLs and handle any received data securely.

### Server-to-server postback

The reviewed payment application source also contains a separate, configuration-dependent server-to-server form POST to a payment type's configured postback URL. In one credit-card processing path, it can send `orderId`, `orderToken`, and other payment details after an authorized payment is saved, without waiting for the payer's return. This is separate from Classic `PostAPI.aspx`, which starts checkout.

In that reviewed path, the POST body is constructed with these fields:

| Field | Value in the reviewed source |
|-------|------------------------------|
| `orderId` | PayGov order ID |
| `orderToken` | Application-supplied order reference |
| `paymentAmount` | Payment total from the payment profile |
| `ttid` | Transaction Type ID |
| `TransId` | Payment transaction ID |
| `CCNumber` | Masked card-number value passed by this processing path |
| `FullName` | Cardholder name |
| `PaymentMethod` | Literal `CreditCard` |
| `ServiceFee` | Service fee |
| `Email` | Payer email |

These are source-observed fields, not a confirmed contract for all payment methods or deployments. The reviewed code constructs the return query and postback body by string concatenation rather than explicitly encoding each value; confirm parsing and amount formatting with PayGov in QA. Use an opaque, URL-safe `orderToken` and protect any payment or payer data received.

The source does not establish that this postback is enabled for your TID, covers every payment method, authenticates the sender, or guarantees delivery or retries. In that path, later integration processing can still change the payment outcome. Do not mark an invoice paid based solely on a postback. Contact PayGov to confirm availability, configuration, security, payload, and reconciliation for your integration.

### Confirming payment

PayGov's authenticated status/report lookup is authoritative for live payment status. Client access, API availability, documentation, and correlation instructions remain pending; arrange them through PayGov before relying on live results. In particular, confirm how to reconcile your saved `orderToken` when the payer does not return. This reference does not define a status endpoint or guarantee an automated lookup.

The supplied handlers do not establish `postToken` expiry, single-use behavior, or order-token uniqueness.

## Classic POST Compatibility

Classic POST is retained only for existing integrations; use Secure for new integrations. Continue using the endpoint, shared password, and fields provisioned for your integration.

**A password in a browser-submitted form is visible to the user**, even if the form is generated server-side. Never put production credentials in shared HTML or public source control.

The existing QA templates use placeholders and auto-submit a browser form. They are legacy compatibility examples, not Secure templates:

- [Basic form](examples/basic/basic.html)
- [Form with payer details](examples/with-optional-fields/with-customer-info.html)
- [Form with PayGov-supplied fields](examples/with-custom-fields/with-custom-fields.html)

Replace placeholders only in a controlled test environment. Checkout initiation, browser returns, and payment confirmation have the same limits described above.

## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| Token acquisition fails | Entra token response, Token URL, scope, client ID, and client secret; do not submit checkout without a valid token |
| Redirect to `/EndUser/LocationCode.aspx` | Authentication, required fields, and integer `ttid`; this is not a successful checkout redirect |
| Unexpected redirect or no usable `Location` | Stop the handoff; check the response and request with PayGov rather than redirecting to an unverified destination |
| Incorrect amount | Server-side calculation and the decimal format tested in QA |
| Missing TID-specific fields | Use only the assigned names and values; coordinate changes with PayGov |
| Browser returns but payment status is unclear | Use the authenticated status/report lookup, not the browser return |

Authentication/required-field failures redirect to the location-code page rather than structured JSON errors. Storage errors are not shown to use that same failure path. A field-processing error may be logged while checkout continues without the supplied field list; opening checkout does not prove every field was accepted.

Never log client secrets, access tokens, or full credential-bearing requests in your application. PayGov confirms sensitive request values and IdentityModel diagnostics are sanitized before production telemetry storage; that sanitization pipeline is outside the supplied handler source.

## Go-Live Checklist

- [ ] QA credentials and TID-specific fields are provisioned.
- [ ] Required values, amounts, and return URLs are validated server-side.
- [ ] Secure token acquisition, form submission, and verified browser handoff work without exposing credentials.
- [ ] Hosted checkout opens and a PayGov-approved sandbox payment completes.
- [ ] Browser-return and cancellation behavior have been tested for your integration.
- [ ] Authoritative live-status access and order correlation are confirmed with PayGov.
- [ ] Production configuration and applicable merchant responsibilities are confirmed.

## Back-Office Vendor Setup

This is secondary guidance for users configuring an existing payment-vendor integration, not a prerequisite for developers implementing the server-to-server quickstart.

1. Open `Administration > Financial Setup > Payment Vendors`.
2. Select `Add Back Office Vendor` or `Add Portal Vendor`, as appropriate.
3. In `Configure Payment Vendor`, select `PayGov Secure`.
4. Enter Vendor URL, Transaction Type ID, Token URL, Scope, Client ID, and Client Secret using the [setup reference](#endpoints-and-setup-values).

## Support

Use your established PayGov Integration Support channel for provisioning, field changes, diagnostic assistance, and status/report access. Include the environment, TID, and relevant order identifiers when available, but never send client secrets, passwords, access tokens, or card details.

Request PayGov's PCI evidence and merchant-responsibility guidance through the same channel. Hosted checkout and OAuth alone do not guarantee PCI compliance.
