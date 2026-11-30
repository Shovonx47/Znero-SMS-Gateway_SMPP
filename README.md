# Znero International — User Manual

There are three roles on this platform: **Platform Admin**, **Reseller**, and **Customer**. Find your role below and follow the steps for whatever you need to do.

---

## Signing In

1. Open the platform in your browser.
2. Enter your email and password, then click **Sign In**.
3. If two-factor authentication is enabled, open your authenticator app, copy the 6-digit code, and enter it.
4. You will land on your dashboard.

**To change your password:** click your avatar in the top-right corner → **Change Password** → enter your current password, then your new one, and confirm.

**To see or revoke your active sessions:** go to **Settings → Sessions**. Click **Revoke** next to any session you do not recognise.

---

---

# Platform Admin

---

## Monitoring the Platform in Real Time

**To watch live traffic and provider health:**
1. Go to **NOC & Live TPS** in the left sidebar under Analytics.
2. The page shows messages per second, each provider's Online/Offline status, active SMPP session counts, and a live traffic chart updating every second.
3. If a provider shows Offline, go to **Providers** to investigate the connection.

**To check if platform services are running:**
1. Go to **System Status** in the sidebar under Platform Core.
2. Each service shows green (healthy) or red (down). No action is needed if everything is green.

**To review overall platform performance (revenue, volume, delivery rate):**
1. Go to **Executive Dashboard** under Analytics.
2. Use the date range picker at the top to change the period.

---

## Setting Up a New Upstream Provider

1. Go to **Providers** in the sidebar under Upstream Suppliers.
2. Click **Add Provider**.
3. Fill in the provider name, SMPP host, port, system ID, and password.
4. Set the maximum TPS and number of binds allowed.
5. Click **Save**. The platform will attempt to connect immediately. The status will show **Online** once the bind succeeds.
6. To add the destinations this provider can reach, go to **Provider Coverage**, find the provider, and add the country/prefix entries with their buy rates.

**To edit or disable a provider:** click the provider row → edit the fields you need → click **Save**. To disable, toggle the provider status to Off.

---

## Creating a Rate Card for a Provider (Buy Card)

1. Go to **Rates → Provider Buy Cards**.
2. Click **New Rate Card**.
3. Give the card a name and select the provider it belongs to.
4. Add rates row by row: pick the destination country/prefix, enter the rate per message, and select Masking or Non-Masking.
5. To add many rates at once, go to **Master Data → Import Center**, download the rate card template, fill it in, and upload it. The rates will be attached to the card.
6. Click **Save**.

---

## Creating a Rate Card to Charge Customers (Sell Card)

1. Go to **Rates → Customer Sell Cards**.
2. Click **New Rate Card**.
3. Name the card and add destination rates, same as above. These are the prices your customers will pay.
4. Click **Save**.

**To see upcoming rate changes on any card:** go to **Rates → Upcoming Rate Changes**.

**To simulate what a specific message would cost:** go to **Rates → Rate Calculator & Lookup**, enter the destination number and choose the customer, and the platform shows which rate applies and the exact cost.

---

## Assigning a Rate Card to a Customer

1. Go to **Rates → Rate Card Assignments**.
2. Find the customer in the list.
3. Click **Assign** next to Masking or Non-Masking (or both).
4. Select the sell card to assign and confirm.
5. The customer will now be billed at those rates from that moment forward.

---

## Adding a New Customer

1. Go to **Customers** in the sidebar.
2. Click **New Customer** (top right).
3. Fill in the organisation name and select the billing type: **Prepaid** (customer pays in advance) or **Postpaid** (customer pays after a credit limit).
4. For postpaid, set the credit limit.
5. Click **Save**. The customer organisation is now created.
6. Next, assign them a rate card (see above) and a route plan (see below) before they can send traffic.

---

## Setting Up SMPP Access for a Customer

1. Go to **Customers**, find the customer, and click their row to open the detail pane.
2. Click the **SMPP** tab.
3. Click **New SMPP Account**.
4. Set a system ID and password, choose the bind type, and set the TPS limit.
5. Click **Save**. Give the system ID, password, host, and port to the customer — they enter these into their SMPP client to connect.

**To suspend an SMPP account:** click the SMPP account row and toggle it to Disabled.

---

## Issuing an API Key to a Customer

1. Go to **Customers**, open the customer's detail pane.
2. Click the **API Keys** tab.
3. Click **Generate Key**.
4. Copy the key and pass it to the customer. The key is only shown once — if lost, generate a new one and revoke the old one.

---

## Building a Route Plan

1. Go to **Routing → Route Plans**.
2. Click **New Route Plan**.
3. Name the plan and pick the target country.
4. Add providers in priority order. The platform will try the first provider; if it is unavailable, it moves to the second, and so on.
5. Click **Save**.

---

## Assigning a Route Plan to a Customer

1. Go to **Routing → Customer Assignments**.
2. Find the customer and click **Assign Route Plan**.
3. Select the plan and confirm.
4. The customer's traffic will now route through that plan.

**To verify what would happen before assigning:**
1. Go to **Routing → Route Simulator**.
2. Enter a destination number and select the customer.
3. Click **Simulate**. The result shows which provider would be chosen and the cost — without sending any real message.

---

## Adding a Routing Override Rule

1. Go to **Routing → Routing Rules**.
2. Click **New Rule**.
3. Set the condition (e.g. a specific sender ID, a destination prefix, or a customer).
4. Set the action (e.g. force a specific provider, block the traffic).
5. Set the priority so the rule fires before or after other rules.
6. Click **Save**.

---

## Stopping All Traffic Immediately (Kill Switch)

1. Go to **Routing → Kill Switch**.
2. Select the scope: a specific provider, a specific country, or the whole platform.
3. Read the warning carefully, then click **Activate Kill Switch** and confirm.
4. Traffic stops instantly. To resume, return to this page and deactivate.

---

## Approving a Sender ID Request

1. Go to **Sender IDs** in the sidebar.
2. Pending requests are shown at the top.
3. Click the request to open it and review the requested sender name and the customer.
4. Click **Approve** or **Reject**. If rejecting, enter a reason.
5. The customer will see the updated status immediately.

---

## Topping Up a Customer Wallet

1. Go to **Wallets & Balances** in the sidebar.
2. Find the customer's wallet (low-balance wallets are highlighted).
3. Click the wallet row.
4. Click **Add Funds**, enter the amount, and confirm.
5. The balance updates immediately and the customer can continue sending.

---

## Viewing or Settling an Invoice

1. Go to **Invoices & Payments**.
2. Click the invoice you want to view.
3. The invoice shows all line items (messages sent, rates applied, taxes).
4. To mark the invoice as paid, click **Mark as Paid** and confirm.

---

## Finding a Specific Message

1. Go to **Messages Explorer**.
2. Click **Filter** to open the filter panel.
3. Enter any combination of: destination number, sender ID, customer, connection (SMPP account), or status (Delivered, Failed, Pending, etc.).
4. Click **Apply**. The table updates to show matching messages.
5. Click any row to see the full record: exact timestamp, provider used, delivery receipt, cost, and all status transitions.

---

## Investigating a Delivery Failure

1. Go to **Messages Explorer**, filter by Status = **Failed** and the customer or date range in question.
2. Click the failed message row. Check the **Provider Response** field — it usually contains a carrier error code explaining why delivery failed.
3. If the same provider is failing repeatedly, go to **NOC & Live TPS** to check if that provider is Online.
4. If you see unmatched delivery receipts (DLRs arriving but no matching message), go to **Messaging → Unmatched DLRs** to investigate.

---

## Viewing the Queue Backlog

1. Go to **Messaging → Queue Backlog**.
2. If the queue is growing, check **NOC & Live TPS** to see if providers are connected.
3. If a provider is offline, the queue will grow until connectivity is restored or you re-route traffic.

---

## Reconciling Traffic Against Delivery Receipts

1. Go to **Messaging → Reconciliation & Settlement**.
2. Set the date range and optionally filter by provider or customer.
3. The table shows messages sent versus DLRs received. Any discrepancy (sent but no DLR) is flagged for investigation.
4. For financial reconciliation across all customers, go to **Wallets & Billing → Ledger Reconciliation**.

---

## Logging In as a Customer (Impersonation)

1. Go to **Customers**, find the customer you need to view.
2. Click the customer row to open the detail pane.
3. Click **Login as Customer** in the header (only visible if the customer has at least one active user).
4. The screen switches to show exactly what that customer sees. A red banner at the top confirms you are in impersonation mode.
5. When finished, click **Back to Admin** in the banner or the top bar to return to your own account.

---

## Inviting a New User

1. Go to **Users & Invites**.
2. Click **Invite User**.
3. Enter the user's email address, select which organisation they belong to, and assign a role.
4. Click **Send Invite**. The user receives an email with a link to set their password.
5. Once they sign in, they appear as Active in the users list.

**To deactivate a user:** click the user row → click **Deactivate**. Their sessions are revoked immediately.

---

## Creating a Custom Role

1. Go to **Roles & Permissions**.
2. Click **New Role**.
3. Give the role a name (e.g. "Support Agent").
4. Enable or disable individual permissions from the list.
5. Click **Save**.
6. Go to **Users & Invites**, open the user, and assign the new role.

---

## Importing Prefix or Rate Data in Bulk

1. Go to **Master Data → Import Center**.
2. Download the template for the type of data you want to import (prefixes or rates).
3. Fill in the spreadsheet following the column format shown in the template.
4. Click **Upload**, select your file, and confirm.
5. The import runs in the background. Refresh the page to see the result and any error rows.

---

## Looking Up a Phone Number

1. Go to **Master Data → Number Lookup**.
2. Enter the full phone number including country code.
3. Click **Lookup**. The result shows the country, operator, and which prefix rule matched.

---

## Setting Up a Number Transform Rule

1. Go to **Master Data → Transform Rules**.
2. Click **New Rule**.
3. Set the match condition (e.g. numbers starting with 0) and the transformation (e.g. replace leading 0 with country code 880).
4. Set the priority order relative to other rules.
5. Click **Save**. All outbound messages will have this transformation applied before routing.

---

## Reviewing the Audit Log

1. Go to **Audit Logs**.
2. Use the filters to narrow by actor (who did it), action type (login, config change, impersonation, etc.), or date range.
3. Each entry shows the exact time, who performed the action, what changed, and the IP address.
4. The audit log cannot be edited or deleted — it is a permanent record.

---

## Exporting a Report

1. Go to **Exports** in the sidebar.
2. Choose the report type (traffic summary, billing extract, audit export).
3. Set the date range and any filters.
4. Click **Generate**. When ready, click **Download** to get the CSV file.

---

## Setting Up an Alert

1. Go to **Alerts** in the sidebar.
2. Click **New Alert Rule**.
3. Choose the metric to watch (e.g. TPS, provider status, wallet balance).
4. Set the threshold that triggers the alert.
5. Set the notification method (email or on-screen).
6. Click **Save**. When the threshold is crossed, the alert fires and an incident is created under **Incidents**.

---

---

# Reseller

---

## Seeing Your Traffic and Revenue

1. Go to **Reseller Dashboard** under Analytics.
2. This shows total messages, delivery rate, revenue, and cost across all your customers for the selected period.
3. To see the breakdown per customer, go to **Customer Dashboard** and use the customer selector to drill in.

---

## Managing Your Customers

**To view a customer's details:** go to **Customers**, click the customer row. You can see their SMPP accounts, wallet balance, assigned rate cards, and recent traffic.

**To top up a customer wallet:**
1. Go to **Wallets & Balances**.
2. Click the customer's wallet.
3. Click **Add Funds**, enter the amount, and confirm.

**To suspend a customer's access:** go to **Customers**, open the customer, and toggle their status to Inactive. All their SMPP sessions are dropped immediately.

---

## Setting Your Customer Rates

**To see what the platform charges you:**
1. Go to **Rates → My Cost Rate Card**.
2. This is your buy rate per destination. Your sell rates to customers must be above this for a margin.

**To create a rate card for your customers:**
1. Go to **Rates → Customer Sell Cards**.
2. Click **New Rate Card**, name it, and add per-destination rates.
3. Click **Save**.

**To assign a rate card to a customer:**
1. Go to **Rates → Rate Card Assignments**.
2. Find the customer, click **Assign**, select the card, and confirm.

---

## Approving a Sender ID for Your Customer

1. Go to **Sender IDs**.
2. Find the pending request from your customer.
3. Click it, review the requested sender name, then click **Approve** or **Reject**.

---

## Logging In as One of Your Customers

1. Go to **Customers**, find the customer.
2. Click the customer row to open their detail pane.
3. Click **Login as Customer** (only visible for customers who have an active user).
4. A red banner confirms you are viewing as that customer. Everything you see is exactly what the customer sees.
5. Click **Back to Admin** in the banner to return to your account.

---

## Searching Your Traffic

1. Go to **Messages Explorer**.
2. Click **Filter** and set your criteria: customer, destination, status, date range, or sender ID.
3. Click **Apply** and browse the results. Click any row for the full record.

---

## Inviting a Team Member to Your Reseller Account

1. Go to **Users & Invites**.
2. Click **Invite User**, enter their email, select your reseller organisation, assign a role, and send.
3. They receive an invite email to set their password and log in.

---

## Reviewing Activity in Your Account

1. Go to **Audit Logs**.
2. All actions taken within your reseller organisation are listed here: logins, configuration changes, impersonation events.
3. Filter by actor or date to find specific events.

---

---

# Customer

---

## Sending Your First Message

Before you can send, your account manager must have:
- Given you SMPP credentials or an API key (see **API & Integration** in the sidebar)
- Assigned you a rate card
- Assigned you a route plan

Once those are in place, configure your SMPP client with the host, port, system ID, and password shown in **API & Integration**.

---

## Checking Your Rates

1. Go to **Rates → My SMS Rates**.
2. The table shows your rate per message for each destination, split into **Masking** (branded sender name) and **Non-Masking** (numeric sender) columns.
3. Use this to calculate the cost of a campaign before sending.

---

## Checking Your Balance

1. Go to **My Wallet**.
2. Your current balance is shown at the top. If it is highlighted orange, it is low. If red, it is at or past the credit limit and you may not be able to send.
3. To request a top-up, contact your account manager or reseller.

---

## Finding Out Why a Message Was Not Delivered

1. Go to **My Messages**.
2. Click **Filter**, set Status to **Failed**, and enter the destination number or the date range.
3. Click **Apply** and find the message.
4. Click the row. The **Provider Response** field shows the carrier error code and reason.
5. If you believe the failure is an error, share the message ID and the provider response with your account manager.

---

## Tracking a Specific Message

1. Go to **My Messages**.
2. Click **Filter** and enter the destination number, the sender ID, or the approximate time.
3. Click **Apply** and find the message.
4. Click the row to see every status update: when it was submitted, when it was dispatched, when the delivery receipt arrived, and the final status.

---

## Requesting a Sender ID

1. Go to **Sender IDs** in the sidebar.
2. Click **New Request**.
3. Enter the sender name you want to use (up to 11 characters for alphanumeric).
4. Click **Submit**.
5. The request will show as **Pending** until your account manager or reseller approves it. Once approved, the status changes to **Active** and you can use it for outbound messages.

---

## Viewing Your Invoices

1. Go to **My Invoices**.
2. Click any invoice to see the full breakdown: dates, message volumes, rates applied, and total amount due.
3. Click **Download** to save the invoice as a PDF.

---

## Managing Your SMPP Connection

1. Go to **API & Integration** in the sidebar.
2. Your SMPP system ID, password, host, and port are shown here.
3. If you need to rotate your password, click **Regenerate** next to the SMPP account. Update your SMPP client with the new password immediately — the old one stops working at once.

---

## Revoking a Session You Do Not Recognise

1. Click your avatar in the top-right corner.
2. Go to **Sessions** (or **Settings → Sessions**).
3. Click **Revoke** next to any session that looks unfamiliar.
4. That session is immediately signed out.
