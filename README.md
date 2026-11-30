# Znero International — User Manual

Znero is a wholesale SMS switching platform. There are three types of accounts: **Platform Admin** (runs the platform), **Reseller** (buys capacity and sells to their own customers), and **Customer** (sends SMS traffic). Each role sees only the parts of the platform relevant to them.

---

## Logging In & Your Account

Go to the platform URL and sign in with your email and password. If two-factor authentication is enabled on your account, you will be asked for a one-time code after entering your password. Use an authenticator app to get the code.

To change your password at any time, click your avatar in the top-right corner and go to **Change Password**.

To see all active sessions on your account, go to **Settings → Sessions** and revoke any you do not recognise.

---

## Platform Admin

The Platform Admin has full visibility of everything: all customers, all traffic, all providers, all finances, and all system controls.

### Dashboard & Live Monitoring

- **System Status** shows whether the platform services are online and healthy. It refreshes live.
- **NOC & Live TPS** is the real-time network operations view. It shows messages per second, provider connection status (Online/Offline), active SMPP sessions, and a live traffic chart updated every second. Use this to spot problems as they happen.
- **Executive Dashboard** shows platform-wide aggregated traffic, revenue, and margin figures over time.
- **Alert Rules** lets you create threshold-based alerts (e.g. TPS drops below a value, a provider goes offline). Go to **Alerts**, click **New Alert**, choose the metric, set the threshold, and save. Triggered alerts appear under **Incidents**.

### Managing Upstream Providers

Providers are the upstream carriers that actually deliver SMS traffic.

- Go to **Providers** to see all configured providers.
- To add a provider, click **Add Provider**, fill in the provider name, SMPP host/port, system ID, and password, then save. The platform will attempt to bind immediately.
- Each provider entry shows its connection status (Online/Offline), the number of active binds, and TPS. Click a provider to view or edit its settings, coverage, and connection history.
- **Provider Coverage** shows the destination prefixes each provider can deliver to, with their associated buy rates.

### Rate Cards

Rate cards define how much the platform pays for outbound traffic (buy cards) and how much customers are charged (sell cards).

- **Provider Buy Cards** — go to **Rates → Provider Buy Cards**. Click **New Rate Card**, name it, link it to a provider, and add destination rates. Rates can be imported from a spreadsheet using the **Import Center** under Master Data.
- **Customer Sell Cards** — go to **Rates → Customer Sell Cards**. Create a sell card and add per-destination rates. Rates have a Masking or Non-Masking category.
- **Rate Card Assignments** — this is where you link a sell card to a customer. Go to **Rates → Rate Card Assignments**, find the customer, and assign a rate card for Masking and/or Non-Masking traffic.
- **Margin & Deficit Report** shows the spread between what the platform pays and what it charges, per destination and per customer. Use this to spot where the platform is running at a deficit.
- **Rate Calculator & Lookup** — enter a destination number to see which rate applies and what the cost would be.
- **Upcoming Rate Changes** shows all rate card revisions that are scheduled to take effect in the future.

### Routing

The routing engine decides which provider a message is sent through.

- **Route Plans** — go to **Routing → Route Plans**. A route plan is an ordered list of providers for a given destination. Click **New Route Plan**, name it, pick a country, and add providers in priority order. The engine tries each in order and fails over to the next if one is unavailable.
- **Customer Assignments** — go to **Routing → Customer Assignments** to assign a route plan to a specific customer. A customer without an assigned route plan cannot send messages.
- **Routing Rules** let you override routing based on more specific conditions (e.g. sender ID, prefix). Go to **Routing → Routing Rules** to add or edit rules.
- **Route Simulator** — go to **Routing → Route Simulator**, enter a destination number and a customer, and the simulator shows exactly which provider would handle the message and at what cost, without sending anything.
- **Kill Switch** — go to **Routing → Kill Switch** to immediately halt all outbound traffic to a specific provider or country. This is an emergency control. Confirm carefully before activating.

### Customers

- Go to **Customers** to see all customer organisations.
- To create a new customer, click **New Customer**, fill in the organisation name, billing type (Prepaid or Postpaid), and credit settings.
- Click a customer row to open their detail pane. From here you can view and edit their profile, see their SMPP accounts, API keys, assigned rate cards, wallet balance, and connection sessions.
- **SMPP Accounts** — from the customer detail pane, go to the SMPP tab to create a new SMPP account for the customer. Set a system ID and password. The customer uses these credentials to connect their system to the platform SMPP server.
- **API Keys** — from the customer detail pane, go to the API Keys tab to issue an API key the customer can use for HTTP submission.
- **Login as Customer** — if you need to see exactly what a customer sees, click the **Login as Customer** button in the customer detail header. A banner will appear at the top of the screen showing you are in impersonation mode. Click **Back to Admin** in the banner or the top bar to return to your own account.

### Sender IDs

- Go to **Sender IDs** to review all sender ID requests submitted by customers.
- Each request shows the requested sender name, the customer, and the current approval status.
- To approve or reject, click the row and use the action buttons. Approved sender IDs become available to that customer for outbound traffic.

### Wallets & Billing

- **Wallets & Balances** shows the wallet balance for every customer. Balances highlighted in orange are low; those in red are negative or over the credit limit.
- To top up a prepaid wallet, click the wallet row, then click **Add Funds**, enter the amount, and confirm.
- **Invoices & Payments** lists all invoices. Click any invoice to view the line items or mark it as paid.
- **Ledger Reconciliation** shows the full transaction ledger across all customers. Use this to reconcile charges against actual traffic and spot discrepancies.

### Messaging

- **Messages Explorer** shows every individual message that has passed through the platform. Use the **Filter** panel (Status, Destination, Sender ID, Customer, Connection) to narrow the results. Click any row to see the full message record including cost, provider, delivery receipt, and all timestamps.
- **SMPP Sessions** shows all currently active customer SMPP connections, with bind type, TPS, and session count.
- **Queue Backlog** shows messages that are waiting to be dispatched. If the backlog is growing unexpectedly, check provider connectivity in the NOC view.
- **Unmatched DLRs** shows delivery receipts received from providers that could not be matched to an outbound message. This usually indicates timing mismatches or message ID misalignment with the provider.
- **Reconciliation & Settlement** provides a view of traffic volumes against expected delivery receipts for a given period, to verify that all sent messages have been accounted for.

### Inbound Messages

- **Inbound Numbers** lists all long numbers or short codes configured for inbound reception.
- **Inbound Messages** shows messages received on those numbers.

### Access & Tenancy

- **Organizations** shows the full organization tree: platform, resellers, and customers. Click any org to view or edit its details.
- **Users & Invites** shows all users across the platform. To invite a new user, click **Invite User**, enter their email, select their organisation, and assign a role. They receive an invitation email to set their password.
- **Roles & Permissions** lets you view and edit roles. Each role is a named set of permissions. System roles (Super Admin, Org Admin, Maker, Viewer) are built in. You can create custom roles for more granular access control.
- **Audit Logs** is a tamper-proof record of every significant action on the platform (logins, configuration changes, impersonation events, permission changes). Filter by actor, action type, or date range.

### Master Data

- **Countries** and **Operators** are the reference tables for all destinations. Keep these up to date for accurate prefix matching.
- **Number Prefixes** is the routing prefix table that maps number ranges to countries and operators.
- **Import Center** lets you upload spreadsheets to bulk-import prefix tables or rate card data. Download the template, fill it in, and upload.
- **Number Lookup** — enter any phone number to see which country and operator it resolves to, based on the current prefix table.
- **Transform Rules** let you define number normalisation rules (e.g. strip a leading zero, add a country code) that run on every outbound message before routing.

### Settings

- **Settings** (platform-level) contains global configuration such as default billing terms, platform name, and notification settings.
- **Exports** lets you download traffic reports, billing summaries, and audit extracts as CSV files.

---

## Reseller

A Reseller buys capacity from the platform and manages their own set of customers.

### Dashboard

- **Reseller Dashboard** shows aggregated traffic and financial metrics across all customers under your account. You see total messages, delivery rate, revenue, and cost for your subtree only.
- **Customer Dashboard** shows the same breakdown but filtered per customer. Use the customer selector to drill into an individual account.

### Your Customers

- Go to **Customers** to see all customer organisations under your reseller account.
- You can view each customer's SMPP accounts, API keys, wallet balance, and traffic.
- **Login as Customer** — if you need to troubleshoot on behalf of one of your customers, click **Login as Customer** in the customer detail header. A banner will confirm you are viewing as that customer. Click **Back to Admin** to return.

### Rates

- **My Cost Rate Card** — go to **Rates → My Cost Rate Card** to see the rates the platform charges you for each destination.
- **Customer Sell Cards** — go to **Rates → Customer Sell Cards** to set up rate cards for your customers. You set the rates your customers pay; the margin between your cost rate and your sell rate is your earnings.
- **Rate Card Assignments** — assign a sell card to each of your customers under **Rates → Customer Assignments**.
- **Rate Calculator & Lookup** and **Upcoming Rate Changes** are also available to you.

### Wallets & Billing

- **Wallets & Balances** shows the wallet balance for each of your customers. Top up prepaid wallets by clicking the wallet and selecting **Add Funds**.
- **Invoices & Payments** shows invoices for your customers and invoices from the platform to your account.

### Messaging

- **Messages Explorer** shows all traffic from your customers. Filter by customer, destination, status, or sender ID.
- **SMPP Sessions** shows active SMPP connections for your customers.

### Users & Roles

- Go to **Users & Invites** to manage users within your reseller organisation. Invite new users, assign roles, and deactivate accounts as needed.
- Go to **Roles & Permissions** to create custom roles for your organisation if the default roles do not fit your team structure.
- **Audit Logs** shows all actions taken within your organisation.

### Sender IDs

- Go to **Sender IDs** to review and approve sender ID requests submitted by your customers.

---

## Customer

Customers connect to the platform via SMPP or HTTP API to send SMS traffic.

### Dashboard

- **Customer Dashboard** shows your own traffic metrics: messages sent, delivery rate, spend, and balance over time.

### My Rates

- Go to **Rates → My SMS Rates** to see the per-destination rates you are being charged. Masking rates (for Sender IDs) and Non-Masking rates (for numeric senders) are shown separately.

### My Wallet

- Go to **My Wallet** to see your current balance, credit limit (if on postpaid), and recent transactions.
- If your account is prepaid, top-up requests go through your account manager or reseller.
- Low balance will be shown as a warning on your dashboard.

### My Invoices

- Go to **My Invoices** to view and download all invoices issued to your account.

### My Messages

- Go to **My Messages** to search and filter your outbound traffic. You can filter by status (Delivered, Failed, Pending, etc.), destination, sender ID, and date range. Click any row to see full delivery details.

### Connecting via SMPP

Your SMPP credentials (system ID and password) are managed by your account manager or reseller. Use the following details to configure your SMPP client:

- Host and port are provided by your account manager.
- System ID and password are found in the **API & Integration** section of your account.
- Bind type: use `transceiver` for two-way traffic, `transmitter` for outbound only.
- The TPS limit on your account is set by your account manager.

### Connecting via HTTP API

Go to **API & Integration** to view your API keys and the HTTP submission endpoint and format.

### Sender IDs

- Go to **Sender IDs** to view your approved sender names and submit new requests.
- To request a new sender ID, click **New Request**, enter the sender name you want to use, and submit. It will appear as Pending until approved by your account manager or reseller.

### Your Account

- To change your password, click your avatar in the top-right and go to **Change Password**.
- To review your active sessions, go to **Settings → Sessions** and revoke any you do not recognise.
