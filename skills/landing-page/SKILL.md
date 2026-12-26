---
name: landing-page
description: Use when the customer wants a landing page or sales page from this project, or a new one, saved, imported or published in SheetMind AI.
---

# Landing pages in SheetMind AI

## Import a page from the project

1. Find the page. It must be a finished HTML file. If the project is a framework app (React, Next.js and so on), build or render the page to static HTML first and tell the customer what will and will not carry over: scripts and outside forms are removed.
2. List the pictures the page uses. Only send files that belong to that page. Never send `.env` files, keys or anything the page does not need.
3. Call `get_upload_link`, then run the command in `import_a_page` with the real file paths: `page=@...` for the HTML, `css=@...` for a stylesheet, one `files=@...` for each picture. The page refers to each picture by its file name, so two pictures cannot share a name.
4. To add pictures without a page, use the command in `add_pictures`.

In Windows PowerShell type `curl.exe` instead of `curl` in either command: there `curl` can mean a different program that does not accept these options.

## Write a new page

1. Collect the facts from `get_business_profile` and `get_products_and_services`, or from the customer.
2. Write one complete, mobile friendly HTML document with its styles inside it, and save it with `create_landing_page`.
3. For a WhatsApp button link to `https://wa.me/<number, digits only>`. To show the workspace's published lead form add `<div data-sm-form=""></div>`.
4. For Arabic and other right-to-left pages set `lang` and `dir="rtl"` on the `html` element.

## Review and publish

- The result is a private draft. Offer `preview_landing_page` and tell the customer they can edit it in SheetMind AI.
- Publish with `publish_landing_page` only when the customer asks, after showing them what will go live.
