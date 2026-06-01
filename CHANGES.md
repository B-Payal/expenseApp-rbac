# Changes.md

## 1. Role Gap Audit

Using the regular user account, the following actions were accessible before fixes:

* PUT `/api/expenses/:id/approve`
* PUT `/api/expenses/:id/reject`
* DELETE `/api/expenses/:id`
* GET `/api/expenses`
* GET `/api/users`
* PUT `/api/users/:id/role`
* Editing another user's expense

---

## 2. Root Cause Analysis

* Sensitive routes had `authMiddleware` but no role-based authorization.
* User management routes lacked admin-only restrictions.
* Expense modification routes lacked ownership checks.
* JWT must include `role` so role middleware can work properly.

---

## 3. Access Model

| Action            | Allowed Roles        |
| ----------------- | -------------------- |
| Submit Expense    | user, manager, admin |
| View Own Expenses | user, manager, admin |
| View All Expenses | manager, admin       |
| Approve Expense   | manager, admin       |
| Reject Expense    | manager, admin       |
| Delete Expense    | admin                |
| View All Users    | admin                |
| Change User Role  | admin                |
| View Own Profile  | user, manager, admin |

---

## 4. What I Fixed

### Added Role Middleware

```javascript
export const requireRole = (...allowedRoles) => {
  return (req, res, next) => {
    if (!req.user) return res.status(401).json({ message: "Not authenticated." });

    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({ message: "Access denied." });
    }

    next();
  };
};
```

### Applied Restrictions

* Approve Expense → manager, admin
* Reject Expense → manager, admin
* View All Expenses → manager, admin
* Delete Expense → admin
* View All Users → admin
* Change User Role → admin

### Added Ownership Check

```javascript
const isOwner = expense.submittedBy.toString() === req.user.userId;
const isPrivileged = ["manager", "admin"].includes(req.user.role);

if (!isOwner && !isPrivileged) {
  return res.status(403).json({
    message: "You can only modify your own expenses."
  });
}
```

---

## 5. Verification Results

| Scenario                          | Expected | Actual |
| --------------------------------- | -------- | ------ |
| User approves expense             | 403      | 403    |
| User deletes expense              | 403      | 403    |
| User changes role                 | 403      | 403    |
| User edits another user's expense | 403      | 403    |
| Manager approves expense          | 200      | 200    |
| Manager changes role              | 403      | 403    |
| Admin deletes expense             | 200      | 200    |
| Admin changes role                | 200      | 200    |
