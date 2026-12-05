# Hospital-Database
Database to hold all patients and staff and Doctors
## 🔗 Database Relationships

The Hospital Management System database contains relationships between its entities. These relationships define how departments, doctors, patients, appointments, prescriptions, and bills are connected.

### Relationship Summary

| No. | Relationship | Cardinality | Description |
|---|---|---|---|
| 1 | Department – Doctor | 1:N | One department can have many doctors, but each doctor belongs to one department. |
| 2 | Department – Nurse | 1:N | One department can have many nurses, but each nurse belongs to one department. |
| 3 | Doctor – Appointment | 1:N | One doctor can have many appointments, but each appointment is assigned to one doctor. |
| 4 | Patient – Appointment | 1:N | One patient can book many appointments, but each appointment belongs to one patient. |
| 5 | Patient – Patient_Phone | 1:N | One patient can have multiple phone numbers, but each phone number record belongs to one patient. |
| 6 | Patient – Medical_Record | 1:N | One patient can have many medical records, but each medical record belongs to one patient. |
| 7 | Appointment – Prescription | 1:N | One appointment can have multiple prescriptions, but each prescription belongs to one appointment. |
| 8 | Appointment – Bill | 1:1 | Each appointment is associated with one bill, and each bill belongs to one appointment. |
| 9 | Prescription – Prescription_Medicine | 1:N | One prescription can contain multiple medicine entries, but each entry belongs to one prescription. |
| 10 | Medicine – Prescription_Medicine | 1:N | One medicine can appear in many prescription entries, but each entry refers to one medicine. |
| 11 | Patient – Bill | 1:N | One patient can have multiple bills, but each bill belongs to one patient. |

### Special Database Concepts

- **Weak Entity:** `Medical_Record` depends on `Patient` for identification. Its composite primary key consists of `Patient_ID` and `Record_No`.
- **Junction Table:** `Prescription_Medicine` connects `Prescription` and `Medicine`, resolving their many-to-many relationship.
- **Multivalued Attribute:** Patient phone numbers are stored in a separate `Patient_Phone` table because one patient can have multiple phone numbers.
- **One-to-One Relationship:** `Appointment` and `Bill` have a one-to-one relationship, enforced by a unique constraint on `Appointment_ID` in the `Bill` table.

### Cardinality Explanation

- **1:1 (One-to-One):** One record is associated with one record in another entity.
- **1:N (One-to-Many):** One record can be associated with multiple records in another entity.
- **N:1 (Many-to-One):** Multiple records are associated with one record in another entity.
- **M:N (Many-to-Many):** Multiple records in one entity can be associated with multiple records in another entity. This relationship is implemented using a junction table.
