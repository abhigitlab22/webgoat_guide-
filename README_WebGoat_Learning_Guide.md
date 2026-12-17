# OWASP WebGoat Detailed Learning & Verbal Guide

## About this document

This Word document is a beginner-friendly study and viva-preparation
guide for **OWASP WebGoat**, an intentionally vulnerable web application
used to learn web application security in a controlled environment.

It explains common web vulnerabilities, how to examine them in the
WebGoat lab, how to describe their impact, and how developers can
prevent them.

## What the Word document covers

The guide includes:

-   An introduction to WebGoat and the basic concepts of HTTP, sessions,
    authentication, and authorisation.
-   Local setup guidance using Docker.
-   A repeatable method for approaching WebGoat lessons.
-   Explanations of common topics, including:
    -   HTTP request analysis and client-side validation
    -   Authentication and session management
    -   Broken access control and IDOR
    -   SQL injection and cross-site scripting (XSS)
    -   Cross-site request forgery (CSRF)
    -   Command injection and path traversal
    -   Server-side request forgery (SSRF) and open redirects
    -   XML/XPath injection and client-side/DOM injection
    -   Password hashing, timing attacks, and HTTP parameter pollution
    -   WebWolf and out-of-band interactions
-   Command-line examples for starting and managing WebGoat, inspecting
    local HTTP responses, and building the source project.
-   Practical, first-person explanations describing how a learner can
    demonstrate each issue in the authorised lab.
-   Sample verbal explanations, common beginner mistakes, learning
    outcomes, and a practical notes template.

## How to use the guide

1.  Read the introduction and setup instructions before starting the
    labs.
2.  Start WebGoat locally and open it in your browser.
3.  Choose a lesson available in your installed version. Lesson names
    and order may differ between releases.
4.  Read the lesson objective and perform the normal workflow first.
5.  Use the relevant practical explanation in the guide to understand
    what to inspect and what the test is intended to demonstrate.
6.  Record the actual request, response, and result you observe.
7.  Explain the vulnerability using the definition, root cause, lab
    observation, impact, and mitigation.
8.  Use the verbal answer examples to prepare for a demonstration or
    viva.

## Example local setup commands

The guide includes commands such as:

``` bash
docker pull webgoat/webgoat
docker run -d --name webgoat \
  -p 127.0.0.1:8080:8080 \
  -p 127.0.0.1:9090:9090 \
  webgoat/webgoat
```

Open WebGoat at:

-   `http://localhost:8080/WebGoat`

WebWolf, when required by a lesson, is commonly available at:

-   `http://localhost:9090/WebWolf`

Useful container commands:

``` bash
docker ps
docker logs -f webgoat
docker stop webgoat
docker rm webgoat
```

## How the practical exploit explanations should be used

The document uses first-person examples such as:

> "I performed the test in my authorised local WebGoat environment. I
> identified the input, inspected the request, changed one controlled
> test value as directed by the lesson, and compared the response. The
> observed result helped me identify the root cause and explain the
> appropriate mitigation."

These are **explanation templates**, not claims that every test has
already been performed. Replace general descriptions with the exact
behaviour you personally observed in your installed WebGoat version. Do
not state that an exploit succeeded unless you verified that result in
the lab.

## Important note about file uploads and PHP

WebGoat is a Java/Spring application. Uploading a PHP file does not
imply that WebGoat will execute it as PHP. The guide therefore describes
safe upload testing with a harmless marker file and focuses on
validation, storage, access control, and upload restrictions. It does
not recommend uploading a PHP web shell or command-execution script.

## Safety and authorised use

WebGoat is deliberately vulnerable. Run it only in a local, isolated
environment or another environment for which you have explicit
permission.

-   Keep its ports bound to `127.0.0.1` / localhost for local practice.
-   Do not expose the training application to the public internet or an
    untrusted network.
-   Use only the test accounts, sample records, and targets supplied by
    the lesson.
-   Do not test real websites or other people's accounts.
-   Do not place real passwords, session cookies, tokens, or private
    data in command examples or reports.
-   Stop the container when you finish practising:

``` bash
docker stop webgoat
```

## Version and accuracy note

WebGoat is actively maintained, so lesson names, ordering, endpoints,
and success criteria can change. The installed lesson instructions are
the source of truth for each exercise. Any endpoint shown as an example
or placeholder in the guide must be replaced only with the endpoint
displayed by the relevant local lesson.

The guide is an educational companion and viva-preparation resource. It
is not an official WebGoat answer key and does not claim that every
listed vulnerability appears in every release.

## Suggested files

Keep these files together for your project submission:

-   `OWASP_WebGoat_Detailed_Learning_and_Verbal_Guide_with_Commands_and_Exploit_Explanations.docx`
    --- the main learning and verbal explanation guide.
-   `README.md` --- this overview, usage guide, and safety note.

## Final takeaway

**Understand the weakness → inspect the request → perform a controlled
lab test → explain the observed impact → describe the mitigation.**
