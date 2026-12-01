# OTP Generator (Coordination Tool)

A small page that shows a 4-digit code. The code changes every 2 minutes.

## Important: This is NOT a security tool

Do not use this project to generate OTPs for login, authentication, payments, or anything that needs real security.

The code is made from a fixed secret that is written in plain text in the source file. Anyone who can read the page source can work out every OTP, past and future. There is no rate limiting, no lockout, and no protection against guessing. A 4-digit code can be guessed in at most 10,000 tries.

If you need real OTPs, use a proper service or a standard method such as TOTP.

## What it is for

This tool is a speed bump, not a lock. It makes one person depend on another person before they can start a task. It makes sure two people talk to each other.

It works on trust and process. It does not stop someone who really wants to get around it.

## Example: DKC inspections (December 2026)

We use this tool at DKC for QA inspections.

- Before this, QAs started inspections directly. The merchant did not know what was happening.
- Now the merchant has the OTP page. Before a QA starts an inspection, the QA must call the merchant and ask for the current OTP.
- The QA enters the OTP in the app to begin.
- The merchant is now informed that an inspection is starting.

The goal is only to make sure people coordinate. It is not meant to keep anyone out.

## How it works

- Time is split into 2-minute slots.
- For each slot, the code is made from a secret text plus the slot number, then mixed into a 4-digit number.
- Nothing is stored. Any server with the same secret and the same code can check an OTP by calculating it again.
- The code is random-looking, but it is the same for everyone who uses the same secret and the same time.

## Using it somewhere else

Think first. Ask yourself:

- Would it be a problem if someone worked out the OTP without asking anyone?
- Is the real aim only to make people talk to each other?

If the first answer is yes, do not use this tool. If you do use it elsewhere, change the secret, and tell the people using it that it is a coordination step and not a security check.

## Notes

- The secret is stored in the source code. Change it, and then new OTP generations will start.
- Both the OTP page and the verifying server must have the same secret and the same 2-minute window.
- The verifying server's clock and the OTP page's clock should be close to each other.
