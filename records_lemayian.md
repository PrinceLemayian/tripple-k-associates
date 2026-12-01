# Library System Records (Tripple K Associates)

These are the things (entities) I think the library system needs to keep track of. For each one I wrote what it is, the fields we store, and some example records.

Entities:

1. Book
2. DigitalResource
3. Member
4. Loan
5. Reservation
6. Fine
7. Publisher
8. Category
   Note: the IDs ending in `_ID` (like Publisher_ID) are how one table points to another. For example a Book has a Publisher_ID so we know which publisher it came from without typing the publisher details again.

---

## 1. Book

A physical book in the firm's library.

Fields:

- Book_ID (unique ID for the book)
- Title
- Author
- ISBN
- Publisher_ID (links to Publisher)
- Publication_Year
- Edition
- Category_ID (links to Category)
- Total_Copies (how many copies the firm owns)
- Available_Copies (how many are on the shelf right now)
- Location (shelf or section)
- Status (Available / On Loan / Reserved / Damaged)
  Example records:

| Book_ID | Title                                           | Author                | ISBN              | Publisher_ID | Publication_Year | Edition | Category_ID | Total_Copies | Available_Copies | Location  | Status    |
| ------- | ----------------------------------------------- | --------------------- | ----------------- | ------------ | ---------------- | ------- | ----------- | ------------ | ---------------- | --------- | --------- |
| B001    | Muigai on the Law of Succession in Kenya        | Githu Muigai          | 978-9966-7262-0-5 | PUB002       | 2017             | 2nd     | CAT001      | 3            | 2                | Shelf A-1 | Available |
| B002    | The Constitution of Kenya 2010: Annotated       | Yash Ghai & Jill Ghai | 978-9966-028-16-6 | PUB001       | 2016             | 3rd     | CAT002      | 4            | 3                | Shelf A-2 | Available |
| B003    | Conduct and Etiquette at the Bar (LSK Edition)  | Law Society of Kenya  | 978-9966-028-00-5 | PUB001       | 2020             | 5th     | CAT003      | 2            | 1                | Shelf C-1 | Available |
| B004    | Kenya Company Law and Practice                  | Fredrick Oduya        | 978-9966-7262-3-6 | PUB002       | 2021             | 1st     | CAT004      | 1            | 0                | Shelf B-2 | On Loan   |
| B005    | Halsbury's Laws of England (Vol. 12 - Contract) | Lord Hailsham         | 978-0-406-03512-4 | PUB003       | 2018             | 5th     | CAT005      | 1            | 0                | Shelf D-1 | Reserved  |

---

## 2. DigitalResource

An electronic item, like a PDF, a template, an article or a training video.

Fields:

- Resource_ID
- Title
- Author (person or organisation that made it)
- Resource_Type (E-Book / PDF / Template / Article / Video)
- Category_ID (links to Category)
- File_Format (PDF, DOCX, MP4 etc.)
- File_URL (where the file is stored)
- Access_Level (Firm-wide / Department-only / Partner-only)
- Date_Added
- Last_Updated
- Status (Active / Archived)
  Example records:

| Resource_ID | Title                                                  | Author                          | Resource_Type | Category_ID | File_Format | File_URL                                            | Access_Level    | Date_Added | Last_Updated | Status |
| ----------- | ------------------------------------------------------ | ------------------------------- | ------------- | ----------- | ----------- | --------------------------------------------------- | --------------- | ---------- | ------------ | ------ |
| DR001       | Standard Conveyancing Checklist (Freehold & Leasehold) | Tripple K Associates (Internal) | Template      | CAT006      | DOCX        | /resources/templates/conveyancing_checklist_v4.docx | Firm-wide       | 2024-02-01 | 2026-09-10   | Active |
| DR002       | Employment and Labour Relations Act, Annotated         | Kenya Law Reform Commission     | PDF           | CAT007      | PDF         | /resources/statutes/elra_annotated_2023.pdf         | Firm-wide       | 2023-05-15 | 2024-01-20   | Active |
| DR003       | Judicial Review Practice Guide, High Court of Kenya    | Judiciary of Kenya              | PDF           | CAT008      | PDF         | /resources/guides/judicial_review_guide_2022.pdf    | Firm-wide       | 2022-11-01 | 2022-11-01   | Active |
| DR004       | Introduction to Arbitration under the NCIA Rules       | NCIA                            | Video         | CAT009      | MP4         | /resources/video/ncia_arbitration_intro.mp4         | Partner-only    | 2025-03-10 | 2025-03-10   | Active |
| DR005       | KRA Tax Dispute Resolution Handbook 2024               | Kenya Revenue Authority         | PDF           | CAT010      | PDF         | /resources/tax/kra_dispute_resolution_2024.pdf      | Department-only | 2024-07-01 | 2024-07-01   | Active |

---

## 3. Member

Someone who is allowed to borrow from the library, like an advocate, paralegal, secretary or pupil.

Fields:

- Member_ID
- Full_Name
- Role (Senior Partner / Partner / Associate / Paralegal / Legal Secretary / Pupil / Other)
- Department
- Email
- Phone
- LSK_Number (practising certificate number, only for advocates, empty for everyone else)
- Date_Joined
- Active (Yes / No)
- Max_Loans_Allowed (how many things they can borrow at once)
  Example records:

| Member_ID | Full_Name           | Role            | Department                      | Email                           | Phone            | LSK_Number       | Date_Joined | Active | Max_Loans_Allowed |
| --------- | ------------------- | --------------- | ------------------------------- | ------------------------------- | ---------------- | ---------------- | ----------- | ------ | ----------------- |
| M001      | Lemayian Ole Riamet | Associate       | Litigation & Dispute Resolution | <lemayian@tripplekassociates.com> | +254 712 000 001 | LSK/A/2025/04821 | 2025-03-01  | Yes    | 5                 |
| M002      | Achieng Otieno      | Senior Partner  | Corporate & Commercial          | <a.otieno@tripplekassociates.com> | +254 712 000 002 | LSK/A/2008/01234 | 2010-06-01  | Yes    | 10                |
| M003      | Dennis Kiptoo       | Paralegal       | Employment & Labour             | <d.kiptoo@tripplekassociates.com> | +254 712 000 003 | null             | 2024-01-10  | Yes    | 3                 |
| M004      | Fatuma Yusuf        | Legal Secretary | Conveyancing & Property         | <f.yusuf@tripplekassociates.com>  | +254 712 000 004 | null             | 2021-04-22  | Yes    | 2                 |
| M005      | Waweru Kamau        | Partner         | Tax & Revenue                   | <w.kamau@tripplekassociates.com>  | +254 712 000 005 | LSK/A/2015/03312 | 2016-09-15  | Yes    | 10                |

---

## 4. Loan

A record of a member borrowing a book or digital resource.

Fields:

- Loan_ID
- Member_ID (links to Member)
- Item_ID (the Book_ID or Resource_ID that was borrowed)
- Item_Type (Book / DigitalResource, so we know which table Item_ID belongs to)
- Date_Borrowed
- Due_Date
- Date_Returned (null if not returned yet)
- Status (Active / Returned / Overdue)
- Renewed (Yes / No)
- Renewed_Count (how many times it was renewed)
  Example records:

| Loan_ID | Member_ID | Item_ID | Item_Type       | Date_Borrowed | Due_Date   | Date_Returned | Status   | Renewed | Renewed_Count |
| ------- | --------- | ------- | --------------- | ------------- | ---------- | ------------- | -------- | ------- | ------------- |
| L001    | M001      | B002    | Book            | 2026-11-01    | 2026-11-15 | 2026-11-14    | Returned | No      | 0             |
| L002    | M002      | B004    | Book            | 2026-11-20    | 2026-12-04 | null          | Active   | No      | 0             |
| L003    | M003      | DR002   | DigitalResource | 2026-10-05    | 2026-10-19 | null          | Overdue  | Yes     | 1             |
| L004    | M005      | B003    | Book            | 2026-11-25    | 2026-12-09 | null          | Active   | No      | 0             |
| L005    | M004      | DR001   | DigitalResource | 2026-11-28    | 2026-12-12 | null          | Active   | No      | 0             |
| L006    | M004      | B001    | Book            | 2026-10-01    | 2026-10-15 | 2026-10-20    | Returned | No      | 0             |

---

## 5. Reservation

When a member asks to hold an item that is not available right now.

Fields:

- Reservation_ID
- Member_ID (links to Member)
- Item_ID (Book_ID or Resource_ID)
- Item_Type (Book / DigitalResource)
- Date_Reserved
- Expiry_Date (the reservation ends on this date if the item is not collected)
- Status (Pending / Ready for Collection / Collected / Cancelled / Expired)
- Notified (Yes / No, whether we told the member it is ready)
  Example records:

| Reservation_ID | Member_ID | Item_ID | Item_Type       | Date_Reserved | Expiry_Date | Status               | Notified |
| -------------- | --------- | ------- | --------------- | ------------- | ----------- | -------------------- | -------- |
| R001           | M003      | B004    | Book            | 2026-11-21    | 2026-12-05  | Pending              | No       |
| R002           | M001      | B005    | Book            | 2026-11-28    | 2026-12-12  | Ready for Collection | Yes      |
| R003           | M005      | DR005   | DigitalResource | 2026-10-01    | 2026-10-15  | Expired              | Yes      |

---

## 6. Fine

A penalty charged when something is returned late, lost or damaged.

Fields:

- Fine_ID
- Loan_ID (links to Loan)
- Member_ID (links to Member)
- Fine_Type (Overdue / Lost Item / Damaged Item)
- Days_Overdue (0 for lost or damaged items)
- Amount_KES
- Date_Issued
- Date_Paid (null if not paid)
- Status (Unpaid / Paid / Waived)
- Waived_By (Member_ID of the partner or librarian who waived it, null if not waived)
  Example records:

| Fine_ID | Loan_ID | Member_ID | Fine_Type    | Days_Overdue | Amount_KES | Date_Issued | Date_Paid  | Status | Waived_By |
| ------- | ------- | --------- | ------------ | ------------ | ---------- | ----------- | ---------- | ------ | --------- |
| F001    | L003    | M003      | Overdue      | 42           | 420        | 2026-11-30  | null       | Unpaid | null      |
| F002    | L006    | M004      | Overdue      | 5            | 50         | 2026-10-20  | 2026-10-21 | Paid   | null      |
| F003    | L001    | M001      | Damaged Item | 0            | 800        | 2026-11-14  | null       | Waived | M002      |

The overdue rate I used is KES 10 per day (so 42 days = 420, 5 days = 50).

---

## 7. Publisher

The company or organisation that published a book or resource.

Fields:

- Publisher_ID
- Name
- Country
- Website
- Contact_Email
- Specialisation (Legal / General / Academic / Government / Internal)
  Example records:

| Publisher_ID | Name                                           | Country      | Website              | Contact_Email                  | Specialisation |
| ------------ | ---------------------------------------------- | ------------ | -------------------- | ------------------------------ | -------------- |
| PUB001       | Law Society of Kenya (LSK) Publications        | Kenya        | <www.lsk.or.ke>        | <publications@lsk.or.ke>         | Legal          |
| PUB002       | LawAfrica Publishing Ltd                       | Kenya        | <www.lawafrica.com>    | <orders@lawafrica.com>           | Legal          |
| PUB003       | LexisNexis                                     | South Africa | <www.lexisnexis.co.za> | <orders@lexisnexis.co.za>        | Legal          |
| PUB004       | Kenya Law (National Council for Law Reporting) | Kenya        | <www.kenyalaw.org>     | <info@kenyalaw.org>              | Government     |
| PUB005       | Tripple K Associates (Internal)                | Kenya        | null                 | <library@tripplekassociates.com> | Internal       |

---

## 8. Category

A label used to group books and resources by practice area or subject.

Fields:

- Category_ID
- Name
- Description
- Parent_Category_ID (only used for sub-categories, otherwise null)
  Example records:

| Category_ID | Name                               | Description                                                                                    | Parent_Category_ID |
| ----------- | ---------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------ |
| CAT001      | Succession & Probate               | Law of Succession Act, administration of estates, probate practice                             | null               |
| CAT002      | Constitutional Law                 | Constitution of Kenya 2010, Bill of Rights, devolution, constitutional petitions               | null               |
| CAT003      | Professional Ethics & Conduct      | Advocates Act, LSK rules, conduct and etiquette at the bar                                     | null               |
| CAT004      | Corporate & Commercial             | Companies Act 2015, partnerships, joint ventures, commercial contracts                         | null               |
| CAT005      | Reference                          | Legal dictionaries, Halsbury's Laws, citation guides, law report indices                       | null               |
| CAT006      | Conveyancing & Property            | Land Act 2012, Land Registration Act 2012, leases, transfers, searches                         | null               |
| CAT007      | Employment & Labour                | Employment Act 2007, Labour Relations Act 2007, Employment and Labour Relations Court practice | null               |
| CAT008      | Civil Litigation & Judicial Review | Civil Procedure Act, Civil Procedure Rules 2010, judicial review                               | null               |
| CAT009      | Arbitration & ADR                  | Arbitration Act 1995, NCIA Rules, mediation                                                    | null               |
| CAT010      | Tax & Revenue                      | Income Tax Act, VAT Act 2013, Tax Procedures Act 2015, KRA disputes                            | null               |
| CAT011      | Banking & Finance                  | Banking Act, Central Bank of Kenya Act, securities regulation                                  | CAT004             |
| CAT012      | Environment & Land                 | Environment and Land Court Act, EMCA                                                           | CAT006             |

---

## Assumptions

- All money is in Kenyan Shillings (KES).
- LSK_Number is only filled in for advocates. For paralegals, secretaries and other staff it is null.
- Categories follow Kenyan statutes and courts.
- When a loan is renewed we update the same loan record instead of making a new one.
- The books, ISBNs and people in the examples are made up to look realistic. They are not real data.
