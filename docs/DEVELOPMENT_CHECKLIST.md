# Development Checklist

Use this checklist when preparing a change for review.

## Before coding

- [ ] Identify the user flow or API behavior being changed.
- [ ] Check the related frontend API module and backend route/controller.
- [ ] Confirm whether the data model or API documentation also needs an update.

## Implementation

- [ ] Keep the change focused on one feature or fix.
- [ ] Validate untrusted request data on the server.
- [ ] Preserve authentication and role-based authorization checks.
- [ ] Handle loading, empty, and error states in the UI where relevant.
- [ ] Avoid logging passwords, tokens, or personal data.

## Verification

- [ ] Install dependencies if needed.
- [ ] Run the frontend production build with `npm run build` from `frontend/`.
- [ ] Start the backend using the documented development command.
- [ ] Manually test the affected user flow or endpoint.
- [ ] Check `git diff` for accidental secrets, generated files, and unrelated changes.

## Before pushing

- [ ] Update relevant documentation.
- [ ] Use a descriptive commit message.
- [ ] Confirm `.env` files and `node_modules/` are not staged.
