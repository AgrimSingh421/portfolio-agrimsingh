# Agrim Singh — portfolio content guide

The portfolio home page is `index.html`; the separate About page is `about.html`. The `Hire me` contact button opens a Firebase-backed enquiry dialog. `admin.html` is the private Google-authenticated enquiry dashboard. See `FIREBASE-SETUP.md` for the Firebase/Vercel setup checklist and `firestore.rules` for access controls. Serve/deploy the `portfolio` folder as a static site (the Firebase SDK modules need an HTTP(S) origin; opening the page as a `file://` URL will not connect).

## Personalization checklist

- **Title / positioning:** currently “Developer” and “Building ideas into impact.” These are deliberately broad because no specialization was provided.
- **Intro:** update the short hero paragraph and About paragraph with your actual focus, experience, and what you’re looking for. Avoid claiming skills or results you can’t substantiate.
- **Projects:** replace each of the four project cards with a real project. For each, add a title, a concise problem/solution/outcome, your role, relevant technologies, and a working demo or repository link. The cards currently are explicit placeholders, not claimed work.
- **Skills:** replace the four “Add your…” chips with technologies and interests you actually use.
- **Contact:** email is linked to `singhagrim36@gmail.com`. Discord is shown as `agrimsingh.exe`; the current URL is a generic Discord profile URL and may not resolve to your account. Replace it with a real invite/profile link if you have one, or use a `mailto:`/other social link.
- **Availability / location:** “Open to opportunities” and “Kanpur, India” are displayed; remove or edit if inaccurate.
- **Resume / socials:** no GitHub, LinkedIn, resume, or project URLs were provided, so none are fabricated.

## Visual and interaction notes

Dark, high-contrast palette with lime/cyan accents; responsive layout; subtle CSS orbital/terminal artwork; scroll reveal; reduced-motion support; accessible section navigation. Colors, copy, and styles are all inline in `index.html` for easy editing and reliable preview without external assets.