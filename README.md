# Cash Lane Application

## Main Layout

*   **Mobile Off-Canvas Menu:** (Hidden by default, slides out from left)
    *   Close Sidebar button (X icon)
    *   Cash Lane Holdings LLC Logo
    *   [Navigation](#navigation) (same as Desktop Navigation)

## Header

*   Cash Lane Holdings LLC Logo
*   **Search Bar:** (Search for whatever...)
    *   Search icon
    *   Input field for searching (Livewire component, debounce 600ms, autocomplete off)
*   **User Menu:** (Dropdown with "Hi Astra" and profile picture)
    *   Profile picture (Gravatar)
    *   "Hi Astra" text
    *   Dropdown arrow icon
    *   **Dropdown Items:** (Hidden by default)
        *   Changelogs (Link)
        *   Update Password (Link)
        *   Sign Out (Button)
*   **Notifications Panel:** (Hidden by default, slides out from right)
    *   Notifications heading
    *   Close panel button (X icon)
    *   **Notification Tabs:**
        *   Unread (Selected by default)
        *   Future (Click to load)
        *   Read (Click to load)
        *   All (Click to load)
    *   **Content within tabs:** (Dynamic, shows "Loading..." for inactive tabs)
        *   *For "Read" tab:*
            *   Loading spinner ("Loading Read Notifications ...")
        *   *For "Future" tab:*
            *   Loading spinner ("Loading Future Notifications ...")

## Navigation

*   **Dashboard** (Home icon)
    *   Link: `https://app.cashlane.net/dashboard`
*   **Customers** (Users icon) - *Currently Active*
    *   Link: `https://app.cashlane.net/customers`
*   **Bulk Maintenance** (Tools icon)
    *   Link: `https://app.cashlane.net/bulk-maintenance/create`
*   **Bulk Communications** (Paper plane icon)
    *   Link: `https://app.cashlane.net/bulk-communications`
*   **Custom Reports** (Document icon)
    *   Link: `https://app.cashlane.net/custom-reports`
*   **Templates** (Templates icon)
    *   Link: `https://app.cashlane.net/templates`
*   **Automations** (Gears icon)
    *   Link: `https://app.cashlane.net/automations`
*   **Settings** (Cog icon)
    *   Link: `https://app.cashlane.net/settings`
*   **Loan Groups** (Building blocks icon)
    *   Link: `https://app.cashlane.net/loan-groups`
*   **Loan Types** (Building blocks icon)
    *   Link: `https://app.cashlane.net/loan-types`
*   **Payment Processing** (Credit card icon)
    *   Link: `https://app.cashlane.net/payment-process-groups`
*   **Vendors** (Document icon)
    *   Link: `https://app.cashlane.net/vendors`
*   **Permissions** (Users with padlock icon)
    *   Link: `https://app.cashlane.net/employees`
*   **Subscriptions** (Bar chart icon)
    *   Link: `https://app.cashlane.net/customer-subscriptions`
*   **Credit Service Organizations** (Money bag icon)
    *   Link: `https://app.cashlane.net/credit-service-organizations`
*   **Usages** (Chart icon)
    *   Link: `https://app.cashlane.net/usages`

## Main Content Area

### Customer Details - Maria Yado (#173365)

*   **Customer Profile:**
    *   Profile Picture (Gravatar)
    *   Customer Name: **Maria Yado**
    *   Customer ID: `#173365`
    *   Available Credit: `$-139.00` / Credit Limit: `$950.00`
*   **Basic Information:**
    *   Social Security Number: `xxx - xx - 8631` (Icon)
    *   Birthdate: `31 May 1994` (Icon)
    *   Email: `myado_pink07@yahoo.com` (Icon)
    *   Mobile Phone: `1 (956) 970-4220` (Icon)
    *   Home Phone: `1 (956) 970-4220` (Icon)
*   **Customer Tags:**
    *   `Customer` (Green tag)
    *   `Contact` (Yellow tag)
*   **Action Buttons:** (Blue buttons with icons)
    *   **Send Notification** (Email icon): Opens "Send Notification" panel
        *   *Panel Content:* (Hidden by default, slides out from right)
            *   Heading: "Send Notification"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Reset Password** (Padlock icon): Triggers password reset.
    *   **Call Mobile** (Mobile icon): Triggers mobile call.
    *   **Call Home** (Phone icon): Triggers home call.
    *   **Download Attorney Packet** (Download icon): Triggers download (shows "Generating..." when active).
    *   **Edit Customer** (Pencil icon): Opens "Edit Customer" panel
        *   *Panel Content:* (Hidden by default, slides out from right)
            *   Heading: "Edit Customer"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Add Attachment** (Paperclip icon): Opens "Add Attachment" panel
        *   *Panel Content:* (Hidden by default, slides out from right)
            *   Heading: "Add Attachment"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Revoke Payment Types** (Pencil icon): Opens "Revoke Payment Types" panel
        *   *Panel Content:* (Hidden by default, slides out from right)
            *   Heading: "Revoke Payment Types"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Watch** (Eye icon): Toggles "Watch" status.
    *   **View Audit Log** (Document with magnifying glass icon): Links to `https://app.cashlane.net/audits/customers/173365`
    *   **Tags** (Tag icon): Opens "Edit Customer Tags" panel
        *   *Panel Content:* (Hidden by default, slides out from right)
            *   Heading: "Edit Customer Tags"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Disable Interaction** (Warning circle icon): Triggers interaction disablement.
    *   **Run Decisioner** (Magnifying glass icon): Opens "Run Decisioner" panel
        *   *Panel Content:* (Hidden by default, slides out from right)
            *   Heading: "Run Decisioner"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
                *   Provider (Select input)
                *   Control File Name (Text input)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
*   **Show More Info / Show Less Info:** (Collapsible section)
    *   **Residence Address:** (Home icon, clickable to edit)
        *   `24953 Katherine Dr`
        *   `SAN BENITO, Texas 78586`
        *   *Edit Panel:* (Hidden by default, slides out from right)
            *   Heading: "Edit Residence Address"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue), "Cancel" (Gray), "Delete" (Red)
    *   **Mailing Address:** (Email icon, clickable to add/edit)
        *   *Status:* "They probably get their mail delivered at home. If not, please add a mailing address."
        *   *Add "Same as Residence" Panel:* (Hidden by default, slides out from right)
            *   Heading: "Add Mailing Address"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
        *   *Add "New" Mailing Address Panel:* (Hidden by default, slides out from right)
            *   Heading: "Add Mailing Address"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Payment Methods:** (Credit card icon, clickable to add)
        *   **Checking Account** (Bank icon, clickable to edit)
            *   Bank Name: `WELLS FARGO BANK`
            *   Account Number: `111900659` (Last 4 digits)
            *   Routing Number: `3213520558`
            *   Audit Log (Link)
            *   *Edit Panel:* (Hidden by default, slides out from right)
                *   Heading: "Edit Payment Method"
                *   Close panel button (X icon)
                *   *Form Content:* (Loading form...)
                *   Buttons: "Save" (Blue) & "Cancel" (Gray)
        *   *Add Payment Method Panel:* (Hidden by default, slides out from right)
            *   Heading: "Add Payment Method"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Income Sources:** (Money bag icon, clickable to add)
        *   **Employment** (Money icon, clickable to edit)
            *   Total Income: `$4,000.00`
            *   Weekly Payment: `$923.00`
            *   Next Pay Dates: `22 Aug 2025`, `29 Aug 2025`, `5 Sep 2025`
            *   Employer: `Texas State Alarm`
            *   Employment Duration: `60 months`
            *   *Edit Panel:* (Hidden by default, slides out from right)
                *   Heading: "Edit Income Source"
                *   Close panel button (X icon)
                *   *Form Content:* (Loading form...)
                *   Buttons: "Save" (Blue), "Cancel" (Gray), "Delete" (Red)
        *   *Add Income Source Panel:* (Hidden by default, slides out from right)
            *   Heading: "Add Income Source"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Additional Email Addresses:** (Email icon, clickable to add)
        *   *Status:* "No email aliases identified just yet."
        *   *Add Email Alias Panel:* (Hidden by default, slides out from right)
            *   Heading: "Add Email Alias"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Additional Text Numbers:** (Mobile icon, clickable to add)
        *   *Status:* "No text aliases identified just yet."
        *   *Add Mobile Number Panel:* (Hidden by default, slides out from right)
            *   Heading: "Add Mobile Number"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Referral Information:**
        *   Source URL: `https://lendyou.com` (Link)
        *   Originating IP Address: `98.6.26.243`
        *   Date and time referral was made: `2025-08-28 16:02:36`
        *   Browser's User Agent: `Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/139.0.0.0 Mobile Safari/537.36`
    *   **References:** (Users icon, clickable to add)
        *   *Status:* "No references added just yet."
        *   *Add Reference Panel:* (Hidden by default, slides out from right)
            *   Heading: "Add Reference"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Attachments:** (Paperclip icon, clickable to add)
        *   *Status:* "No attachments added just yet."
        *   *Delete Attachment Panel:* (Hidden by default)
            *   Heading: "Delete Attachment"
            *   *Warning message:* "Are you sure you want to delete this resource? It will be permanently removed from our servers forever. This action cannot be undone."
            *   Buttons: "Delete" (Red) & "Cancel" (Gray)
    *   **Instant Bank Verifications:**
        *   *Status:* (Empty list)
    *   **Subscriptions:** (Bar chart icon, clickable to add)
        *   *Status:* (Empty list)
        *   *Add Subscription Panel:* (Hidden by default, slides out from right)
            *   Heading: "Add Subscription"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form... with various select/input fields for subscription details)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
    *   **Custom Attributes:**
        *   *Status:* "No custom data found."

### Loans

*   **Heading:** Loans
*   **Action Buttons:**
    *   **Add Loan** (Pencil icon): Opens "Add a New Loan" panel
        *   *Panel Content:* (Hidden by default, slides out from right)
            *   Heading: "Add a New Loan"
            *   Close panel button (X icon)
            *   *Form Content:* (Loading form...)
            *   Buttons: "Save" (Blue) & "Cancel" (Gray)
*   **Loan List:** (Expandable list of loans)
    *   **Loan #292248:** (Clickable to toggle details)
        *   Status: Funded (Green circle icon)
        *   Loan Type: `Texas`
        *   Loan Group: `Texas POS`
        *   Loan Number: `#292248`
        *   Funding Date: `28 Aug 2025`
        *   Interest Rate: `9.99%`
        *   APR: `598.47%`
        *   CSO Loan: `8.90%`
        *   Payment: `12.00%`
        *   Total Past Due: `$0.00` (Fees: `$89.00`, Interest: `$0.00`)
        *   Total Paid: `$0.00`
        *   Pay-Off Amount: `$1,089.00`
        *   Amount Financed: `$1,000.00`
        *   Payment Frequency: `Weekly`
        *   Payments Made: `0` / Payments Scheduled: `21`
        *   Loan Tags: `POSDEC` (Blue tag)
        *   **Loan Action Buttons:** (Hidden by default, shown when loan details are expanded)
            *   **Edit Loan** (Pencil icon): Opens "Edit Loan" panel
                *   *Panel Content:* (Hidden by default, slides out from right)
                    *   Heading: "Edit Loan"
                    *   Close panel button (X icon)
                    *   *Form Content:* (Loading form...)
                    *   Buttons: "Save" (Blue) & "Cancel" (Gray)
            *   **Contact Method** (Phone icon): Opens "Loan Contact Method" panel
                *   *Panel Content:* (Hidden by default, slides out from right)
                    *   Heading: "Loan Contact Method"
                    *   Close panel button (X icon)
                    *   *Form Content:* (Loading form...)
                    *   Buttons: "Save" (Blue) & "Cancel" (Gray)
            *   **Calculate Payoff** (Credit card icon): Opens "Calculate Payoff Amount" modal
                *   *Modal Content:* (Hidden by default)
                    *   Heading: "Calculate Payoff Amount"
                    *   *Form Content:*
                        *   Payoff Date (Date input)
                        *   Result: "The total payoff amount for this loan on the given date would be **$1,089.00**."
                    *   Buttons: "Cancel" (Gray)
            *   **Assign Reviewer** (Users icon): Triggers reviewer assignment.
            *   **Remove Review Status** (Document icon): Triggers removal of review status.
            *   **Refinance Loan** (Refinance icon): Opens "Refinance Loan" panel
                *   *Panel Content:* (Hidden by default, slides out from right)
                    *   Heading: "Refinance Loan"
                    *   Close panel button (X icon)
                    *   *Form Content:* (Loading form...)
                    *   Buttons: "Save" (Blue) & "Cancel" (Gray)
            *   **Make An Adjustment** (Gears icon): Opens "Make An Adjustment" panel
                *   *Panel Content:* (Hidden by default, slides out from right)
                    *   Heading: "Make An Adjustment"
                    *   Close panel button (X icon)
                    *   *Form Content:* (Loading form...)
                    *   Buttons: "Save" (Blue) & "Cancel" (Gray)
            *   **View Audit Log** (Document with magnifying glass icon): Links to `https://app.cashlane.net/audits/loans/292248`
            *   **APR Details** (Shield icon): Opens "APR Details" slide-out panel
                *   *Panel Content:* (Hidden by default, slides out from right)
                    *   Heading: "APR Details"
                    *   Close panel button (X icon)
                    *   **Loan Information Table:**
                        | Detail             | Value      |
                        | :----------------- | :--------- |
                        | Amount Financed    | `$1,000.00`|
                        | Finance Charge     | `$1,734.07`|
                        | Annual Percentage Rate | `598.4690%`|
                        | Total of Payments  | `$2,734.07`|
                    *   **Payment Frequency Table:**
                        | Payment Stream | Payment Amount | Number of Payments | Whole Unit Periods | Odd Days |
                        | :------------- | :------------- | :----------------- | :----------------- | :------- |
                        | 1              | `$130.20`      | 1                  | 1                  | 1        |
                        | 2              | `$130.20`      | 1                  | 2                  | 1        |
                        | ... (19 more rows) ... |
            *   **Tags** (Tag icon): Opens "Edit Loan Tags" panel
                *   *Panel Content:* (Hidden by default, slides out from right)
                    *   Heading: "Edit Loan Tags"
                    *   Close panel button (X icon)
                    *   *Form Content:* (Loading form...)
                    *   Buttons: "Save" (Blue) & "Cancel" (Gray)
            *   **Trigger Automation** (Play button icon): Opens "Automation" panel
                *   *Panel Content:* (Hidden by default, slides out from right)
                    *   Heading: "Automation"
                    *   Close panel button (X icon)
                    *   *Form Content:* (Loading form...)
                    *   Buttons: "Start Automation" (Blue) & "Cancel" (Gray)
        *   **Breadcrumb Navigation:** (Funding timeline)
            *   `28 Aug 2025` (Loan application created)
            *   `28 Aug 2025` (Loan approved)
            *   `28 Aug 2025` (Loan funded)
        *   **Loan Personnel:**
            *   **Approver:** Saad Ali (Profile picture)
            *   **Assign Reviewer:** (Select input for reviewer)
            *   *Collector status:* "A collector has not yet been assigned to this loan."
            *   **Administrator:** Amit Chaudhary (Profile picture)
        *   **Referral Information:**
            *   *Status:* (Empty, likely displays details if present)
        *   **Loan Financials:**
            *   **Principal:** `$1,000.00` (Remaining) / `$1,000.00` (Original)
                *   (Visual progress bar: $0 paid of $1,000)
            *   **Total Interest:** `$0.00` (Remaining) / `$0.00` (Accrued)
                *   (Visual progress bar: $0 paid of $0)
            *   **Total Fees:** `$89.00` (Remaining) / `$89.00` (Accrued)
                *   (Visual progress bar: $0 paid of $89)
        *   **Loan Documents:**
            *   Contract Is Signed (Checkmark icon)
            *   `Download Contract` (Link)
            *   IP: `98.6.26.243`
        *   **Payment History:**
            *   *Status:* "No payments completed yet."
        *   **Scheduled Payments:** (Toggleable, currently showing 21 Weekly Payments)
            *   **Table of Scheduled Payments:**
                |   | Date       | Payment | Principal | Interest | Fees      | Back Interest | Balance   |
                |---|:-----------|:--------|:----------|:---------|:----------|:--------------|:----------|
                | 1 | 5 Sep 2025 | $130.20 | $39.02    | $2.18    | $89.00    | $0.00         | $960.98   |
                | 2 | 12 Sep 2025| $130.20 | $13.04    | $1.85    | $115.31   | $0.00         | $947.94   |
                | ... (19 more rows) ... |
        *   **Funded Payments:** (Toggleable, currently showing 1 entry)
            *   **Table of Funded Payments:** (Shown when expanded)
                |   | Id        | Payment Type    | Amount    | Posted At     | Status     |
                |---|:----------|:----------------|:----------|:--------------|:-----------|
                |   | 1121321   | Checking Account| $-1,000.00| 28 Aug 2025   | Processing |
                |   |           |                 |           |               | *(Clickable for details)* |
                |   | *Details for 1121321:* (Hidden by default, expands on click) |
                |   | Origin            | Funding        |
                |   | Processed Date    | 11:52am CDT on 28 Aug 2025 |
                |   | Posted At         | 11:52am CDT on 28 Aug 2025 |
                |   | Settled Date      | N/A            |
                |   | Payment Method Account | 3213520558 |
                |   | Reference Id      | 608208821      |
                |   | Payment Process   | (Checking Account) |
                |   | Description       | Loan Funding   |
                |   | Store             | Texas POS      |
                |   | Amount            | $-1,000.00$    |
        *   **Prenotes:** (Toggleable, currently showing 1 entry)
            *   **Table of Prenotes:** (Shown when expanded)
                |   | Id        | Posted At     | Status   |
                |---|:----------|:--------------|:---------|
                |   | 1121607   | 28 Aug 2025   | Posted   |
                |   |           |               | *(Clickable for details)* |
                |   | *Details for 1121607:* (Hidden by default, expands on click) |
                |   | Origin            | Prenote        |
                |   | Processed Date    | 3:12pm CDT on 28 Aug 2025 |
                |   | Posted At         | 3:12pm CDT on 28 Aug 2025 |
                |   | Settled Date      | N/A            |
                |   | Payment Method Account | 3213520558 |
                |   | Reference Id      | 608209960      |
                |   | Payment Process   | (Checking Account) |
                |   | Store             | Texas POS      |
        *   **Interests:** (Toggleable)
            *   *Status:* "No interest has been applied."
        *   **Fees:** (Toggleable, currently showing 1 entry)
            *   **Table of Fees:** (Shown when expanded)
                | Date       | Type                | Amount   | Reversed At | Actions |
                |:-----------|:--------------------|:---------|:------------|:--------|
                | 28 Aug 2025| CSO Origination Fee | $89.00   |             |         |
        *   **Amortization Schedules:** (Toggleable, currently showing 21 entries)
            *   **Table of Amortization Schedules:** (Shown when expanded)
                |   | Date       | Payment | Principal | Interest | Fees      | Back Interest | Balance   |
                |---|:-----------|:--------|:----------|:---------|:----------|:--------------|:----------|
                | 1 | 5 Sep 2025 | $130.20 | $39.02    | $2.18    | $89.00    | $0.00         | $960.98   |
                | 2 | 12 Sep 2025| $130.20 | $13.04    | $1.85    | $115.31   | $0.00         | $947.94   |
                | ... (19 more rows) ... |
        *   **QA Checks Status to auto fund the loan:** (Toggleable)
            *   *Status:* (Empty list)
        *   **Payment Authorizations:** (Toggleable)
            *   *Status:* (Empty list)
        *   **Promise Payments:** (Toggleable)
            *   *Status:* "No promise payments yet."

### Activity Feed (Right Sidebar)

*   **Tabs:**
    *   Summary
    *   History
    *   Notes (Selected by default)
    *   Emails
    *   Texts
*   **Notes Tab Content:** (Scrollable, oldest first)
    *   **Note by Saad Ali:** `11:51am CDT on 28 Aug 2025`
        *   Content: `**QA - (Q2) BK- IP Address- DC- Phone Look Up Checked**`
    *   **Note by Amit Chaudhary:** `11:43am CDT on 28 Aug 2025`
        *   Content: `**ACH Funding**`
    *   **Note by Amit Chaudhary:** `11:42am CDT on 28 Aug 2025`
        *   Content: `**POS DEC APPROVAL<br>Monthly Income - $4000<br>Last Payroll Deposit - $923<br>Last Payroll Deposit Date - 08/22/25<br>Pay Frequency - Weekly**`
    *   **Note by Hoakip Hoakip:** `11:03am CDT on 28 Aug 2025`
        *   Content: `dialer vm`
    *   **Note by Azeem Malik:** `11:03am CDT on 28 Aug 2025`
        *   Content: `POSDEC  APPROVAL<br>Monthly Income - $4000<br>Last Payroll Deposit - $923<br>Last Payroll Deposit Date -08/  22    /25<br>Pay Frequency - Weekly<br><br>`
    *   **Note by Azeem Malik:** `11:02am CDT on 28 Aug 2025`
        *   Content: `POSDEC  APPROVAL<br>Monthly Income - $400<br>Last Payroll Deposit - $923<br>Last Payroll Deposit Date -08/  22    /25<br>Pay Frequency - Weekly<br><br>`
    *   **Note by Amit Chaudhary:** `11:02am CDT on 28 Aug 2025`
        *   Content: `POS DEC APPROVAL<br>Monthly Income - $4000<br>Last Payroll Deposit - $923<br>Last Payroll Deposit Date - 08/22/25<br>Pay Frequency - Weekly`
    *   *Add Note Form:*
        *   Template (Select input)
        *   Rich text editor (for comment text)
        *   Buttons: "Add Note" & "Clear Form"

*   **Emails Tab Content:** (Scrollable)
    *   **Email 1 (From "Cash Lane"):** `11:52am CDT on 28 Aug 2025`
        *   Subject: `Great news! 🏁 Your Cash Lane loan is approved!`
        *   Content: Image, referral program details.
        *   Status: Opened, Clicked link, Delivered.
    *   **Email 2 (From "Cash Lane"):** `11:08am CDT on 28 Aug 2025`
        *   Subject: `Your Loan Agreement is Ready to Sign`
        *   Content: Instructions to sign loan agreement.
        *   Status: Clicked link, Opened, Delivered.
    *   **Email 3 (From "Cash Lane"):** `11:05am CDT on 28 Aug 2025`
        *   Subject: `Cash Lane, Funds are Ready`
        *   Content: Loan officer message about pre-approval and funding options.
        *   Status: Opened, Delivered.
    *   **Email 4 (From "Cash Lane"):** `11:02am CDT on 28 Aug 2025`
        *   Subject: `Your Cash Lane Cash is Approved!`
        *   Content: Loan approval, instructions to sign, and instant funding option.
        *   Status: (No visible status updates)
    *   *Compose Email Form:* (Hidden by default, shown by "Compose Email" button)
        *   Template (Select input)
        *   Subject (Text input)
        *   Rich text editor (for message)
        *   Buttons: "Send Email" & "Clear Form"

*   **Texts Tab Content:** (Scrollable, automatically scrolls to bottom)
    *   **Text 1 (From "Cash Lane"):** `11:02am CDT on 28 Aug 2025`
        *   Content: `Maria Yado, your $1,200.00 loan is approved! Sign now at app.cashlane.net. Username: myado_pink07@yahoo.com Password: Last 4 of SSN`
        *   Status: Delivered.
    *   **Text 2 (From "Cash Lane"):** `11:05am CDT on 28 Aug 2025`
        *   Content: `Hi, Maria, my name is Amit from Cashlane, the loan officer who's working on your loan application, You're pre-approved, would you like to go with instant/same day funding or next business day funding?`
        *   Status: Delivered.
    *   **Text 3 (From "Cash Lane"):** `11:08am CDT on 28 Aug 2025`
        *   Content: `Your loan agreement is ready to roll! Head over to https://app.cashlane.net to sign it. Use your Username: myado_pink07@yahoo.com and your Password,(the last 4 of your SSN). (You’ll change it on your first login). We’re here to help you accelerate toward your cash—let’s get this to the finish line!`
        *   Status: Delivered.
    *   **Text 4 (From "Cash Lane"):** `11:18am CDT on 28 Aug 2025`
        *   Content: `Maria! You're so close to getting your Cash Lane Cash! —complete the process in just minutes by logging in now!`
        *   Status: Delivered.
    *   **Text 5 (From "Cash Lane"):** `11:19am CDT on 28 Aug 2025`
        *   Content: `Your verification code is: 161407`
        *   Status: Delivered.
    *   **Text 6 (From "Cash Lane"):** `11:52am CDT on 28 Aug 2025`
        *   Content: `Your loan is approved! Love your experience? Share and earn rewards! Create your referral link here: https://cashlaneholdings98d41.referralrock.com/v2/1/access.`
        *   Status: Sending (indicates the state of the Livewire component).
    *   **Text 7 (From "Cash Lane"):** `11:52am CDT on 28 Aug 2025`
        *   Content: `Your loan is approved. Funds will post to your bank within 1 business day. View docs & manage your account: https://app.cashlane.net.`
        *   Status: Delivered.
    *   *Send Message Form:*
        *   Template (Select input)
        *   Text area (for message)
        *   Buttons: "Send Message" & "Clear Form"

## Footer

*   Powered by Totality LMS `v0.99.0`, last updated `2025-06-24`.
*   © `2025 Totality. All rights reserved.`