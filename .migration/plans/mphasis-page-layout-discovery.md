# TriNet Home Page Redesign Plan ("uplift")

## Status
**Ready to start. Execute mode is needed to begin.** You approved turning on the redesign add-on and chose the TriNet home page (/home). Turning the add-on on is a project setting change, which plan mode doesn't allow, so nothing has changed yet.

## Your question: the best way to generate content fragments and models from URLs
**Short answer: this assistant can already do it from a URL. What it can't do on this site is create them live in AEM, because no AEM Author is connected.** Adobe has no one-click tool that I can confirm turns any URL into both models and fragments. AEM's own AI help in the content fragment editor creates variations of an existing fragment. It doesn't build models from a web page.

What I can do from a URL:
1. **Read the page.** Pull its structure and content from the published URL, the way I did for /home.
2. **Design the model.** Turn the page's parts (hero, columns, cards and so on) into fields: text, rich text, images, multi-value fields. If you want reusable parts, the hero and cards can be separate models that the page model points to.
3. **Create the fragments.** Fill one fragment per URL with that page's content, plus an images list to upload to Assets.
4. **Deliver them in a form AEM can use:**
   - **A content package** (.zip) that installs the model and fragments with Package Manager. I already made one for /home, saved in the project workspace.
   - **JSON for AEM's content fragment API**, which a developer or script can send to an AEM author.
   - **Created directly in AEM.** This needs an AEM as a Cloud Service author connected to the site, and your explicit go-ahead for each change.

Limits on this site:
- This site stores its content in Document Authoring, which has no content fragments.
- The Universal Editor can't edit content fragments on Document Authoring sites. That's in Adobe's documentation.
- Live creation needs AEM as a Cloud Service. Without it, the package or JSON is the way to go.

To do this for more pages, send me the URLs and say whether you want one model shared by all pages or one per page type. This would run as a separate task after the redesign, or before it if you prefer.

## Goal
Redesign the TriNet Aetna home page with the uplift redesign tools. The current content stays: welcome band, hero with text card, member website and contact columns, and benefit cards. The page gets a refreshed, modern design.

## Steps
1. **Turn on the redesign add-on.** Add it to the project's add-on settings. The two add-ons already on stay as they are. No pages or code change in this step.
2. **Start the redesign on your next message.** The add-on's tools become available after the setting change, once you send another message. The redesign then starts on /home.
3. **Redesign the page.** Run uplift on the TriNet home page. It reviews the current page and design, then proposes and builds the new look. Anything it needs you to decide comes up as questions in this chat.
4. **Protect the Florida site.** Florida and TriNet share code, with TriNet's look scoped to its own theme. Keep the redesign within the TriNet theme so the Florida home page doesn't change. Check the Florida page in the preview afterwards.
5. **Keep the Universal Editor setup working.** Pull request #7 adds Universal Editor support to the hero, cards and columns blocks. Keep that support in any block changes, and check that the page still works with editor markup.
6. **Review.** Compare the redesigned page with the current one in the preview and adjust it based on your feedback.
7. **Ship on request.** Changes stay local until you ask. Code would go to a branch and pull request with a preview link. Content changes would only go to Document Authoring if you explicitly ask.

## Checklist
- [ ] Switch to Execute mode
- [ ] Turn on the redesign add-on, keeping the existing add-ons on
- [ ] Send one more message so the redesign tools load
- [ ] Run the uplift redesign on the TriNet home page (/home)
- [ ] Answer any design questions the redesign raises
- [ ] Check the redesigned /home in the preview: layout, colors, fonts, mobile view
- [ ] Check that the Florida home page (/) is unchanged
- [ ] Check that Universal Editor support still works in the changed blocks
- [ ] Review and refine the result with you
- [ ] On your request, commit the code to a branch and open a pull request with a preview link
- [ ] Optional: send the URLs to turn into content fragments, and choose a shared model or one per page type
- [ ] Optional: choose how to deliver them: content package, API JSON, or created directly in a connected AEM as a Cloud Service author

## Out of scope
- The Florida home page. It stays unchanged unless you ask.
- Uploading to Document Authoring, previewing or publishing without your explicit request.
- Adding the Universal Editor setting in Document Authoring. That still waits for your DX handle.
- Creating content fragments directly in AEM. No AEM Author is connected to this site.
