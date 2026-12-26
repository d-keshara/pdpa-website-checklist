# PDPA Website Checklist

A plain-English checklist for developers who build websites and apps for Sri Lankan businesses. It is based on the **Personal Data Protection Act, No. 9 of 2022 (PDPA)**, as amended by **Act No. 22 of 2025**.

Every legal item names its section, so you can check it yourself.

> **Not legal advice.** This is a developer's summary, not an official document. Ask a lawyer about anything high-risk or unclear.
> Last checked against the sources below: **26 December 2026**.

## What applies, and when

| Part of the Act | Covers | Status |
|---|---|---|
| Sections 2 and 3, Part I | Scope and rules for processing personal data | **From 1 January 2027** |
| Part III | Duties of controllers and processors | **From 1 January 2027** |
| Part II | Rights of data subjects | No date appointed |
| Part IV | Marketing messages | No date appointed |
| Part VII | Penalties | No date appointed |

This follows the Data Protection Authority's (DPA) own status page, which was dated 16 November 2026. Dates are set by Gazette, so check the page again before you rely on this table.

This checklist covers the pending parts too. Building them in now is easier than adding them later.

## Four terms to know

- **Personal data:** information that can identify a person directly or indirectly, including names, ID numbers, location data and online identifiers.
- **Controller:** whoever decides why and how the data is used. For a client website, this is usually the client.
- **Processor:** a separate person or company that handles the data for the controller, such as a hosting or email provider. A developer with access to client data may be one too.
- **Special categories:** data on race or ethnicity, political opinions, religious or philosophical beliefs, genetics, biometrics used for identification, health, sex life or sexual orientation, offences and criminal proceedings, and **any personal data relating to a child** (under 16).

## The checklist

**[Law]** means the item comes from the Act. **[Pending]** means it comes from a part not yet in force. **[Good practice]** is my advice, not a stated legal requirement.

### 1. Before you build

- [ ] **[Law]** Write down each purpose for collecting data. It must be specific, explicit and legitimate. *(s. 6)*
- [ ] **[Law]** Choose a lawful basis for each purpose: consent, contract, legal obligation, emergency, public interest or legitimate interests. *(s. 5, Schedule I)*
- [ ] **[Law]** Check for special category data. It needs an extra condition, and consent for a child must come from a parent or legal guardian. *(s. 5, Schedule II)*
- [ ] **[Law]** Check whether an impact assessment is needed. Examples are extensive profiling and systematic monitoring of public areas. *(s. 24)*
- [ ] **[Law]** Check whether a Data Protection Officer is needed. *(s. 20)*
- [ ] **[Good practice]** Agree in writing who is the controller and who is a processor.

### 2. Forms

- [ ] **[Law]** Ask only for what the purpose needs. Remove "might be useful" fields. *(s. 7)*
- [ ] **[Law]** Give the privacy information when the data is collected. *(s. 11, Schedule V)*
- [ ] **[Law]** Tell people which details are required and what happens if they leave them out. *(Schedule V, 1(l))*
- [ ] **[Law]** Where you rely on consent, make it a clear action, keep it separate from other terms, keep proof of it and say it can be withdrawn. *(s. 56, Schedule III)*
- [ ] **[Good practice]** Leave consent boxes unticked by default.
- [ ] **[Good practice]** Do not ask for NIC, passport or card numbers in a normal website form.

### 3. Privacy policy

The policy should tell people: *(s. 11, Schedule V)*

- [ ] **[Law]** Who the controller is and how to contact them
- [ ] **[Law]** The Data Protection Officer's contact details, if there is one
- [ ] **[Law]** What categories of data are collected, for what purposes and on what legal basis
- [ ] **[Law]** What the legitimate interest is, if that basis is used
- [ ] **[Law]** Who receives the data
- [ ] **[Law]** Whether data goes outside Sri Lanka
- [ ] **[Law]** How long data is kept, or how that is decided
- [ ] **[Law]** How to withdraw consent
- [ ] **[Law]** What rights people have and how to use them
- [ ] **[Law]** That they can complain to the Data Protection Authority of Sri Lanka
- [ ] **[Law]** Any automated decisions or profiling, with a meaningful explanation
- [ ] **[Good practice]** The date the policy was last updated

Start from the [privacy policy template](templates/privacy-policy.md).

### 4. Cookies and analytics

The Act has no separate cookie section. However, online identifiers can be personal data, so the normal rules can apply.

- [ ] **[Law]** Include tracking that identifies people in your purposes, lawful bases and privacy policy. *(s. 5, 6, 11)*
- [ ] **[Good practice]** Load advertising and tracking scripts only after the visitor agrees.
- [ ] **[Good practice]** Make "Decline" as easy as "Accept".
- [ ] **[Good practice]** Prefer analytics that work without cookies.

### 5. Security

- [ ] **[Law]** Use suitable technical and organisational measures against unauthorised access, loss and damage. *(s. 10)*

The Act names encryption, pseudonymisation, anonymisation and access controls. For most websites, start with these **[Good practice]** steps:

- [ ] HTTPS on every page
- [ ] Two-factor login for admin, hosting, domain and email accounts
- [ ] Separate accounts with only the access each person needs
- [ ] No passwords, keys or customer data in Git or front-end code
- [ ] Card payments handled by the payment provider, with no card data stored by the site
- [ ] Backups that are protected and have been restored at least once as a test
- [ ] Software and dependencies kept up to date

### 6. Outside services and transfers abroad

- [ ] **[Law]** List every service that handles the data: hosting, email, forms, analytics, payments and backups. *(s. 11, Schedule V)*
- [ ] **[Law]** Use processors with suitable safeguards and a contract covering the work, data types and duties. *(s. 21)*
- [ ] **[Law]** If you are the processor, act only on the controller's written instructions, and erase or return the data when instructed at the end. *(s. 22)*
- [ ] **[Law]** For transfers abroad, check section 26. It asks for binding safeguards from the recipient, as specified by the DPA, or one of the listed exceptions such as informed, explicit consent. *(s. 26, as amended)*

### 7. Keeping and deleting data

- [ ] **[Law]** Keep identifiable data only as long as the purpose needs. *(s. 9)*
- [ ] **[Law]** Take reasonable steps to correct or erase wrong and outdated data. *(s. 8)*
- [ ] **[Good practice]** Set a time limit for each type of data and automate deletion where you can.
- [ ] **[Good practice]** Remember copies in inboxes, spreadsheets, exports and backups.

### 8. Records and accountability

- [ ] **[Law]** Set up a Data Protection Management Programme. Every controller needs one, scaled to its size and the sensitivity of its data. *(s. 12)*
- [ ] **[Law]** Keep records showing how the data protection duties are met. *(s. 12)*
- [ ] **[Law]** Have a way to receive complaints and identify data breaches. *(s. 12)*
- [ ] **[Good practice]** Review the records every year and whenever the site changes.

Start from the [data record template](templates/data-record.md), or see a [completed example](examples/salon-data-record.md).

### 9. Data breaches

- [ ] **[Law]** Notify the DPA of a breach as its rules require. *(s. 23)*
- [ ] **[Law]** Tell affected people where the rules require it. *(s. 23)*
- [ ] **[Good practice]** Write the plan before launch and decide who leads.

The Act leaves the time limit and form to DPA rules. The DPA has published [draft breach rules](https://dpa.gov.lk/guid/DPA%20-%20%20PC%20Draft_Data%20Breach%20Notification%20Rules%20-%20V%201.0.pdf). I did not find a final version, so check before you set your deadlines.

Start from the [breach plan template](templates/breach-plan.md).

### 10. Requests from people

- [ ] **[Pending]** Be able to find, export, correct and erase one person's data. *(s. 13, 15, 16)*
- [ ] **[Pending]** Be able to act on withdrawn consent and objections. *(s. 14)*
- [ ] **[Pending]** Reply in writing within one month. This can be extended by two more months if you tell the person within the first month. *(s. 17, as amended)*
- [ ] **[Pending]** Do not charge a fee unless DPA rules allow it. *(s. 17, as amended)*
- [ ] **[Pending]** If you refuse, give reasons and mention the right to appeal to the DPA. *(s. 17, as amended)*

### 11. Marketing messages

- [ ] **[Pending]** Send marketing messages only to people who agreed to receive them. *(s. 27)*
- [ ] **[Pending]** Say who is sending the message, and include a free way to opt out every time. *(s. 27)*

### 12. Handover to the client

- [ ] **[Good practice]** Put the domain, hosting and data in the client's own accounts.
- [ ] **[Good practice]** Remove developer access that is no longer needed.
- [ ] **[Good practice]** Delete test data and local copies of real data.
- [ ] **[Good practice]** Give the client the data record, breach plan and review date.

## Small site? Start with these five

1. Remove form fields you do not need.
2. Publish an honest privacy policy that matches what the site does.
3. Turn on two-factor login for admin, hosting, domain and email.
4. Fill in the one-page data record.
5. Decide when old enquiries are deleted, then delete them.

This is a starting point, not full compliance.

## About penalties

When Part VII comes into force, a controller or processor that fails to follow a DPA directive can face a penalty of up to **LKR 10 million for each non-compliance**, with an additional penalty for repeated failures. *(s. 38)*

## Limitations

- It covers typical business websites and small apps. Banks, hospitals, schools and public bodies have further duties.
- It leaves out some exceptions and details to stay short.
- DPA rules, directives and guidelines may add requirements.
- The Sinhala text of the Act prevails if the language versions differ. This checklist was made from the English text.
- Completing it does not prove that a website is compliant.

## Sources

- [Personal Data Protection Act, No. 9 of 2022](https://www.parliament.lk/uploads/acts/gbills/english/6242.pdf) (PDF)
- [Personal Data Protection (Amendment) Act, No. 22 of 2025](https://www.dpa.gov.lk/acts/22-2025_E_251104_201549%20%281%29.pdf) (PDF)
- [DPA: background and commencement status](https://www.dpa.gov.lk/background.php), including Gazette Extraordinary No. 2498/16 of 22 July 2026

## Corrections

Found a mistake or a newer rule? Open an issue with the section number and a link to the official source. Please do not include personal data.

## Author and licence

Made by [Dhananjana Keshara (D. Kezara)](https://github.com/d-keshara). Released under the [MIT License](LICENSE), so you can use and adapt it for client work.
