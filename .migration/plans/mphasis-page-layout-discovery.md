# SharePoint Authoring Setup Plan

## Status
**Planned. Execute mode is needed to begin.** You chose:
- a separate SharePoint site, so the current site keeps using Document Authoring;
- a new SharePoint location, since there isn't one yet;
- the existing pages converted to Word documents.

Nothing has changed yet.

## Goal
Let authors write and publish this site's pages from SharePoint, using Word documents. The current site and its Document Authoring and Universal Editor setup stay as they are.

## How it will work
- **One codebase, two sites.** A new site, for example `aetna-poc-demo-sp`, uses this site's code from GitHub but reads its content from a SharePoint folder. Any code change, such as a redesign, applies to both sites.
- **Preview and live addresses for the new site:** `main--aetna-poc-demo-sp--appi19-git.aem.page` and `main--aetna-poc-demo-sp--appi19-git.aem.live`.
- **Authoring.** Authors edit Word documents in SharePoint, then preview and publish them with the AEM Sidekick browser extension.
- **No Universal Editor on SharePoint.** The Universal Editor setup (pull request #7) applies only to the Document Authoring site. SharePoint authors edit in Word.

## Steps
1. **Confirm the current SharePoint setup steps.** Before anything else, I'll check Adobe's current aem.live documentation, since the connection and permission steps change over time.
2. **Create the SharePoint location (your Microsoft 365 team).**
   - Create a SharePoint site, or use an existing one, with a folder for the content, for example `aetna-poc-demo`.
   - Inside it, create a `trinet` folder for the TriNet header and footer.
3. **Give Adobe access to that folder (your Microsoft 365 administrator).** A tenant administrator approves Adobe's AEM content connection for that SharePoint site, following the steps from step 1. Only someone with tenant administrator rights can do this.
4. **Create the new site (organization administrator).** In the Edge Delivery settings for org appi19-git:
   - add a site that uses the code in `appi19-git/aetna-poc-demo`;
   - set its content source to the SharePoint folder;
   - add the authors' access rights.

   This changes your Edge Delivery settings, so I'll only do it when you explicitly ask, and only with the folder address from step 2. It needs organization administrator rights. If your account doesn't have them, an administrator has to do it.
5. **Convert the existing pages to Word documents (I do this, locally).**
   - Pages: `index` (Florida home), `home` (TriNet home), `nav`, `footer`, `trinet/nav` and `trinet/footer`.
   - Each document has the same sections, blocks (as tables), section styles, page settings (title, description, theme, header and footer) and images.
   - I'll check each document against the current page before handing it over.
6. **Upload the documents to SharePoint (you).** Put them in the matching folders, keeping the same names. I have no access to your SharePoint.
7. **Preview and check.** Preview each page with the Sidekick. I'll compare the new site's preview with the current site: layout, both themes, headers, footers, images and icons.
8. **Publish (you).** Publish the pages with the Sidekick once they look right.

## Checklist
- [ ] Switch to Execute mode
- [ ] Confirm the new site's name (proposed: `aetna-poc-demo-sp`)
- [ ] Check Adobe's current SharePoint setup steps
- [ ] Your Microsoft 365 team: create the SharePoint site and the content folder, with a `trinet` subfolder
- [ ] Send me the folder address
- [ ] Your Microsoft 365 tenant administrator: approve Adobe's AEM content connection for that SharePoint site
- [ ] On your explicit request: add the new site to the Edge Delivery settings, using the shared code and the SharePoint content source
- [ ] Add author access for the new site
- [ ] Convert the six pages to Word documents (`index`, `home`, `nav`, `footer`, `trinet/nav`, `trinet/footer`)
- [ ] Check each document's blocks, section styles, page settings and images against the current pages
- [ ] You: upload the documents to the matching SharePoint folders
- [ ] Preview each page with the Sidekick
- [ ] Compare the new site's preview with the current site, for Florida and TriNet
- [ ] You: publish the pages when they look right
- [ ] Tell authors how to work: edit in Word, then preview and publish with the Sidekick

## What stays the same
- The current site, its Document Authoring content, and the preview and live sites.
- The code, which both sites share. No code changes are needed for SharePoint.
- The Universal Editor work (pull request #7) and the Document Authoring editor setting that still waits for your DX handle.

## Other open items
- **TriNet home redesign ("uplift"):** waiting to turn on the redesign add-on, which needs Execute mode. A redesign would change the code, so it would apply to both sites.
- **Content fragments from URLs:** I can build models and fragments as an installable package or as API-ready JSON. Creating them directly in AEM needs a connected AEM as a Cloud Service author.
