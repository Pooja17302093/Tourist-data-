# From Inquiry to Enrollment: An IT Institute Student Lead Tracker

**Headline:** *How many people who ask about our IT courses actually join?*

## What is this?

This is a sample database for an IT training institute. It keeps track of every person who asked about a course (an "inquiry") and shows whether they finally joined (got "enrolled").

It is made-up (synthetic) data. The names, phone numbers and fees are not real. You can use it for practice, demos, dashboards, reports or learning SQL and Excel.

## Files

- `it_institute_inquiries_enrollments.xlsx` - the data in Excel
- `it_institute_inquiries_enrollments.csv` - the same data as CSV (easy to load into any database)

## Size

- **2,500 rows** (one row = one inquiry)
- **12 columns**
- Inquiry dates: 1 Oct 2025 to 26 Oct 2026

## What each column means

| Column | Meaning |
|---|---|
| Inquiry_ID | Unique number for each inquiry (INQ00001...) |
| Inquiry_Date | Day the person first contacted the institute |
| Student_Name | Name of the person |
| Gender | Male or Female |
| Phone | 10-digit mobile number |
| City | City of the person (10 cities) |
| Course_Interested | Course they asked about (9 courses) |
| Inquiry_Source | How they found us (Website, Instagram, Justdial, etc.) |
| Counselor | Staff member who handled the inquiry |
| Status | Enrolled, Follow-up, Demo Attended, or Not Interested |
| Enrollment_Date | Day they joined (only for enrolled students) |
| Fee_Paid_INR | Amount paid in rupees (only for enrolled students) |

## Quick summary

- **935 people enrolled** (about 37% of all inquiries).
- 642 are still in follow-up, 288 attended a demo class, and 635 said they are not interested.
- Most popular courses among enrolled students: Full Stack Development (170), Python & Data Science (147), Java Programming (102).
- Top inquiry sources: Justdial, Google Ads and Instagram.
- Total fees collected from enrolled students: about Rs 2.42 crore (Rs 24,217,250).

## Things to know

- Enrollment_Date and Fee_Paid_INR are blank for people who did not enroll. This is on purpose.
- Fees can be a part payment (25%, 50% or 75%) or the full course fee.
- Do not use this data for real decisions. It is for learning and testing only.

## Ideas for use

- Find which inquiry source brings the most students.
- Compare counselors by how many inquiries they convert.
- Build a chart of monthly inquiries vs. enrollments.
- Practice SQL: `GROUP BY`, `COUNT`, `SUM` on course, city or counselor.
