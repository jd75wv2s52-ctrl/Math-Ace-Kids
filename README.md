# Maths Ace Kids – website

The website for the app, in English (main folder) and German (`de` folder).

| Page | English | German |
|---|---|---|
| Home | `index.html` | `de/index.html` |
| Support | `support.html` | `de/support.html` |
| Privacy policy | `privacy.html` | `de/privacy.html` |
| Terms of use | `terms.html` | `de/terms.html` |

`style.css` and the `images` folder are shared by both languages. Every page has a button to switch between English and Deutsch.

## Put it online with GitHub Pages

1. On github.com, create a new **public** repository, for example `maths-ace-kids`.
2. Click **Add file → Upload files**, drag in **everything inside this folder** (including the `de` and `images` folders and the hidden `.nojekyll` file), then click **Commit changes**.
   - On a Mac, press **Cmd + Shift + .** in Finder to see the hidden `.nojekyll` file. It's optional; the site works without it.
3. Go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and click **Save**.
4. After a minute or two the site is live at
   `https://YOUR-GITHUB-NAME.github.io/maths-ace-kids/`

## Links for App Store Connect

Replace `YOUR-GITHUB-NAME` with your GitHub user name:

- **Privacy Policy URL:** `https://YOUR-GITHUB-NAME.github.io/maths-ace-kids/privacy.html`
- **Support URL:** `https://YOUR-GITHUB-NAME.github.io/maths-ace-kids/support.html`
- **Marketing URL (optional):** `https://YOUR-GITHUB-NAME.github.io/maths-ace-kids/`
- **German localisation:** use the same addresses with `/de/` added, for example `.../maths-ace-kids/de/privacy.html`.

For an auto-renewing subscription, Apple also wants a link to the Terms of Use (EULA). Either put
`https://YOUR-GITHUB-NAME.github.io/maths-ace-kids/terms.html`
in the app description, or choose Apple's standard EULA in App Store Connect.

## Before you publish – please check

- **Your name / company:** the pages give the contact email but not your legal name. Apple shows your seller name anyway. If you sell to Germany, German law usually needs an **Impressum** page with your name and postal address. Add one if that applies to you.
- **Premium:** the terms describe an auto-renewing monthly/yearly subscription. If your products in App Store Connect are different (for example a one-off purchase or a free trial), change section 3 of `terms.html` and `de/terms.html`.
- **App Privacy in App Store Connect:** matching these pages, the app collects no data for tracking. RevenueCat handles **Purchases** (purchase history) and an anonymous **identifier**, used for app functionality only and not linked to the user's identity.
- These texts are a good starting point but are not legal advice.
