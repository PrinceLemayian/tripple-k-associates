# Library System Entities (Tripple K Associates)

These are the entities I think the library system needs to track. For each one I have listed the identifier and the attributes.

Note: fields ending in `_ID` that appear in the attributes of one entity (e.g. `Publisher_ID` on Book) are foreign keys. They point to the identifier of another entity, so we can link records without repeating data.

Entities:

1. Book
2. Digital Resource
3. Member
4. Loan
5. Reservation
6. Fine
7. Publisher
8. Category

---

## 1. Book

A physical book held in the firm's library.

**Identifiers:**

- `Book_ID` unique internal ID for each book
- `ISBN` globally unique per edition and can be used to look up a book directly

**Attributes:**

- Title
- Author
- ISBN
- Publisher_ID (foreign key → Publisher)
- Publication_Year
- Edition
- Category_ID (foreign key → Category)
- Total_Copies (how many copies the firm owns)
- Available_Copies (how many are on the shelf right now)
- Location (shelf or section)
- Status (Available / On Loan / Reserved / Damaged)

---

## 2. Digital Resource

An electronic item such as a PDF, template, article, or training video.

**Identifiers:**

- `Resource_ID` unique internal ID for each digital resource
- `File_URL` unique path to the file. No two resources share the same location

**Attributes:**

- Title
- Author
- Resource_Type (E-Book / PDF / Template / Article / Video)
- Category_ID (foreign key → Category)
- File_Format (PDF, DOCX, MP4, etc.)
- File_URL (path to where the file is stored)
- Access_Level (Firm-wide / Department-only / Partner-only)
- Date_Added
- Last_Updated
- Status (Active / Archived)

---

## 3. Member

A person authorised to borrow from the library such as an advocate, paralegal, secretary, or pupil.

**Identifiers:**

- `Member_ID` unique internal ID for each member
- `Email` unique per person in the firm
- `LSK_Number` unique across all advocates in Kenya (for advocates only and null for all other roles)

**Attributes:**

- Full_Name
- Role (Senior Partner / Partner / Associate / Paralegal / Legal Secretary / Pupil / Other)
- Department
- Email
- Phone
- LSK_Number (practising certificate number for advocates only)
- Date_Joined
- Active (Yes / No)
- Max_Loans_Allowed (maximum items they may borrow at one time)

---

## 4. Loan

A record of a member borrowing a book or digital resource.

**Identifier:**

- `Loan_ID` unique ID for each loan transaction

**Attributes:**

- Member_ID (foreign key → Member)
- Item_ID (the Book_ID or Resource_ID that was borrowed)
- Item_Type (Book / Digital Resource. Indicates which entity Item_ID belongs to)
- Date_Borrowed
- Due_Date
- Date_Returned (null if not yet returned)
- Status (Active / Returned / Overdue)
- Renewed (Yes / No)
- Renewed_Count (number of times the loan has been renewed)

---

## 5. Reservation

A hold placed by a member on an item that is currently unavailable.

**Identifier:**

- `Reservation_ID` unique ID for each reservation

**Attributes:**

- Member_ID (foreign key → Member)
- Item_ID (Book_ID or Resource_ID being reserved)
- Item_Type (Book / Digital Resource)
- Date_Reserved
- Expiry_Date (reservation lapses on this date if the item is not collected)
- Status (Pending / Ready for Collection / Collected / Cancelled / Expired)
- Notified (Yes / No for whether the member has been told the item is ready)

---

## 6. Fine

A penalty charged when an item is returned late, reported lost, or returned damaged.

**Identifier:**

- `Fine_ID` unique ID for each fine

**Attributes:**

- Loan_ID (foreign key → Loan)
- Member_ID (foreign key → Member)
- Fine_Type (Overdue / Lost Item / Damaged Item)
- Days_Overdue (0 for lost or damaged items)
- Amount_KES
- Date_Issued
- Date_Paid (null if not yet paid)
- Status (Unpaid / Paid / Waived)
- Waived_By (Member_ID of the partner or librarian who waived it and null if not waived)

---

## 7. Publisher

The company or organisation that published a book or resource.

**Identifiers:**

- `Publisher_ID` unique internal ID for each publisher
- `Name` unique as staff will mostly search by name

**Attributes:**

- Name
- Country
- Website
- Contact_Email
- Specialisation (Legal / General / Academic / Government / Internal)

---

## 8. Category

A label used to group books and resources by practice area or subject.

**Identifiers:**

- `Category_ID` unique internal ID for each category
- `Name` unique within the system

**Attributes:**

- Name
- Description
- Parent_Category_ID (foreign key → Category. Only set for sub-categories)

---

## Assumptions

- All monetary amounts are in Kenyan Shillings (KES).
- LSK_Number is populated only for advocate and is null for paralegals, secretaries, and other staff.
- Categories follow Kenyan statutes and courts.
- When a loan is renewed, the existing loan record is updated rather than a new record being created.
- The books, ISBNs, and people in the examples are illustrative and not real data.
