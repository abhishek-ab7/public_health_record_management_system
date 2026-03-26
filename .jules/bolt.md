## 2024-03-26 - [Optimize sequential Mongoose queries in Auth verification]
**Learning:** The authentication controller was making sequential `findById` queries for three different models (Admin, Patient, Doctor) just to check existence, which creates unnecessary database roundtrips and Mongoose object instantiations.
**Action:** Use `Promise.all` with `Model.exists()` for parallel lightweight existence checks when verifying user roles from decoded JWT tokens.
