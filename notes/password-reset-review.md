# Spec Review: Password Reset (Draft)

**Date:** 2026-12-24
**Draft reviewed:**
> Password reset (draft). Users can reset their password by email. The link expires soon. After resetting, users are logged in. Passwords must be secure. Too many attempts are blocked.

## Questions

- **Q1: What does "soon" mean for link expiry?**
  - **Group:** Limits
  - **Why it matters:** You cannot test an undefined time limit.
  - **Suggested answer:** I suggest 30 minutes; is that okay?
  - **Test case:** Use the link just before and just after the agreed limit.

- **Q2: Can a link be used twice?**
  - **Group:** Security
  - **Why it matters:** Reuse is a security risk.
  - **Suggested answer:** I suggest one-time use only; is that okay?
  - **Test case:** Open the same link twice (the second try should fail).

- **Q3: What if the email is not registered?**
  - **Group:** Security
  - **Why it matters:** Different messages reveal who has an account.
  - **Suggested answer:** I suggest showing the same generic message either way; is that okay?
  - **Test case:** Request a reset for an unknown email and compare the message with a real email.

- **Q4: What does the user see after requesting?**
  - **Group:** Results
  - **Why it matters:** Missing result.
  - **Suggested answer:** I suggest showing "Check your email for a reset link." within 2 seconds; is that okay?
  - **Test case:** Request a reset and check the message text and timing.

- **Q5: What are the password rules?**
  - **Group:** Limits
  - **Why it matters:** "Secure" is undefined.
  - **Suggested answer:** I suggest at least 8 characters, with 1 number and 1 symbol; is that okay?
  - **Test case:** Run boundary tests on length and character rules.

- **Q6: Can the new password equal the old one?**
  - **Group:** Security
  - **Why it matters:** Policy gap.
  - **Suggested answer:** I suggest blocking reuse of the old password; is that okay?
  - **Test case:** Submit the old password as the new password.

- **Q7: Are other sessions signed out after a reset?**
  - **Group:** Security
  - **Why it matters:** Stolen sessions would survive.
  - **Suggested answer:** I suggest signing out all other active sessions after a reset; is that okay?
  - **Test case:** Log in on two browsers, reset on one, and check if the other is signed out.

- **Q8: How many attempts are "too many" and for how long?**
  - **Group:** Limits
  - **Why it matters:** You cannot test an undefined limit.
  - **Suggested answer:** I suggest blocking after 5 attempts for 15 minutes; is that okay?
  - **Test case:** Try N and N+1 attempts, then wait out the block and try again.

- **Q9: Is the block per account, per IP, or both?**
  - **Group:** Security
  - **Why it matters:** Different tests and risks.
  - **Suggested answer:** I suggest blocking per account and per IP; is that okay?
  - **Test case:** Trigger the block, then repeat from a second network.

- **Q10: What email content is sent, in which languages?**
  - **Group:** Results
  - **Why it matters:** Contents are testable behaviour.
  - **Suggested answer:** I suggest the subject "Reset your password", a working link, and the user's chosen language; is that okay?
  - **Test case:** Check the email subject, link, and language.

- **Q11: What happens if the user is already logged in?**
  - **Group:** Flow
  - **Why it matters:** Unclear flow.
  - **Suggested answer:** I suggest redirecting to Change Password (or logging out first); is that okay?
  - **Test case:** Request a reset while signed in.

- **Q12: Is "logged in after reset" wanted for every account type?**
  - **Group:** Flow
  - **Why it matters:** Admin accounts may need stricter rules.
  - **Suggested answer:** I suggest auto-login for normal users only, and normal login with extra verification for admins; is that okay?
  - **Test case:** Reset an admin account and check if it follows the stricter rule.
