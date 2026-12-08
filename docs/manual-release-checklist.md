# Manual release checklist

Use this checklist before copying files from this repository to the InfinityFree htdocs directory.

## 1. Confirm the source

- [ ] The change is committed to the intended branch.
- [ ] The changed paths and expected public URLs are listed.
- [ ] No credentials, API keys, private keys, database exports or personal user data are included.
- [ ] Any new asset has a license or a clear permission record.

## 2. Review on a phone first

Use the Nokia G21 or another affordable Android phone before desktop review.

- [ ] Open the changed page over a normal mobile connection.
- [ ] Test at 320px and 360px CSS widths.
- [ ] Confirm the first screen explains what the site is and where the main actions lead.
- [ ] Confirm navigation links have clear names and visible focus.
- [ ] Confirm headings follow a logical order.
- [ ] Confirm images have useful alternative text; decorative images use empty alt text.
- [ ] Confirm buttons perform real actions and are not styled links with no destination.
- [ ] Confirm long text, tables and forms do not require horizontal scrolling unless the content genuinely needs it.

## 3. TalkBack and keyboard pass

- [ ] Turn on TalkBack and move through the page by headings.
- [ ] Move through links and controls; each receives an understandable spoken label.
- [ ] Verify focus is not trapped behind menus, dialogs or popups.
- [ ] Verify the current page or section is announced when navigation changes.
- [ ] Use a hardware keyboard or browser keyboard navigation where available.
- [ ] Confirm visible focus remains easy to find.

## 4. Privacy and network behavior

- [ ] Check that the page does not request camera, microphone, location or notification permission before the user starts a feature that needs it.
- [ ] Confirm forms explain what data is collected and where it is sent.
- [ ] Confirm third-party embeds are necessary and documented.
- [ ] Check the browser network panel for unexpected requests during first load.
- [ ] Confirm no secret is embedded in browser-delivered JavaScript.

## 5. Search and sharing

- [ ] Page title is specific and accurate.
- [ ] Canonical URL matches the intended public URL.
- [ ] Open Graph and social preview metadata match the page.
- [ ] Structured data describes only visible, truthful content.
- [ ] robots.txt and sitemap entries point to the correct host.
- [ ] Links to moved pages either redirect or return a useful replacement page.

## 6. Deploy and verify

- [ ] Back up the current htdocs files before replacement.
- [ ] Upload only the intended files.
- [ ] Open the production URL after upload on a phone.
- [ ] Re-test the changed page, navigation, forms and assets.
- [ ] Record the upload date, changed files, production URL and any rollback action.
- [ ] If the live host was not updated, label the work as SOURCE-ONLY, not deployed.

## Evidence record

- Source commit:
- Changed files:
- Intended public URLs:
- Mobile review result:
- TalkBack result:
- Network/privacy result:
- Production upload result:
- Rollback needed:
- Reviewer/date: