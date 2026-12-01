---
title: "Pinterest teardown: Saving a Pin to your device"
image: /assets/og-pinterest-teardown.png
image_alt: "Pinterest teardown. Saving a Pin to your device."
last_updated: 2026-12-01
description: "A speculative teardown of one flow in the Pinterest app: saving an image to my device. The download option existed all along, I just could not find it."
---

# Pinterest teardown: Saving a Pin to your device

<div class="callout" markdown="1">

<p class="callout-title">A speculative teardown, not shipped work</p>

This is my own analysis of Pinterest, based on how I use it. I do not work at Pinterest, Pinterest did not ask for it, and nothing here shipped. The Pin in the screenshot below is someone else's artwork. It is shown only to show what the share sheet looks like.

</div>

<div class="intro-facts" markdown="1">
<div class="intro-col" markdown="1">

I use Pinterest on my phone and desktop for inspiration with my hobbies, for guidance on what my portfolio should look like, for visual design in general, and for visual aids when I picture book characters. I kept hitting the same wall: when I found an image I liked, getting it onto my device was harder than it should have been. This teardown looks at why that is, what Pinterest already does well, and what I would change.

</div>
<div class="facts-col" markdown="1">

<p class="facts-title">At a glance</p>

<table class="facts-table">
<tr><th scope="row">What it is</th><td>A speculative teardown of one flow in the Pinterest app</td></tr>
<tr><th scope="row">Product</th><td>Pinterest, iOS app and web</td></tr>
<tr><th scope="row">User</th><td>Me, on my phone and desktop</td></tr>
<tr><th scope="row">Job</th><td>Save an image I like to my device, so I can use it in a project</td></tr>
<tr><th scope="row">Affiliation</th><td>None. Not shipped work, not requested by Pinterest</td></tr>
</table>

</div>
</div>

<p class="full-playbook-cta"><a href="#save-and-share-flow"><strong>Read the flow walkthrough&nbsp;&rarr;</strong></a><span class="full-doc-sub">The verified steps for downloading, sharing, and organizing, on this page.</span></p>

<div class="case-summary">
  <dl>
    <div><dt>The user</dt><dd>I use Pinterest on my phone and desktop for inspiration with hobbies, for guidance on what my portfolio should look like, for visual design in general, and for visual aids when I picture book characters.</dd></div>
    <div><dt>The job</dt><dd>Find an image I like, keep it, and use it in a project outside Pinterest. Boards hold the inspiration. The project happens elsewhere.</dd></div>
    <div><dt>The friction</dt><dd>When I want an image on my device, I open the share sheet and find no way to download it. I end up taking a screenshot and cropping it.</dd></div>
    <div><dt>The proposal</dt><dd>Put the download option where people already look for it, say when a Pin cannot be downloaded, and keep the save and download paths connected so the source link is not lost.</dd></div>
    <div><dt>What it is not</dt><dd>Shipped work, or a claim that Pinterest got this wrong. A download option exists. It is hard to find, and it is not available for every Pin.</dd></div>
  </dl>
</div>

## The user and the job to be done {#the-user-and-the-job}

I use Pinterest the way it is built to be used: I find something I like, and I save it. My boards hold hobby ideas, portfolio and visual design references, and images that help me picture book characters. I use it on my phone and on my desktop, whichever is closer.

The job underneath the saving is not collecting. It is using. A saved image is a reference for a project: a craft, a layout, a character. That project happens outside Pinterest, on my device or in another tool. So the flow that matters is not just saving the Pin. It is getting the image out of the app, in good quality, with a way back to where it came from.

That is where the gap is. Pinterest organizes inspiration inside Pinterest, in boards and sections. It does not organize projects. When I want to work with an image, I have to take it out myself.

## What's working {#whats-working}

Three things work well enough that I never had to think about them, which is the point.

**Similar Pins.** When I find something I like, Pinterest shows similar posts, and they are usually close to what I meant. It turns one good find into a set, and it is the reason a short browse turns into a board.

**Boards and sections.** Grouping my saves is easy. Boards hold the collection, and sections split a board into smaller groups, so a board about one topic can hold several kinds of Pins without turning into a long scroll. Pinterest's own help describes sections as a way to organize Pins within a board, and that is how they feel in use: a folder inside a folder.

**The rest of the interface.** Saving, searching, and browsing are intuitive. I never had to learn them. That matters for what follows, because the friction is not that the app is confusing. It is that one specific thing is in a place I did not look.

## The friction {#the-friction}

When I want an image on my device, I do what feels natural: I tap share. The share sheet opens, titled "Share Pin link", and offers WhatsApp, Messages, Copy link, Telegram, Line, and Email, plus a row of people I can send it to. Every option sends the Pin somewhere else. None of them saves the image to my device.

So I take a screenshot and crop it. That is my whole workflow for getting an image out: screenshot, open Photos, crop out the app chrome, save. It works, and it costs quality. Pinterest's own help says to use the Download image option instead of taking a screenshot, because screenshots may reduce image quality.

Here is the part I got wrong for a long time: the download option exists. I had not found it, because it lives in a different menu. On iOS, you tap the Pin, tap the ellipsis underneath it, and tap Download image, and the image goes to Photos. On the web, you click the ellipsis next to the image. I was looking in the share sheet. The option was in the Pin menu.

Two things make that easy to miss. First, the share sheet and the Pin menu both offer ways to move an image, but they sit in different places and do different things, and nothing in the share sheet points to the other menu. Second, the option is not available for every Pin, and video Pins cannot be downloaded at all. Pinterest's own troubleshooting says that if you cannot see Download image, you should try from the home feed or try a browser instead of the app. So the option is real, inconsistent, and hidden in a menu I had no reason to open.

<div class="excerpt-box" markdown="1">

<p class="evidence-label">Evidence · From my phone</p>

### The share sheet, with no download option {#the-share-sheet-evidence}

<table class="evidence-table">
<tr><th scope="row">Why this screenshot</th><td>it is the exact moment the friction happens: I have found an image I want, I have opened the menu for getting it out of the app, and downloading is not in it.</td></tr>
<tr><th scope="row">What it shows</th><td>the iOS share sheet for a Pin, titled "Share Pin link", with WhatsApp, Messages, Copy link, Telegram, Line, and Email, and a row of people to send it to. No download option appears.</td></tr>
<tr><th scope="row">What it does not prove</th><td>that downloading is impossible. Pinterest's help says a Download image option exists in the Pin's ellipsis menu for some Pins. This screenshot shows the share sheet only, not the whole app.</td></tr>
</table>

<div class="excerpt-content" markdown="1">

<figure class="step-figure" style="max-width: 21rem; margin-inline: auto;">
<img src="images/pinterest-share-sheet.jpg" alt="Pinterest share sheet on my phone, titled Share Pin link, with WhatsApp, Messages, Copy link, Telegram, Line, and Email, and no download option">
<figcaption>The share sheet on my phone. Every option sends the Pin somewhere else. None of them saves the image to my device. Cropped to remove the row of people below.</figcaption>
</figure>

</div>

[See the verified download steps in the walkthrough&nbsp;&rarr;](#download-on-ios)

</div>

## The proposal {#the-proposal}

{:.steps}
1. **Put Download image in the share sheet, next to Copy link.**

   The share sheet is where I look when I want an image out of the app, because sharing is the app's own language for sending something somewhere else. The download option should sit there, in the same row as the other ways out, and it should appear only when the Pin can be downloaded.

   **Tradeoff:** making downloads more visible raises the stakes on creator rights. A downloaded file leaves Pinterest and loses the link back to its creator, so this change only works with the third proposal below. It also puts a file action in a sheet whose job is sharing, which could blur what the sheet is for. The guardrail is that it appears only for downloadable Pins, and only as one option among the rest.
2. **When a Pin cannot be downloaded, say so instead of hiding the option.**

   Right now the option simply is not there, and silence reads like a bug. I assumed downloading was not supported at all, which is why I screenshotted for so long. A short line in the menu, such as "This Pin cannot be downloaded", would tell me the limit is the Pin, not me.

   **Tradeoff:** Pinterest does not say why a given Pin cannot be downloaded, and I could not verify a reason from its help pages, so the message should state the fact only and not invent a reason. There is also a risk that a visible refusal frustrates people more than a hidden one. A clear limit is still easier to accept than a missing option.
3. **After a download, offer to save the Pin to a board too.**

   Downloading saves the image file. Saving adds the Pin to a board and keeps the link to its source. They are two separate acts today. After I download, a single prompt to also save the Pin to a board would keep the trail back to the creator. That matters because Pinterest's own copyright help says permission to use an image should be sought from its copyright holder, and Pinterest cannot say who that is for a given Pin.

   **Tradeoff:** an extra prompt after every download would get annoying fast, so it should appear only the first few times, or as a quiet option in the confirmation, not a blocking dialog. It only helps if the person actually saves, and it does not prevent misuse. It keeps the honest path easy, which is all a prompt can do.

## How to tell if it worked {#how-to-tell}

I have no Pinterest data, so I will not invent numbers. What I would watch in my own use is simpler: whether I find Download image on the first try, without opening help; whether I stop screenshotting and cropping; and whether the source link survives, because I also saved the Pin to a board.

What I cannot measure is whether other people find it, or whether downloads go up, or whether misuse changes. Those are Pinterest's numbers, and this teardown does not claim them. A real test would need that data, and a real decision would weigh it against creator reports and complaints, not just against convenience.

## What I learned {#what-i-learned}

The option I wanted existed all along. Now that I know how to download, I feel kind of silly that I didn't realize it before. My problem was discoverability, not absence, and that changed the proposal from "add downloading" to "put it where people look".

Two menus that look alike can split one job. The share sheet and the Pin menu both move an image, but they sit in different places and do different things, and nothing connects them.

Copyright constrains the design. Pinterest cannot let people take any image freely, and it cannot say who owns a given Pin, so any proposal that makes downloading easier has to respect that limit. The third proposal exists for that reason.

The workaround had a cost I had not noticed. Screenshots lose quality, which Pinterest's own help says plainly. I had treated screenshotting as free. It is not.

## What's in this teardown {#whats-in-this-teardown}

Selecting a section jumps to it. The walkthrough at the end opens on this page.

<table class="contents-table">
<tr><th scope="row"><a href="#the-user-and-the-job">The user and the job to be done</a></th><td>Who I am as a user, and what I am trying to do.</td></tr>
<tr><th scope="row"><a href="#whats-working">What's working</a></th><td>Similar Pins, boards and sections, and an interface that stays out of the way.</td></tr>
<tr><th scope="row"><a href="#the-friction">The friction</a></th><td>The share sheet has no download option, and the workaround costs quality.</td></tr>
<tr><th scope="row"><a href="#the-proposal">The proposal</a></th><td>Three changes, each with its tradeoff.</td></tr>
<tr><th scope="row"><a href="#how-to-tell">How to tell if it worked</a></th><td>What I would watch in my own use, and what I cannot measure.</td></tr>
<tr><th scope="row"><a href="#what-i-learned">What I learned</a></th><td>Discoverability, not absence, and the copyright limit.</td></tr>
<tr><th scope="row"><a href="#sources">Sources</a></th><td>The Pinterest help pages I checked, with links.</td></tr>
<tr><th scope="row"><a href="#save-and-share-flow">The save and share flow, step by step</a></th><td>The verified steps, expandable below.</td></tr>
</table>

## Sources {#sources}

All four pages are from Pinterest's own Help Center, opened on December 1, 2026.

- [Download an image](https://help.pinterest.com/en/article/download-an-image): some Pins can be downloaded, video Pins cannot, and the option lives in the Pin's ellipsis menu on iOS and the web.
- [Create a board section](https://help.pinterest.com/en/article/create-a-board-section): sections organize Pins within a board, on desktop and in the app.
- [Download your Pinterest data](https://help.pinterest.com/en/article/download-your-pinterest-data): an account-wide data request from Privacy and data, with a download link by email within up to 48 hours. No per-board export.
- [Copyright](https://help.pinterest.com/en/article/copyright): permission to use an image should be sought from its copyright holder, and Pinterest does not have information about who owns the copyright of a given Pin.

What I could not verify: why a given Pin cannot be downloaded. Pinterest's help says not all Pins can be downloaded but gives no reason, so this teardown does not give one either.

## The save and share flow, step by step {#save-and-share-flow}

<details class="full-doc" markdown="1">
<summary><strong>Open the flow walkthrough</strong><span class="full-doc-sub">The verified steps for downloading, sharing, and organizing, expand to read them on this page.</span></summary>

<div class="full-doc-body" markdown="1">

### Download an image on iOS {#download-on-ios}

1. Tap the Pin you want to download.
2. Tap the ellipsis underneath the Pin.
3. Tap **Download image**.

The image is saved in the Photos folder on your device. You can also download from the home feed by tapping the ellipsis at the bottom right of the Pin.

Video Pins cannot be downloaded, including your own video Pins. Not all image Pins can be downloaded either. If you cannot see Download image, Pinterest's own troubleshooting suggests trying from the home feed, or trying a desktop or mobile browser instead of the app.

### Download an image on the web {#download-on-the-web}

1. Select the Pin you want to download.
2. Click the ellipsis next to the image.
3. Click **Download image**.

You can also download directly from the home feed by clicking the ellipsis at the bottom right of the image and choosing Download image from the menu. Downloaded images are usually saved to your device's default Downloads folder or Photos app, depending on your device and browser settings.

### What the share sheet offers {#the-share-sheet}

Tapping share on a Pin opens "Share Pin link". On my phone it offers WhatsApp, Messages, Copy link, Telegram, Line, and Email, plus a row of people I can send the Pin to. No download option appears there. That is the menu in my screenshot.

### Boards and sections {#boards-and-sections}

Boards are where you save, collect, and organize your Pins. Sections organize Pins within a board. On desktop, open the board, click the plus icon at the bottom, choose Section, name it, click Add, then use Organize to select Pins, click Move, and click Save next to the section. In the app, open the board, tap the plus icon, tap Section, name it, tap Next, select the Pins, and tap Done.

Saving a Pin adds it to one of your boards, which keeps the link to its source and helps Pinterest understand your taste. Downloading saves the image file to your device, and the file carries no link back.

### Your data, and what export covers {#your-data}

Pinterest offers an account-wide data request, not a per-board export. In the app, go to Settings, then Privacy and data, then Request your data, then Start request. Pinterest emails a download link within up to 48 hours. I have not requested my own data, so I have not verified what the archive contains, and this teardown does not describe it.

</div>
</details>
