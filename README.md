## 🧾 Review Booking Details Page – Root Cause Analysis

### 📌 Introduction
During exploratory testing of the **Review Booking Details page**, recurring inconsistencies were observed between **backend API validation metadata** and **frontend behavior**.

These findings indicate an **architectural misalignment rather than isolated defects**.

---

### ⚠ Core Issue
The frontend does not consistently enforce **backend-defined validation rules and error states**.

As a result:

- API validation constraints are **not applied at the field level**
- **Generic error popups** are shown instead of contextual inline messages
- Backend error statuses are **not accurately reflected in the UI**

---

### 🏗 Architectural Gaps Identified

#### A. Partial Consumption of Backend Metadata

The backend provides validation metadata such as:

- `min_len`
- `max_len`
- `data_type`
- `mandatory`
- `ERROR_STATUS`
- `ErrorCode`

However, these constraints are **not dynamically enforced by the frontend**.

**Impact Examples**

- Character limits are **not restricted at input level**
- **Letters-only validation** is not enforced
- **Session expiration** appears as an unrelated retry message

---

#### B. Lack of Centralized Validation & Error Handling

Validation rules do not appear to be **fully metadata-driven**.

Observed behavior includes:

- Field validation triggered **only after submission**
- Backend errors handled via **generic popups**
- **No defined priority logic** when multiple API status indicators are present

---

### 🔎 Supporting Evidence

Observed defects include:

- Name field exceeds **max_len (25)**
- **min_len (2)** not enforced
- `inputLettersOnly` not validated at input level
- Generic popup for validation failures
- Session expiration displayed as **price refresh message**
- Similar behavior across **multiple major input fields**

Reference: **UI/UX Findings – RN – Row 54–58**

These patterns indicate **systemic architectural gaps rather than isolated UI bugs**.

---

### ⚠ Risk Assessment

If left unresolved, this may lead to:

- Increased **booking drop-off**
- Confusing **validation feedback**
- Unnecessary **backend validation load**
- Inconsistent **error communication**
- Reduced **user trust**

---

### 🛠 Recommendations

Introduce a **centralized metadata-driven validation framework**.

Key improvements:

- Dynamically enforce `min_len`, `max_len`, `data_type`, and `mandatory`
- Implement **real-time field-level validation**
- Define a **clear error-handling hierarchy**
- Map backend validation errors to **specific fields instead of global popups**
- Align frontend behavior strictly with **API contract definitions**

---

### 📈 Expected Impact

Implementing these changes will:

- Improve **validation consistency**
- Reduce **user confusion during checkout**
- Lower **backend validation overhead**
- Enhance **system reliability**
- Increase **booking completion rates**
