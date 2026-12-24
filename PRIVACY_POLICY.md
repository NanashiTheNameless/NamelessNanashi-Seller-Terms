# Privacy Policy

**Effective date:** December 24, 2026

This policy explains how **NamelessNanashi** ("we," "us") handles information when you buy through [pay.namelessnanashi.dev](https://pay.namelessnanashi.dev), enter a Listed Project, hire us, get support, or contact us. A **Listed Project** is a project shown on our store's Projects page, as defined in our [Terms](TERMS_OF_SERVICE.md#listed-projects). Customers must be at least 18 and meet the age requirements in our [Terms of Service](TERMS_OF_SERVICE.md). Physical orders are US-only unless international shipping is accepted in writing; remote services are available internationally where lawful.

**We never sell customer data, including in a sale of the business. We do not advertise or share customer information for marketing. We do not send marketing emails, except Listed Project updates you requested and confirmed.**

## 1. Information We Collect

Depending on your order or request, we receive:

- **Contact details:** name, email, shipping/billing addresses, optional business name and Discord contact, and phone number where supplied. The store checkout does not ask for a phone number; international shipping requests do.
- **Order records:** items, amounts, invoices, payments/refunds, disputes, fulfillment history, tracking, notes, adjustments, email preferences, and the policy date and exact Git commit recorded for checkout.
- **Messages and materials:** emails, Discord messages, support requests, code, files, schematics, specifications, photographs, videos, and other materials you provide.
- **Request-form details:** request type, items/quantities, purpose, message, email, optional Discord contact, and, for international requests, shipping address and phone.
- **Listed Project entries:** email, Discord user ID, and Discord username, all of which are required to enter even though Discord details are optional elsewhere. We also record the entry's reference, project, level and price, dates, status, accepted policy version, and any fee, refund, and Stripe payment reference.
- **Listed Project update signups:** your email address and whether you confirmed the signup.
- **Security information:** payment risk/check results, request/network information, and records used to enforce promotion limits and customer bans.

Stripe collects checkout contact, address, and payment information. We retrieve customer/order details and fraud-check results after completion, including risk level/score and card-security-code or postal-code check outcomes where available. Full card numbers, expiration dates, and security codes go directly to Stripe's payment form, not our server. Stripe may show us limited card details through its own systems.

Please send only what your order or request needs. Do not send passwords, private keys, full card details, or unrelated sensitive information through email or Discord.

## 2. Where Information Is Stored

- **Stripe** handles payments, including Listed Project confirmation fees, and its customer, transaction, and payment records.
- **Discord** stores messages/files exchanged with us and our bot's private messages to configured owners. Ready-order notifications include the order reference, payment status, recipient/business name, shipping address, email, optional phone/Discord contact, packing items, totals, fraud checks, accepted policy date, and payment-dashboard link where available. Other alerts can include payment failures, authentication results, reviews, refunds, disputes, and fulfillment details. Request notifications include the submitted email, optional Discord contact, items, purpose/message, and international shipping details. Owner command replies can also show customer information. We also receive Listed Project entry notifications and view entries through our bot, so entry details, including contact details, can appear in these messages.
- **Email providers** hold correspondence and attachments. **Resend**, when configured, sends order confirmations/private status links, optional status updates, request confirmations, seller-requested service emails, emails about Listed Project entries, and Listed Project update confirmations and updates. It receives the address and content needed for delivery. Status-email preferences can be changed through the private order-status page.
- **Our US-based order server** stores orders, unpaid checkouts, requests, Listed Project entries and update signups, invoices, fulfillment and security records, policy versions, private status-link records, and email preferences/delivery records. Contact/address details, invoice details, request contents, and notification payloads are encrypted in its database. Notification payloads remain stored after delivery. Queued email content is cleared after successful sending; delivery records remain. The bot separately stores delivery references and grouped payment-failure summaries. Our databases do not retain card numbers, expiration dates, security codes, card brands, or last four digits as payment-card records.
- **Cloudflare** provides network protection and website delivery, processes IP/request information, and supplies bot checks and Web Analytics. These are not used for advertising.

Before payment, we may store an encrypted email supplied for a promotion code or invoice. Checkout expiry releases inventory and unused code reservations; it does not delete the underlying checkout records. Per-person-code checks use keyed hashes of normalized email, street, unit, recipient name, and postal-code information where available. Orders also retain a checkout-network hash. Listed Project entries use keyed hashes of email and Discord ID to detect duplicates, and are checked against customer bans. Customer-ban records use keyed matching hashes and encrypted values/reasons; matching can involve email/domain, name, street address, Discord contact, or network.

**These hashes are pseudonymized personal information, not anonymous data.** They can link records and remain subject to privacy-request controls.

Providers operate their own systems and may retain information independently. See the [Stripe](https://stripe.com/privacy), [Discord](https://discord.com/privacy), [Cloudflare](https://www.cloudflare.com/privacypolicy/), and [Pirate Ship](https://www.pirateship.com/privacy) privacy policies. Email providers also apply their own policies.

## 3. How We Use Information

We use information to prepare quotes, process/fulfill orders, perform agreed work, provide support, assess claims, handle refunds/disputes, send service or safety notices, and maintain necessary business records. We also protect the store, prevent abuse, enforce promotion limits and customer bans, and meet legal duties. We do not send abandoned-checkout marketing messages.

For Listed Projects, we use information to record entries, process confirmation fees and refunds, prevent spam and duplicate entries, and contact you about your entry and the project's availability or cancellation.

**Listed Project update emails are optional and separate from entering.** They start only after you press the link in a confirmation email. Every update includes an unsubscribe link and our postal address.

## 4. When We Share Information

We share information as needed with payment, communication, network, and shipping providers; contractors performing agreed work; professional advisors; and authorities or parties to legal matters where legally required or reasonably necessary for fraud, safety, security, or legal claims. Pirate Ship and the carrier receive shipping information for postage and delivery.

We limit sharing to the relevant purpose. Contractors accessing nonpublic project materials must accept confidentiality/use restrictions. Sharing for these purposes does not authorize a data sale or marketing use.

## 5. Cookies and Browser Storage

Our functional checkout storage includes:

- **`nnos_shopper` cookie:** a random browser identifier lasting 30 days, used to recognize an active checkout. It is secure, inaccessible to page scripts, and sent to our checkout service. The server stores a keyed hash. Separate network controls can also limit simultaneous checkouts.
- **`nnos_open_checkout` local storage:** cart items, checkout ID, selected codes, product labels, status-email preference, and timing for resuming/releasing checkout. Sessions normally last about 35 minutes. The site removes this record when handling completion/release or reading an expired entry; closing a tab does not clear local storage.
- **Invoice attempt session storage:** an identifier for retrying a private invoice payment, normally cleared when the tab/window closes.
- **Private order-status links:** a random access token in the URL, which may remain in browser history or email. Keep it private. The server uses hashed/encrypted token records with expiry and revocation controls.
- **Private Listed Project links:** a token in the URL that lets anyone with the link view the entry and withdraw it. It may remain in browser history or email. Keep it private.
- **Stripe cookies:** set within its payment service under its own policy.

Cloudflare may run bot checks and analytics scripts. We do not use advertising cookies or cross-site marketing tracking. Our rate limiter stores keyed hashes of IPv4 addresses or IPv6 network prefixes; scheduled cleanup removes expired buckets. The separate network hash retained with an order is not removed by that cleanup. Providers may separately process the original IP address.

Browser settings can block storage but may affect checkout. Our no-advertising promise concerns our activities, not every independent platform's practices.

## 6. How Long We Keep Information

**We keep information and materials you voluntarily send us indefinitely unless you request deletion**, subject to applicable law, provider controls, and the Listed Project update signup rules below. This includes contact/order details, requests, emails, Discord messages/notifications, support conversations, code, files, schematics, specifications, photos, videos, and other project materials. Project completion, request closure, or checkout expiry does not automatically delete them.

Business, accounting, tax, warranty, fraud, security, compliance, and dispute records may also be retained as reasonably needed. Technical housekeeping or removal of redundant copies does not mean the associated customer records have been deleted. Indefinite retention does not guarantee that every copy remains available forever.

### Listed Project Records

We keep Listed Project entry details until you ask us to delete them. Withdrawing an entry does not delete them. When we complete a deletion request, we delete your contact details and update signups. The entry's reference, level, dates, and fee records remain without your contact details.

**Asking us to delete the contact details for an active entry withdraws it**, because we could no longer contact you about the project. The [Refund Policy](REFUND_AND_RETURN_POLICY.md#listed-project-confirmation-fees) explains what this means for a confirmation fee.

Update signups are not kept indefinitely. An unconfirmed signup is deleted after 7 days, and unsubscribing deletes that signup.

### Deletion Requests

You may request deletion at any time under Section 8. We verify the request, locate relevant records, and delete information under our control where retention is no longer required or justified by a legal duty, active dispute/investigation, warranty claim, safety matter, or legal claim. We explain any exceptions that apply to your request.

Our review covers server and bot records, notification copies, email, Discord, attachments, working copies, exports, and provider accounts we control. Deleting a message alone does not delete its source record. Some actions require manual follow-up. We track completion and failures without unnecessarily copying the information being deleted.

Restricted backup copies may remain until rotation/deletion is possible; deletion requests are reapplied if data is restored. Providers may independently keep records under their own rules or legal duties. We explain known limits rather than promising deletion from systems outside our control. Pseudonymization alone is not deletion.

## 7. Security and Confidentiality

We use reasonable safeguards, including encrypted customer records on our server, restricted management access, and keyed matching hashes. Discord notifications are ordinary private Discord messages protected by Discord's security, not additional encryption of our own. No system is completely secure.

**Nonpublic customer project materials are confidential.** We use them for agreed work, requested support, or specific legal duties, with access limited to people who need it and are bound by confidentiality. Public release, resale, portfolio use, or reuse of your confidential details for another customer requires separate permission. Protection continues after the engagement while information remains nonpublic. Exceptions cover information lawfully public, already known, independently developed, or lawfully received without a confidentiality duty. Compelled disclosure is limited to what is required, with advance notice where lawful.

If a security incident affects your information, we will notify you as required by applicable law. Report security concerns to [Nanashi@NamelessNanashi.dev](mailto:Nanashi@NamelessNanashi.dev).

## 8. Your Choices and Privacy Requests

Email or Discord us for access, corrections, deletion, or other applicable privacy rights. We may verify identity or an agent's authority using only necessary information. Do not send identity documents unless requested through an appropriate process.

You can withdraw a Listed Project entry through its private link, and stop Listed Project updates at any time through the unsubscribe link in every update. You can also contact us for either.

We acknowledge within **5 business days** and substantively respond within **30 calendar days or one calendar month, whichever is sooner**, subject to shorter legal deadlines. Where GDPR/UK GDPR allows an extension for complexity or request volume, we may take two additional calendar months, explaining why within the original period. We explain any refusal, retained information, and complaint/review options. Requests are normally free; any lawful fee is explained first.

Provider-controlled records may require a separate provider request. There is no data-sale or advertising opt-out to exercise because we do neither.

## 9. Adults Only

We do not sell to or provide services for anyone under 18. If you believe a minor sent us personal information, contact us. We review it, stop any ineligible engagement, and handle deletion and refunds as required by law.

## 10. International Processing and Applicable Rights

We are based in the United States. Information may be processed there or in other provider locations; US-only physical shipping does not mean US-only data processing.

Where EU/EEA or UK restricted-transfer rules apply, we use an applicable adequacy decision or appropriate safeguards, such as EU Standard Contractual Clauses or the UK IDTA/Addendum, with required risk assessment and supplementary protection. We verify that the mechanism covers the processing. We do not claim every provider or our business has a particular certification. Policy acceptance alone does not authorize an unlawful transfer. Contact us for the applicable safeguards or a copy/summary; if safeguards cannot be established, we do not make the transfer.

Where GDPR/UK GDPR applies, NamelessNanashi is the controller for store/order administration. Required processor terms apply to project data handled solely on your instructions. Legal bases include contract/pre-contract steps, legal obligations, proportionate legitimate interests in security/support/legal claims, and consent where required. Consent is the basis for Listed Project update emails, and you can withdraw it at any time by unsubscribing or contacting us. Required details enable fulfillment and Listed Project entries; optional details are identified.

Applicable rights include access, correction, deletion, restriction, objection, portability, and withdrawing consent without affecting prior lawful processing. You may complain to your EU/EEA supervisory authority or the [UK ICO](https://ico.org.uk/make-a-complaint/). Automated checks can refuse checkout or a Listed Project entry, or hold orders for review; contact us for human review of an apparent error or to exercise applicable rights. Any required local representative is appointed and identified before covered processing begins.

## 11. Policy Changes

Updates identify a new effective date. **Each order's information follows the version in effect when you ordered unless you choose the latest version in writing for that order.** **A Listed Project entry's information follows the version you accepted when you entered.** A later purchase uses the version you accept at purchase. We obtain any legally required notice/consent for material changes. Updates never authorize a sale of previously collected customer data.

## 12. Contact

Email: [Nanashi@NamelessNanashi.dev](mailto:Nanashi@NamelessNanashi.dev)\
Discord: `NamelessNanashi` (account ID: `221701506561212416`)

Use email or Discord for routine requests. Postal mail remains available for legally required notices and privacy/warranty requests if your normal communication access has been restricted.

**NamelessNanashi**\
PO Box 163\
Elm Grove WI 53122-0163
