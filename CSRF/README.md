# Cross-Site Request Forgery (CSRF)
Cross-site request forgery (also known as CSRF) is a web security vulnerability that allows an attacker to induce users to perform actions that they do not intend to perform.

## Labs completed

| # | Lab Name | Category | Status |
|---|---|---|---|
| 1 | CSRF vulnerability with no defenses | CSRF | ✅ Solved |
| 2 | CSRF where token validation depends on request method | CSRF | ✅ Solved |
| 3 | CSRF where token validation depends on token being present | CSRF | ✅ Solved |
| 4 | CSRF where token is not tied to user session | CSRF | ✅ Solved |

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


### Lab 2 - CSRF where token validation depends on request method

**Vulnerability:** The email-change endpoint checks the CSRF token only on POST requests. The same endpoint also accepts a GET request with the new email in the URL, and it processes that request without any token check.

**Root cause:**
The endpoint identifies the user by the session cookie, which the browser sends automatically with every request to the site. The CSRF token is a hidden field in the form, and the server checks it only for POST. Because the GET version skips that check, a forged GET request that carries the victim's cookie is accepted.

**Impact:** An attacker can change the victim's email address by sending a forged request that uses the victim's own session cookie, even though the attacker never sees or uses the cookie directly. The victim's username and password remain unchanged, so the victim can still log in. The victim only needs to visit the attacker's page while logged in, and the request is sent automatically. The changed email matters because it could be used to request a password reset, which would let the attacker take over the account. I did not test that step, so it's written here as a possibility, not a demonstrated result.

**Payload:**
```html
<form method="GET" action="WEBSITE_ID/my-account/change-email">
<input type="hidden" name="email" value="pwn@user.net">
<script>
document.forms[0].submit();
</script>
</form>
```

**Remediation:** Check the CSRF token on every request that changes data, not just on POST. Also, the email change should accept only POST. GET puts data in the URL, where it can appear in browser history, server logs, and the Referer header, and GET is meant for reading data, not changing it.


### Lab 3 - CSRF where token validation depends on token being present

**Vulnerability:** The email-change endpoint checks the CSRF token only when the token is present. If the token is absent from body, then the server performs no validation, regardless of the request method.

**Root cause:**
The endpoint identifies the user by the session cookie, which the browser sends automatically with every request to the site. The CSRF token is a hidden field in the form, and the server checks it when it is present in the body. The method doesn't affect the check, because the check depends only on the token's presence. When the field is removed, the server skips validation.

**Impact:** An attacker can change the victim's email address by sending a forged request that uses the victim's own session cookie, even though the attacker never sees or uses the cookie directly. The victim's username and password remain unchanged, so the victim can still log in. The victim only needs to visit the attacker's page while logged in, and the request is sent automatically. The changed email matters because it could be used to request a password reset, which would let the attacker take over the account. I did not test that step, so it's written here as a possibility, not a demonstrated result.

**Payload:**
```html
<form action="WEBSITE_ID/my-account/change-email" method="POST">
    <input type="email" name="email" value="pwn@user.net">
<script>
    document.forms[0].submit();
</script>
</form>
```

**Remediation:** The server should require the CSRF token on every request that changes data, not only when the field is present. It should check that the token matches the one issued to the user's session, and reject the request if the token is missing or wrong. A forged request has no valid token to send, so it fails, and the email stays the same.

### Lab 4 - CSRF where token is not tied to user session

**Vulnerability:** The email-change endpoint accepts any valid CSRF token issued by the site, even one issued to a different session. An attacker can therefore change the victim's email using a token from the attacker's own account.

**Root cause:** The endpoint identifies the user by the session cookie, which the browser sends automatically with every request. The CSRF token is a hidden form field that the server checks for authenticity, but it never checks that the token belongs to the session making the request.

**Impact:** An attacker can change the victim's email address by sending a forged request that uses the victim's own session cookie, even though the attacker never sees or uses the cookie directly. The victim's username and password remain unchanged, so the victim can still log in. The victim only needs to visit the attacker's page while logged in, and the request is sent automatically. The changed email matters because it could be used to request a password reset, which would let the attacker take over the account. I did not test that step, so it's written here as a possibility, not a demonstrated result.

**Payload:**
```html
<form method="POST" action="WEBSITE_ID/my-account/change-email">
    <input type="email" name="email" value="pwn@user.net">
    <input type="hidden" name="csrf" value="CSRF_TOKEN">
    <script>
        document.forms[0].submit();
    </script>
</form>
```

**Remediation:** The server should bind each CSRF token to the session it was issued for. On each state-changing request, it should verify that the submitted token matches the one stored for the current session, and reject any request where the token is missing or was issued to a different session.
