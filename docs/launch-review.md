# Wheelhood launch review — 18 December 2026
Internal drafts only. Do not copy to public/ or deploy until approved. Wrangler serves ./public.

## Privacy notice draft
Wheelhood is developing a vehicle discovery and digital collection service. The preview website does not offer registration or request uploads. Hosting infrastructure may process IP addresses, request metadata and security logs to deliver and protect the site. Before publication confirm operator legal name, contact address, hosting log retention, recipients and overseas processing. If you contact us, we intend to use your message to respond and resolve your enquiry; confirm retention and access controls before enabling contact. You may request access, correction or deletion subject to applicable law; publish a verified contact and complaints process. No promise of zero logging is made.
App-specific notice must separately explain camera/photo permissions, AI provider transfers, metadata stripping, plate/face handling, retention, local versus cloud garage storage, account deletion, age eligibility and any analytics. Verify actual implementation and provider contracts before release. Review Australian Privacy Act applicability and other target-market rules.

## Website terms draft
This preview describes a product in development; features and availability may change. Vehicle recognition and estimated values can be inaccurate and are not professional valuations or safety advice. Digital collectibles do not confer ownership of physical vehicles. Do not trespass, photograph unlawfully or use the app while driving. Respect third-party intellectual property and privacy. Nothing in these terms excludes rights that cannot lawfully be excluded, including applicable Australian Consumer Law rights. Confirm operator identity, governing law, contact and dispute procedure before publication. Separate app terms are required before accounts, purchases or community features launch.

## Early access release gate
Keep registration closed until a real server-side store, explicit purpose-specific consent, privacy notice, validation, abuse controls, least-privilege access, deletion workflow, retention schedule and end-to-end tests are approved. No localStorage-only signup, fake success or collection in logs. Marketing consent must be optional and separately recorded; provide unsubscribe. Test using synthetic addresses only before approval.

## Contact email setup (owner action, not executed)
Cloudflare Email Routing can forward incoming mail for free; it is not a full mailbox or unrestricted outbound sending service. See https://developers.cloudflare.com/email-service/get-started/route-emails/ and https://developers.cloudflare.com/email-service/platform/pricing/ (reviewed 18 December 2026).
1. Review existing MX/SPF records and export DNS settings; do not remove existing mail service or change web records.
2. After explicit DNS approval, open Compute > Email Service > Email Routing and onboard wheelhood.com. Review proposed MX/TXT changes before accepting.
3. Verify an owner-controlled destination inbox; create hello@wheelhood.com forwarding rule. Leave catch-all disabled.
4. Test from a separate mailbox and check spam. Confirm root and www HTTPS still work.
5. Do not advertise the address until verified. Replies from a personal inbox may expose that address; branded outbound mail requires a separately approved sending solution. No paid plan is authorised.
