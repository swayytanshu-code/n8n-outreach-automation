# n8n-outreach-automation
### Automated Email Draft Generation (n8n Code Node)
This JavaScript code automates the generation of personalised recruitment and outreach email drafts based on prospect information stored in the **Edit Fields** node.
**How it works:**
1. **Fetches prospect data:** Retrieves the recipient's name, email, company name, job role (`BA` or `BDR`) and seniority level from the Edit Fields node.
2. **Processes input data:** Standardises role and seniority values by removing unnecessary spaces and converting them to a consistent case, preventing mismatches during template selection.
3. **Selects an email subject:** Dynamically assigns a subject line based on the recipient's seniority:
   - Administrative: Let's grow your company together!
   - Intermediate: Looking to work in your team!
   - Junior: Requesting a referral from you!
4. **Generates personalised email content:** Selects an appropriate email template based on the target role:
   - **BA (Business Analyst):** Highlights skills in business analysis, consulting, problem-solving, PR, communication, outreach, writing, design and marketing. Includes a link to the CV and BA portfolio.
   - **BDR (Business Development Representative):** Highlights prospect research, ICP management, outbound messaging, pipeline development, customer relationships and follow-ups.

5. **Inserts dynamic information:** Automatically replaces placeholders with the recipient's name and company name, making each email personalised without manually editing the template.

6. **Validates the output:** Checks whether a valid seniority level and job role have been provided. If either is invalid, the workflow returns an `ERROR!!` status instead of generating an incomplete draft.

7. **Returns the final output:** If validation succeeds, the node outputs the recipient's email address, subject line, personalised email body and original binary attachment data, with a `draft_status: OK` flag.

**Output:** A structured, personalised email draft ready for the subsequent Gmail node to create an email draft automatically.
