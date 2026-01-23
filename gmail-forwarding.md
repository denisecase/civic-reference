# Gmail Forwarding

This page documents a **recommended approach** for managing multiple Gmail identities while preserving clarity, traceability, and low operational overhead.  
It is suitable for civic and organizational roles where continuity and accountability matter.

## Requires Two Gmails

It assumes two Gmails:

1. **Primary Gmail**: the primary, personal Gmail account you typically use for personal communication.
   - Apply label to forwarded mail
   - Enable **Send mail as**

2. **New Gmail**: a new role-based Gmail account for your organizational role.
   - Forward all mail to Primary Gmail
   - Archive local copy

### Benefits

- One operational inbox
- No missed correspondence
- Clear identity boundaries
- Minimal workflow friction

## Tuning Considerations

If needed, refine based on role:

- Is the address used for:
  - Organizations
  - Submissions
  - Public-facing communication
- Should the identity be:
  - Invisible (fully routed)
  - Explicitly separated (labeled and visible)

Adjust filters and inbox placement accordingly.

## Step 1 (Recommended): Forward Everything to Primary Gmail

Keep the New Gmail account as the _source of truth_ while operating entirely from Primary Gmail inbox.

### Step 1.1: Enable Forwarding in the New Gmail

1. Log in to the **New Gmail account**.
2. Click the **gear icon** (top right) / **See all settings**.
3. Open **Forwarding and POP/IMAP**.
4. Click **Add a forwarding address**.
5. Enter your **Primary Gmail address**.
6. Open the verification email Google sends to the Primary Gmail. (It may appear in "Updates" tab.)
7. Click "Confirm" on the verification email.

### Step 1.2: Turn On Automatic Forwarding

Back in the **New Gmail**:

1. In **Forwarding and POP/IMAP**, select:
   - **Forward a copy of incoming mail to** Primary Gmail
2. For the option: "and keep Gmail's copy in the Inbox", change it to:
   - **Archive Gmail's copy** (recommended)
     - Keeps messages searchable
     - Avoids inbox duplication
3. Click **Save Changes**.

### Verify

All messages sent to the new address should automatically appear in the Primary Gmail inbox.

## Step 2 (Highly Useful): Forward + Label for Identity Traceability

Ensure it is always visible which address was used, supporting auditability and role clarity.

> This configuration is done in the **Primary Gmail**.

### Step 2.1: Create a Label

1. Settings / See all Settings / **Labels**
2. Click "Create a new label" and create a label with the New Gmail name.

### Step 2.2: Add a Filter

1. Settings / See all Settings / **Filters and Blocked Addresses**
2. Click **Create a new filter**
3. In **From**, enter the _New Gmail address_
4. Click **Create filter**
5. Select:
   - **Apply the label** / choose the label you created
   - (Optional) **Skip the Inbox**
6. Save.

### Verify

Every message clearly indicates which identity was used.

## Step 3 (Recommended): Send Mail As the New Address

Reply using the correct identity without switching accounts.

> This configuration is done in the **Primary Gmail**.

### Step 3.1 Configuration (Primary Gmail)

1. Settings / View All Settings / **Accounts and Import**
2. Under **Send mail as**, click **Add another email address**
3. Enter the **New Gmail address Name (or New Gmail address)**
4. Enter the **New Gmail address**
5. Click "Next Step"
6. Click "Send Verification" and close the window.
7. Open the verification email Google sends to the Primary Gmail. (It may appear in "Updates" tab.)
8. Click "Confirm" on the verification email.

### Verify

Replies can select the appropriate **From** address directly.

---

## Sending Mail From the Correct Identity

When composing a new message in the Primary Gmail:

1. Click **Compose**
2. Ensure the **From** field is visible. If not Settings / View all Settings / Accounts and Import and ensure it has been verified. 
3. Once the New Gmail has been verified, you'll be able to select the appropriate role-based Gmail address from the dropdown in the "From" field.

Gmail remembers the selected address per conversation, and can be
configured to automatically reply using the address the message was
originally sent to.
