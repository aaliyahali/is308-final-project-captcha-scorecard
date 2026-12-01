# CAPTCHA Accessibility Scorecard

**Live site:** https://aaliyahali.github.io/is308-final-project-captcha-scorecard/

## Purpose

CAPTCHAs guard essential online services: account sign-ups, logins, ticket purchases and contact forms. When a disabled user can't get past one, they're locked out of the whole service. This project audits four widely used CAPTCHAs against 10 WCAG 2.2 success criteria and gives developers a practical checklist for choosing and setting up more accessible bot checks.

The audit focuses on the two groups most often blocked:

- **Screen-reader users** (blind and low-vision), tested with VoiceOver on macOS
- **Keyboard-only users** (including people with motor impairments), tested with the mouse disabled

The site has two parts:

1. **Accessibility scorecard:** one page per CAPTCHA (Google reCAPTCHA v2, hCaptcha, Cloudflare Turnstile, and a slider/puzzle CAPTCHA), each rated Pass / Partial / Fail on every criterion, plus a side-by-side comparison.
2. **Developer checklist:** a one-page guide. It starts by asking whether a CAPTCHA is needed at all, then covers lower-barrier options, then the must-haves if a CAPTCHA stays.

The site itself is built to meet WCAG 2.2 AA.

## Key contributors

| Contributor | Role |
|---|---|
| Aaliyah Ali | Home page and Part 1 (scorecard comparison and the four CAPTCHA pages); ran all four CAPTCHA tests |
| Anya Acharya | Part 2 (developer checklist) and Methods & Sources; cross-checked the test ratings |

## Suggesting feedback and changes for future work

We welcome corrections, especially from screen-reader and keyboard-only users.

- **Open an issue:** go to the repository's [Issues tab](../../issues/new/choose) and choose **Feedback or suggested change**. Tell us the page, what's wrong, and, if you tested something, the assistive technology, browser and date.
- **Propose an edit directly:** fork the repo, make your change, and open a pull request. Ratings live in `data/captchas.json`; page text lives in `content/`.
- Every page footer links to the feedback form.

We review issues and pull requests and re-test any disputed rating before changing it.


## Sources

Full references are on the site's Methods & Sources page. Key evidence: Bigham & Cavender (2009); Bursztein et al. (2010); Searles et al. (2023); W3C, *Inaccessibility of CAPTCHA*; WebAIM Screen Reader User Survey #10 (2024).
