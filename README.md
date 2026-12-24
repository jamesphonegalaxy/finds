# James Digital Media — Top Finds & Deals

*As an Amazon Associate I earn from qualifying purchases.*

A fast, mobile-first dark-mode storefront for products featured on **[@jamesdigitalmedia](https://www.youtube.com/@jamesdigitalmedia)**.

- **Storefront (GitHub Pages):** https://jamesphonegalaxy.github.io/finds/
- **Custom domain target:** https://jamesdigitalmedia.com/finds/
- **Video reviews:** https://www.youtube.com/@jamesdigitalmedia

---

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page layout, SEO/Open Graph tags, verbatim Amazon disclosure, and lightweight search/filter script |
| `style.css` | Mobile-first dark-mode styles and responsive grid (`1` col mobile, `2` col tablet, `3` col desktop) |
| `products.json` | Single source of truth for all product links, stores, categories, badges, and optional images |
| `og-image.png` | `1200×630` social share preview card for YouTube, X, Discord, and iMessage |
| `.github/workflows/link-check.yml` | Validates `products.json` on push and audits Amazon + Temu links weekly |

---

## Adding or Swapping Product Links

Edit **`products.json`** directly on GitHub (no HTML edits required). GitHub Pages automatically rebuilds within ~1 minute after committing to `main`.

```json
{
  "id": "example-product",
  "title": "Product Name",
  "description": "One short line describing why it's great.",
  "category": "Kitchen",
  "store": "Amazon",
  "url": "https://link.amazon/YOUR_LINK",
  "badge": "Top Pick",
  "featured": true,
  "image": ""
}
```

- **Swap a link:** Replace `"url"` (and `"store"` if switching between `"Amazon"` and `"Temu"`). Setting `"store": "Amazon"` automatically styles the button as the primary amber Amazon CTA (`Check Price on Amazon`).
- **Add a category:** Type any new `"category"` name—filter pills and counts update automatically.
- **Add a product photo later:** Paste an HTTPS image URL or repo-relative path (e.g. `"assets/item.jpg"`) into `"image"`. Leave it `""` to use the clean icon-header card.
- **Pin top items:** Set `"featured": true` to sort a card first.

---

## Routing `jamesdigitalmedia.com/finds` on Cloudflare

Because this repository is a **GitHub Pages project site** (`/finds/`), adding a `CNAME` file here would map the root domain (`jamesdigitalmedia.com`), **not** the `/finds` subpath. Use a Cloudflare Worker route so `https://jamesdigitalmedia.com/finds/` stays in the browser address bar and relative assets (`./style.css`, `./products.json`) keep working:

1. **Confirm DNS is proxied:** In Cloudflare Dashboard → **DNS → Records**, make sure the root record (`@` / `jamesdigitalmedia.com`) is set to **Proxied (orange cloud)**.
2. **Create a Worker:** Go to **Workers & Pages → Create → Create Worker**, name it `finds-proxy`, and deploy this script:

   ```js
   const ORIGIN = "https://jamesphonegalaxy.github.io";

   export default {
     async fetch(request) {
       const url = new URL(request.url);

       // Ensure trailing slash so ./style.css and ./products.json resolve inside /finds/
       if (url.pathname === "/finds") {
         url.pathname = "/finds/";
         return Response.redirect(url.toString(), 301);
       }

       const upstreamUrl = `${ORIGIN}${url.pathname}${url.search}`;
       const upstreamReq = new Request(upstreamUrl, {
         method: request.method,
         headers: {
           "User-Agent": request.headers.get("User-Agent") || "Cloudflare-Worker",
           "Accept": request.headers.get("Accept") || "*/*",
         },
         redirect: "follow",
       });

       const response = await fetch(upstreamReq);
       const headers = new Headers(response.headers);
       if (url.pathname.endsWith("/products.json")) {
         headers.set("Cache-Control", "public, max-age=60");
       }

       return new Response(response.body, {
         status: response.status,
         statusText: response.statusText,
         headers,
       });
     },
   };
   ```

3. **Attach the route:** In the Worker → **Settings → Domains & Routes → Add → Route**:
   - **Route:** `jamesdigitalmedia.com/finds*`
   - **Zone:** `jamesdigitalmedia.com`
   *(Optional: also add `www.jamesdigitalmedia.com/finds*` if you serve traffic on `www`.)*
4. **Verify:** Visit `https://jamesdigitalmedia.com/finds` (should `301` to `/finds/`) and confirm `products.json`, `style.css`, and `og-image.png` all return `200`.

> **Simpler alternative (no Worker):** Use **Rules → Redirect Rules** to redirect `jamesdigitalmedia.com/finds*` to `https://jamesphonegalaxy.github.io/finds/` (`301`/`302`). This is zero code, though the browser URL bar will change to `jamesphonegalaxy.github.io/finds/`.

---

*Affiliate Disclosure: As an Amazon Associate I earn from qualifying purchases. Some of the links in the storefront are affiliate links. If you make a purchase through them, I may earn a small commission at no extra cost to you. Thank you for supporting the channel!*
