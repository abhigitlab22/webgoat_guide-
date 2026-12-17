# OWASP WebGoat -- Step-by-Step Practical Challenge Guide

This README is a click-by-click companion to the WebGoat learning
document. It explains how to inspect each challenge using Burp Suite
Community Edition or browser Developer Tools. **Use only your own local
WebGoat/WebWolf instance, lesson-provided accounts, sample records, and
controlled test values.** The installed lesson is authoritative because
workflows vary by version.

## 1. Start WebGoat

Open a terminal and run:

``` bash
docker pull webgoat/webgoat
docker run -d --name webgoat -p 127.0.0.1:8080:8080 -p 127.0.0.1:9090:9090 webgoat/webgoat
docker ps
docker logs -f webgoat
```

Open `http://localhost:8080/WebGoat`. When a lesson asks for WebWolf,
open `http://localhost:9090/WebWolf`.

Stop the lab when finished:

``` bash
docker stop webgoat
docker rm webgoat
```

## 2. Configure Burp Suite

1.  Open Burp Suite Community Edition.
2.  Choose **Temporary project**, then **Use Burp defaults**, then
    **Start Burp**.
3.  Open **Proxy → Proxy settings** (or **Proxy → Options**, depending
    on version).
4.  Under **Proxy listeners**, enable a listener on `127.0.0.1` using an
    available port, for example `8081`.
5.  Avoid a port conflict: WebGoat commonly uses host port `8080`, so do
    not bind Burp and WebGoat to the same port.
6.  Configure your browser's manual proxy as host `127.0.0.1`, port
    `8081`, or use **Proxy → Intercept → Open browser** if available.
7.  Keep **Proxy → Intercept** turned off while browsing normally.
8.  Visit your local WebGoat URL and sign in with your training account.
9.  In Burp, open **Proxy → HTTP history**.
10. Perform one action in a lesson. Find the newest request in HTTP
    history and select it.
11. Inspect the request method, URL path, headers, cookies, query/form
    parameters, and body.
12. Inspect the response status, headers, and body.
13. Right-click your own local request and choose **Send to Repeater**
    if you need to compare controlled test cases.
14. In **Repeater**, change only the field specified by the lesson,
    click **Send**, and compare the response.
15. Never share session cookie values, passwords, or tokens.

If using Burp's default listener on `8080`, move WebGoat to another host
port, for example:

``` bash
docker run -d --name webgoat -p 127.0.0.1:8082:8080 -p 127.0.0.1:9090:9090 webgoat/webgoat
```

Then browse to `http://localhost:8082/WebGoat`.

## 3. Browser Developer Tools alternative

1.  Open WebGoat in Chrome or Edge.
2.  Press `F12` or `Ctrl + Shift + I`.
3.  Select **Network** and optionally enable **Preserve log**.
4.  Clear the request list.
5.  Perform one normal action in the lesson.
6.  Select the new request.
7.  Open **Headers** to inspect method, URL, status, and headers.
8.  Open **Payload** to inspect form or JSON values.
9.  Open **Cookies** to inspect cookie attributes; do not copy cookie
    values into reports.
10. Open **Response** or **Preview** to inspect the server's reply.
11. Use **Elements** to inspect HTML and hidden fields when relevant.
12. Compare the normal request with the lesson's controlled test.

## 4. Repeatable method for every challenge

1.  Read the lesson objective and identify what it asks you to
    demonstrate.
2.  Perform the normal action first.
3.  Capture the request in Burp **Proxy → HTTP history** or Developer
    Tools **Network**.
4.  Identify the relevant parameter, form field, URL path, cookie, or
    response.
5.  If the lesson requires a changed request, send your own local
    request to **Repeater**.
6.  Change only the value specified by the lesson.
7.  Send the request and compare the response with the normal request.
8.  Record what you actually observed.
9.  Explain the root cause, realistic impact, and mitigation.
10. Do not claim an exploit succeeded unless you observed the result in
    your own lab.

## 5. Challenge-by-challenge procedures

### 5.1 HTTP basics and request analysis

1.  Open the HTTP lesson.
2.  Open Burp **Proxy → HTTP history**.
3.  Clear or note existing entries.
4.  Perform the normal lesson action.
5.  Select the newest request to your local WebGoat host.
6.  Identify the method (GET/POST), path, status code, headers,
    parameters, and cookies.
7.  Inspect the response pane.
8.  If asked, send the request to Repeater and change only the lesson's
    sample value.
9.  Compare the two responses and explain what the server received and
    returned.

**Viva wording:** "I captured the normal request in Burp HTTP history,
inspected its method and parameters, and compared the response with the
controlled lesson request."

### 5.2 Client-side validation and hidden fields

1.  Open the form lesson.
2.  Press `F12`, then open **Elements**.
3.  Locate the form and the field mentioned by the lesson.
4.  Check whether it is hidden, disabled, or restricted by browser-side
    validation.
5.  Open **Network**, clear the list, and submit the form normally.
6.  Select the submission request and inspect **Payload**.
7.  Identify the relevant field name and value.
8.  Follow the lesson's approved method to alter only that sample value.
9.  Submit again and inspect the server response.
10. Record whether the server accepted or rejected it.
11. Explain why important validation must happen server-side.

**Viva wording:** "I inspected the form and submitted payload, then used
the lesson's controlled test to check whether the server repeated the
validation."

### 5.3 Authentication weaknesses

1.  Open the authentication lesson.
2.  Use only the training account or sample credentials supplied by
    WebGoat.
3.  Open Burp **Proxy → HTTP history**.
4.  Clear the history and submit the normal login form.
5.  Select the login request and inspect method, endpoint, and response.
6.  Do not copy or disclose the password or session token.
7.  Follow the lesson's specified login or recovery test.
8.  Compare only the permitted sample responses.
9.  Record any unnecessary account information revealed or missing
    protection demonstrated.
10. Explain the mitigation, such as rate limiting, safe reset tokens,
    and strong password hashing.

**Viva wording:** "I used the supplied test account, captured the login
or recovery request, and compared the responses required by the
exercise."

### 5.4 Session management and hijacking concepts

1.  Sign in with your own WebGoat lab account.
2.  Open Developer Tools → **Application → Cookies** (or the browser
    equivalent).
3.  Select the local WebGoat site.
4.  Observe the session cookie name and attributes; do not record its
    value.
5.  In Burp HTTP history, select a request made after login.
6.  Inspect its Cookie header to understand how the browser sends
    session information.
7.  Follow the lesson's controlled test for session rotation, expiry, or
    logout.
8.  Log out and observe the expected invalidation behaviour.
9.  Explain `Secure`, `HttpOnly`, and `SameSite`.
10. Do not use another person's session or test a real account.

**Viva wording:** "I inspected my own lab session cookie and observed
how it was used between requests and handled at logout."

### 5.5 Broken access control / IDOR

1.  Open the IDOR lesson and note the supplied test accounts and sample
    records.
2.  Sign in with the first test account.
3.  Open a sample record that account is allowed to view.
4.  In Burp HTTP history, find the request for that record.
5.  Inspect the URL path or request body and identify the record **ID**.
6.  Right-click and choose **Send to Repeater**.
7.  Replace the ID only with another sample record ID explicitly
    provided by the lesson.
8.  Click **Send** and inspect the response.
9.  Check whether access is denied or whether the other sample record is
    returned.
10. Record the actual result; do not claim success without evidence.
11. Explain that the server must verify ownership or permission for
    every record.

**Viva wording:** "I captured the request for my sample record,
identified its ID, and used the other lesson-provided sample ID in
Repeater to check whether the server enforced ownership."

### 5.6 SQL injection

1.  Open the SQL injection lesson and read its sample query.
2.  Identify the field or parameter that enters the query.
3.  Submit a normal sample value.
4.  In Burp HTTP history, select the request and inspect **Params** or
    the request body.
5.  Send it to Repeater.
6.  Replace only the relevant field with the controlled test input shown
    by WebGoat.
7.  Click **Send** and inspect the response.
8.  Compare it with the normal response and record whether query
    behaviour changed.
9.  Use only the lesson's local sample database; do not run destructive
    statements.
10. Explain how parameterised queries keep data separate from SQL
    instructions.

**Viva wording:** "I identified the input used by the sample query,
compared normal input with the lesson's controlled test, and observed
whether the query behaviour changed."

### 5.7 Cross-Site Scripting (XSS)

1.  Open the XSS lesson and identify its input field.
2.  Determine where the lesson says the input will appear.
3.  Open Developer Tools → **Network** and clear the list.
4.  Submit a normal value and inspect the request and response.
5.  Use only the harmless proof-of-concept value supplied by the lesson.
6.  Submit it only to your local WebGoat lesson.
7.  Observe whether the value is reflected immediately, stored and shown
    later, or inserted by client-side code.
8.  Use **Elements** to inspect the rendered DOM.
9.  Record whether the lesson demonstrates reflected, stored, or
    DOM-based XSS.
10. Explain context-aware output encoding and safe DOM methods such as
    `textContent`.

**Viva wording:** "I entered the lesson's harmless test value, observed
where it appeared, and inspected the DOM and response to identify the
XSS category."

### 5.8 Cross-Site Request Forgery (CSRF)

1.  Open the CSRF lesson and identify its state-changing action.
2.  Capture the normal action in Burp HTTP history.
3.  Inspect method, cookies, headers, and body.
4.  Look for the anti-CSRF token or origin information described by the
    lesson.
5.  Send the request to Repeater if the lesson asks for comparison.
6.  Follow only the supplied controlled test, such as the lesson's
    example request missing the expected protection.
7.  Compare the server's response with the normal request.
8.  Record whether the request was accepted or rejected.
9.  Explain anti-CSRF tokens and appropriate cookie settings.

**Viva wording:** "I inspected the normal state-changing request and
checked how the application verified that it came from its own
interface."

### 5.9 Command injection

1.  Open the command-injection lesson.
2.  Identify the input that the lesson says reaches a system operation.
3.  Capture a normal request in Burp HTTP history.
4.  Inspect the relevant parameter.
5.  Send it to Repeater if request comparison is required.
6.  Use only the harmless test value explicitly provided by WebGoat.
7.  Send it to the local application and observe the lesson's output.
8.  Record what the output demonstrates about input handling.
9.  Do not execute arbitrary operating-system commands, open shells, or
    read host files.
10. Explain why safe library functions and separated arguments are
    preferred over constructing shell commands.

**Viva wording:** "I traced the lesson input to the system-operation
feature and used its bounded test case to observe how the input was
handled."

### 5.10 Path traversal

1.  Open the path-traversal lesson.
2.  Identify its file name or path field.
3.  Capture a normal request in Burp HTTP history.
4.  Inspect the file-related parameter.
5.  Send it to Repeater if comparison is required.
6.  Use only the controlled traversal example supplied by the lesson.
7.  Send the request to local WebGoat.
8.  Observe whether the application confines access to the intended
    sample directory.
9.  Record whether it blocked the request or showed the lesson's sample
    result.
10. Do not attempt to retrieve real system files or secrets.
11. Explain canonical path validation and restricting access to an
    approved base directory.

**Viva wording:** "I identified the file path parameter and compared the
normal sample with the lesson's controlled test to check the directory
boundary."

### 5.11 Server-Side Request Forgery (SSRF)

1.  Open the SSRF lesson.
2.  Identify the URL or resource field that causes the server to make a
    request.
3.  Submit the normal lesson-provided destination.
4.  Capture the request in Burp HTTP history.
5.  Inspect the parameter containing the destination.
6.  Use Repeater only if the lesson requires comparison.
7.  Use only the local or explicitly provided destination specified by
    WebGoat.
8.  Observe and record the lesson's response.
9.  Do not probe cloud metadata services, private networks, routers, or
    third-party addresses.
10. Explain destination allow-lists and outbound network restrictions.

**Viva wording:** "I identified the URL supplied to the server, used the
lesson's approved target, and observed the server-side request result."

### 5.12 Open redirect

1.  Open the open-redirect lesson.
2.  Identify the link or request parameter that controls the
    destination.
3.  Click the normal link and note its expected destination.
4.  Capture the request in Burp HTTP history.
5.  Inspect the redirect parameter.
6.  Send it to Repeater if comparison is required.
7.  Use only destination examples provided by the lesson.
8.  Inspect the response's `Location` header, if present.
9.  Follow the redirect only when it remains within the controlled
    exercise.
10. Explain relative paths and allow-lists of trusted destinations.

**Viva wording:** "I inspected the redirect parameter and compared the
approved destination with the lesson's controlled test."

### 5.13 XML / XPath injection

1.  Open the XML or XPath lesson.
2.  Read its sample XML document or XPath expression.
3.  Identify where the input is inserted.
4.  Submit the normal sample input and capture the request.
5.  Inspect the relevant parameter or body in Burp.
6.  Use Repeater if the lesson asks for a comparison.
7.  Use only the sample test value supplied by WebGoat.
8.  Compare the response with the normal case.
9.  Explain how unsafe string construction can change an expression's
    meaning.
10. Describe safe query APIs and secure XML parser configuration.

**Viva wording:** "I located where input entered the XML or XPath
expression and compared the normal sample with the controlled lesson
test."

### 5.14 JSON, DOM, and client-side injection

1.  Open the JSON or DOM lesson.
2.  Identify the input or JSON response used by the exercise.
3.  Open Developer Tools → **Network**.
4.  Perform the normal action and inspect the response body.
5.  Identify the JSON property containing the sample value.
6.  Open **Sources** or **Debugger** if the lesson asks you to trace
    client-side code.
7.  Follow the value to the DOM operation described by the lesson.
8.  Use the harmless test value supplied by the lesson.
9.  Inspect the resulting page in **Elements**.
10. Record whether the value was inserted as text or interpreted as
    markup.
11. Explain why `textContent` and safe DOM methods are preferred.

**Viva wording:** "I traced the JSON value into the browser code and
inspected the DOM operation that displayed it."

### 5.15 Password hashing and cryptographic checks

1.  Open the password-hashing lesson.
2.  Read the sample password, hash, salt, and pepper values.
3.  Identify which value is the sample password and which is the derived
    hash.
4.  Follow the lesson's verification activity.
5.  Observe how the salt affects the derived hash.
6.  Identify the role of a pepper in the lesson.
7.  Record why the original password should not be stored in plain text.
8.  Explain dedicated password-hashing algorithms such as Argon2id,
    scrypt, bcrypt, or PBKDF2.
9.  Never use real passwords or upload password databases to online
    cracking services.

**Viva wording:** "I followed the sample values to understand how a
password hash is verified and why a unique salt is used."

### 5.16 Timing attacks and side channels

1.  Open the timing lesson and read its measurement instructions.
2.  Identify the test cases the lesson asks you to compare.
3.  Perform the first test and note its response time.
4.  Repeat it as instructed.
5.  Perform the comparison test and note its response time.
6.  Repeat the measurements rather than relying on one request.
7.  Compare the results and consider network noise or server load.
8.  Record whether a consistent timing difference is demonstrated.
9.  Explain why constant-time comparison is important for secrets.

**Viva wording:** "I repeated the timing measurements, compared the
patterns, and considered noise before interpreting the result."

### 5.17 HTTP parameter pollution

1.  Open the parameter-pollution lesson.
2.  Capture the normal request in Burp HTTP history.
3.  Inspect the query string or request body.
4.  Identify the parameter name used by the lesson.
5.  Send the request to Repeater.
6.  Follow the lesson's example for repeated or conflicting values.
7.  Send the controlled request to local WebGoat.
8.  Compare the response with the normal request.
9.  Record how the application interpreted the repeated parameter.
10. Explain why inconsistent parsing across components can cause
    security issues.

**Viva wording:** "I compared the normal request with the lesson's
repeated-parameter request and observed how the application interpreted
the values."

### 5.18 WebWolf and out-of-band interactions

1.  Open the WebGoat lesson that asks for WebWolf.
2.  Open `http://localhost:9090/WebWolf`.
3.  Sign in using the lab account and instructions.
4.  Return to WebGoat and identify which WebWolf feature the lesson
    needs.
5.  Trigger the normal action in WebGoat.
6.  Open the matching WebWolf mailbox, file area, or request viewer.
7.  Locate the item generated by your own lesson action.
8.  Compare it with the lesson objective and record what was sent.
9.  Do not send private information or target external systems.

**Viva wording:** "I triggered the lesson action in WebGoat and checked
the corresponding message or request in WebWolf."

## 6. File-upload challenge (only if present in your version)

1.  Open the file-upload lesson and read its file type and size rules.

2.  Create a harmless text file named `upload-test.txt`.

3.  Put this marker in the file:

    ``` text
    WEBGOAT_UPLOAD_TEST - harmless upload verification
    ```

4.  Select the file in the local lesson's upload form and submit
    normally.

5.  In Burp HTTP history, locate the upload request.

6.  Inspect the method, content type, and multipart form-data fields.

7.  Inspect the server response to see whether the file was accepted or
    rejected.

8.  Follow the lesson to check how the file is referenced, stored, or
    downloaded.

9.  Record whether type checks, size limits, safe naming, and access
    controls are applied.

10. If extension testing is part of the lesson, use only a harmless
    non-executable file and the exact test conditions it provides.

11. Explain allow-listed file types, content validation, size limits,
    safe server-side names, storage outside the web root where possible,
    and download authorisation.

**PHP clarification:** WebGoat is a Java/Spring application. A `.php`
upload is not automatically executed as PHP. Do not upload a PHP web
shell or command-execution script. Use harmless files and the actual
local lesson workflow.

**Viva wording:** "I uploaded a harmless test file, inspected the
multipart request in Burp, and checked the response and file handling. I
then explained the upload controls."

## 7. Evidence to record for every challenge

1.  Exact lesson name shown by your version.
2.  Normal action performed.
3.  Tool used: Burp Proxy, Repeater, or Developer Tools.
4.  Request method and endpoint.
5.  Relevant parameter or field name (never record secrets).
6.  Controlled change made according to the lesson.
7.  Actual response observed.
8.  Root cause of the weakness.
9.  Realistic impact.
10. Mitigation.
11. Screenshot with passwords, cookies, tokens, and personal data
    hidden.

### First-person viva template

> "I performed the test in my authorised local WebGoat environment.
> First, I opened the lesson and performed the normal action. I used
> \[Burp Proxy / Repeater / Developer Tools\] to inspect the request and
> identify \[field or parameter\]. Next, I followed the lesson's
> controlled test and changed \[test value\]. The application responded
> by \[exact observed result\]. This demonstrated \[vulnerability and
> root cause\]. The possible impact is \[realistic impact\]. The
> recommended fix is \[mitigation\]."

Replace the brackets with what you personally observed. Do not claim an
exploit succeeded unless you verified it in your lab.

## 8. Burp Suite terms

  Term           Meaning
  -------------- ------------------------------------------------
  Proxy          Captures browser traffic routed through Burp.
  Intercept      Pauses a request or response.
  HTTP history   Lists captured requests and responses.
  Repeater       Resends a request after controlled edits.
  Parameters     Values in a URL, form, or request body.
  Headers        Metadata in a request or response.
  Cookies        Browser-stored values often used for sessions.
  Response       Data returned by the server.
  Status code    Numeric result such as 200, 302, 400, or 403.

## 9. Troubleshooting

### WebGoat does not open

1.  Run `docker ps`.
2.  Confirm the container is running.
3.  Run `docker logs --tail 100 webgoat`.
4.  Check that the browser URL matches the Docker host port mapping.
5.  Try `http://127.0.0.1:8080/WebGoat` or the alternate port you
    configured.

### Burp does not show requests

1.  Confirm Burp is running.
2.  Confirm the Proxy listener is enabled.
3.  Confirm the browser uses the same proxy host and port.
4.  Confirm Burp and WebGoat are not using the same host port.
5.  Use Burp's built-in browser if available.
6.  Open **Proxy → HTTP history** and reload the local WebGoat page.

### Endpoint differs from an example

1.  Return to the lesson.
2.  Perform its normal action.
3.  Capture the actual request.
4.  Use the endpoint shown by your own request.
5.  Do not assume example or placeholder endpoints apply to every
    release.

## 10. Safety checklist

-   [ ] WebGoat is local and bound to loopback.
-   [ ] Burp captures only my own lab browser traffic.
-   [ ] I use only lesson-provided accounts and sample records.
-   [ ] I use only lesson-provided test inputs.
-   [ ] I have not tested a public website or another person's account.
-   [ ] Screenshots hide cookies, passwords, tokens, and private data.
-   [ ] I stop the container when finished.

**Final workflow:** Open the lesson → perform the normal action →
capture the request → identify the relevant parameter → follow the
lesson's controlled test → compare the response → record the result →
explain the impact and mitigation.

The installed WebGoat lesson is the source of truth for exact steps and
success conditions.
