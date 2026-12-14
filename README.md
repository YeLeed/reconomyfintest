# Reconomy Connect Fin demo site

A small static site that shows Fin AI Agent answering Reconomy Connect customers: public questions
(what can go in a skip, road permits), a pay-as-you-go collection found by postcode and address,
and signed-in account requests (an exchange with a purchase order, an arrival time, a missed
collection, waste transfer notes, a complaint handed to a person). Everything on it is made up for
the demo.

## Opening it

The site opens with one shared password, which Intercom sends in a separate message. The pages are
encrypted with that password, so the files are unreadable without it. The password box only works
on an `https` address.

## Host it

The site is plain HTML, CSS and JavaScript, so any static host works. On GitHub:

1. Create a **private** repository and upload the contents of this folder (keep `.nojekyll`).
2. Settings, Pages: deploy from the `main` branch, root folder.
3. Open the Pages URL. Only people you give repository access to can open a private Pages site on
   a GitHub organisation plan; on a personal plan the Pages URL is public, so prefer the
   organisation. The password applies either way.

The page works from a sub-folder as well as from a domain root. When Intercom sends a newer copy,
replace every file.

## What it calls out to

- The Intercom Messenger of the demo workspace.
- Google Fonts, for the typeface.
- reconomyconnect.com, for the images on the home page, which are loaded from your own site.

No analytics and no other third parties. Three files stay readable beside the encrypted pages: a
placeholder logo and the two sample PDFs (a purchase order and a works order), which are made up.

## Using it

The **Fin demo guide** panel on the left lists every question, what to look for in Fin's answer
and the follow-up replies. Click a question, or press `⌥1` to `⌥9`, and it is typed into a new
conversation; you press send. `?` opens and closes the guide.

- **Visitor**: not signed in. Fin answers from help content, and finds a pay-as-you-go hire from a
  postcode and the first line of the address (TF4 9ZQ, 14 Orchard Lane).
- **Hannah Doyle**: assistant site manager at Calderbrook Homes, with four containers on site and
  a new purchase order for every movement.
- **Marcus Reid**: facilities coordinator at Merrivale Retail Parks, with scheduled bin
  collections on a blanket purchase order.

Signed-in personas use pre-signed identity tokens that ship inside the pages. They expire on
**12 February 2027**; after that the signed-in personas fall back to visitors. The demo workspace's
trial ends around **30 January 2027**, and Fin stops answering then unless the workspace is kept.

### The purchase order PDF

One of Hannah's questions attaches a purchase order. Download the sample from that card in the
guide, attach it in the Messenger with the paperclip, then send the question. Fin reads PDFs that
contain text; it does not read Word or Excel files.

### Email

**Email** in the guide and in the bar at the bottom shows the address to write to and four example
emails that open as a ready draft. Write from your own mailbox. The address is the case mailbox of
the demo Salesforce org (it is long and ends `case.salesforce.com`), and it begins with the name of
the Intercom mailbox the demo uses. Each email opens a case in that demo org and Fin answers by
email within a couple of minutes. To continue the conversation, reply and change the To line back
to the demo address: a plain reply goes to an Intercom mailbox, not to the case.

One of the four, the works order, comes with a PDF: download it from that card, add it to the
draft and send. The email itself gives no address, so Fin has to read the works order to find the
skip.

Emails are treated as coming from someone who is not signed in, so by email Fin handles
pay-as-you-go requests and passes account requests to a person.

## Data

All names, accounts, sites, containers, suppliers, references and purchase orders are synthetic,
and were checked so that none matches a real Reconomy customer. The records Fin looks up and the
bookings it makes go to a mock service built for the demo, not to Reconomy systems. A hand-over
opens a case in a demo Salesforce org owned by Intercom, not in yours. The help pages behind the
skip and permit answers were written for the demo.

The dates in the records were written for 15 December 2026: the first collection slots are
Wednesday 16 December. Ask Intercom to move them forward for later testing.

This build is a starting point for an evaluation, not a finished product.
