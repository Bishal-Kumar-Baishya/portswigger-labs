# Cross-Site Request Forgery (CSRF)
Cross-site request forgery (also known as CSRF) is a web security vulnerability that allows an attacker to induce users to perform actions that they do not intend to perform.

## Labs completed

| # | Lab Name | Category | Status |
|---|---|---|---|
| 1 | CSRF vulnerability with no defenses | CSRF | ✅ Solved |

## Key Techniques

### Lab 1 - CSRF vulnerability with no defenses
The website provides way to change a email of an user, by logging as that user.

**Vulnerability:** The website does not have any protection like to identify where it came from, any CSRF tokens or SameSite cookies.

**Root cause:**
The email-change endpoint identifies the user only by the session cookie. The browser attaches that cookie to every request sent to the site, even when the request starts on another website. The endpoint never checks for a CSRF token, a secret value that the site's own form includes and the server verifies. Without that check, the server can't tell a request the user made from its own page apart from one a different site forged.

**Impact:** An attacker can change the victim's email address by sending a forged request that uses the victim's own session cookie, even though the attacker never sees or uses the cookie directly. The victim's username and password remain unchanged, so the victim can still log in. The victim only needs to visit the attacker's page while logged in, and the request is sent automatically. The changed email matters because it could be used to request a password reset, which would let the attacker take over the account. I did not test that step, so it's written here as a possibility, not a demonstrated result.
**Steps to reproduce:**

**Payload:**
```html
<form action="WEBSITE_ID/my-account/change-email" method="POST">
    <input type="hidden" name="email" value="pwn@user.net">
</form>
<script>
    document.forms[0].submit();
</script>
```

**Remediation:** The main fix is a CSRF token: the server generates a secret, unpredictable value for each user session, includes it in every form that changes account data, and rejects any email-change request that doesn't send back a matching value. This addresses the root cause because the forged request from the attacker's page can't include a token it has no way to read. Checking the Origin or Referer header and setting SameSite cookies can be added as backup measures, since each one helps but can be missing or bypassed on its own.