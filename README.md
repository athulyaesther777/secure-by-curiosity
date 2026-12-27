# Secure by Curiosity

A free quantum-safe encryption check, and the home of my monthly cyber security newsletter.

**Live site:** https://athulyaesther777.github.io/secure-by-curiosity/

## What the check does

1. You list each place you use encryption, the algorithm, how long it must stay protected and how long it would take to change.
2. The tool sorts your list into what to change first, what to plan and what is fine for now.
3. You can copy the result as a short report.

You can also paste settings text from a system you own, and it finds the algorithm names.

## How it decides

- **Replace now:** weak today, such as MD5, SHA-1, RC4 or RSA-1024.
- **Change first:** breakable by a large quantum computer (RSA, Diffie-Hellman, elliptic curves), and protection is needed until 2035 or later.
- **Plan the change:** breakable by a large quantum computer, but only needed for a shorter time.
- **No quantum change needed:** such as AES, SHA-256 and the NIST post-quantum standards.

The idea is close to Mosca's inequality: add how long the data must stay safe to how long the change takes, and compare it with a deadline. The deadline here is 2035, the UK target for finishing the move to post-quantum cryptography. It is a planning date, not a prediction.

## Privacy and fair use

- It runs in your browser. What you type is not sent anywhere.
- It does not scan or contact any website.
- Only check systems you own or have permission to check.

## Limits

This is a student learning project, not professional security advice. It relies on what you enter and does not inspect real systems.

## Built with

HTML, CSS and JavaScript in one file, with no framework. Built with help from AI while learning about post-quantum cryptography.

## Sources

- [NCSC: timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines)
- NIST [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) and [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)

## Author

Athulya Bethel Vijay, MSc Cyber Security student at Ulster University. This project is not run or endorsed by the university.
