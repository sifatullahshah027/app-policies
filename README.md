# app-policies

Privacy policies for our iOS and Android apps, published with GitHub Pages at
**https://sifatullahshah027.github.io/app-policies/**.

Each app has its own directory, and its policy URL is the one entered in App
Store Connect, the Play Console and the app itself:

| App | Policy URL |
| --- | --- |
| Perfin | https://sifatullahshah027.github.io/app-policies/perfin/privacy-policy.html |
| RPM by Sound | https://sifatullahshah027.github.io/app-policies/rpm-by-sound/privacy-policy.html |
| Stubly (not listed on index.html) | https://sifatullahshah027.github.io/app-policies/stubly/privacy-policy.html |
| Tableside | https://sifatullahshah027.github.io/app-policies/tableside/privacy-policy.html |
| Speaker Cleaner | https://sifatullahshah027.github.io/app-policies/speaker-cleaner/privacy-policy.html |
| Stud Finder: Wall Scanner | https://sifatullahshah027.github.io/app-policies/stud-finder/privacy-policy.html |
| Guitar Tuner: Chromatic Strobe | https://sifatullahshah027.github.io/app-policies/guitar-tuner/privacy-policy.html |
| Pullwise: TCG Card Scanner | https://sifatullahshah027.github.io/app-policies/pullwise/privacy-policy.html |
| Antique Scanner: Identify & Value | https://sifatullahshah027.github.io/app-policies/antique-scanner/privacy-policy.html |
| NoteScan: BankNote ID | https://sifatullahshah027.github.io/app-policies/note-scan/privacy-policy.html |
| Unwrap | https://sifatullahshah027.github.io/app-policies/unwrap/privacy-policy.html |
| General policy (apps without their own page) | https://sifatullahshah027.github.io/app-policies/apps/privacy-policy.html |

**Never rename or move a published file.** The URL is set in both store
listings and compiled into shipped builds, so a moved page breaks it in every
installed copy.

## Layout

```
index.html                 lists every app
assets/policy.css          shared styles (light and dark)
<app>/privacy-policy.html  that app's policy, covering both stores
<app>/support.html         support page: contact, cancelling, restoring
<app>/terms.html           custom Terms of Use / EULA (only apps that need one)
<app>/delete-account.html  data or account deletion steps (Play's "delete
                           account URL"; also apps with only an anonymous id)
<app>/img/                 screenshots used by those pages
<app>/index.html           redirects to the policy
.nojekyll                  serve files as-is, without Jekyll
```

## Naming

Policies name **the app** and refer to its maker as **"we, the developer"**.
They never name the store account (AppsFirst Studio) or any company, and
never Hivesoft — that name belongs only to the shared Firebase project.

## Adding an app

1. Copy `perfin/` to `<app-slug>/` (lowercase, no spaces; it becomes part of
   the URL for good).
2. Rewrite the policy against **that app's code**, not Perfin's. Check each
   section: what the app sends and to whom, which Firebase products it uses,
   which permissions it declares, what stays on the device, and any AI
   provider it uses. A policy copied without checking is a false statement
   to both stores.
3. Update the title, effective date and footer, and add a row to `index.html`
   and to the table above.
4. Keep the app's App Store privacy answers, its Play Data safety form and its
   `PrivacyInfo.xcprivacy` consistent with the page.
5. Commit and push. Pages republishes within a minute or two.

## Apps with ads

Use `snippets/advertising-section.html` as the policy's advertising section,
and run the full checklist in `~/.claude/CLAUDE.md` ("Apps with ads"). Both
stores reject an ad-supported app when the policy, the App Privacy / Data
safety answers, the consent flow and the SDKs actually in the binary disagree,
so all four are checked together.

## Changing a policy

Edit the page, update its effective date, and push **before** the release
containing the change ships.

## Publishing (one-time)

GitHub → this repository → Settings → Pages → Source: *Deploy from a branch*,
branch `main`, folder `/ (root)`.
