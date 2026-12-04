# Email

Source: https://docs.cofounder.co/guide/email
Fetched from: https://docs.cofounder.co/llms-full.txt

**Description:** Give the company inboxes, read and send mail, save drafts, email your CRM contacts, use your own mail domain, and send email from your app.

The company gets its own inboxes, and your agent reads threads, replies, and
sends from them. Once the company has its own domain, your agent can also
email your CRM contacts in bulk and send email from your app. The first
inbox on your own domain is free, and each one after it is $2 a month.

Any company member can read mail and drafts and upload attachments. In the
company's support inbox, every member can also send, reply, draft, and
label. When it isn't the default inbox, pass `--resource` with the
`inbox_resource_id` from `support settings get`. In other inboxes, sending,
replying, drafting, and labeling need an admin.

Business-policy checks are rolling out and are not enabled for every company yet.
Where enabled, a saved prohibited business or
unsupported intended use blocks new email sends, including campaign tests.
Ordinary communication from verification-sensitive businesses remains allowed;
ad verification requirements do not apply to routine email. Missing business
information alone does not block email. A business restriction explains how
to correct inaccurate information or contact Support. Existing receipts remain
available.
