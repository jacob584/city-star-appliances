# CITY STAR APPLIANCES website

A single-page, static appliance repair website. No build step and no dependencies.

## Files

- `index.html`: the complete site (HTML, CSS, and JavaScript in one file)
- `README.md`: this file

## Preview locally

Open `index.html` in a browser, or from this folder run:

    python3 -m http.server 8000

then visit http://localhost:8000.

## Publish with GitHub Pages

1. Create a repository named `city-star-appliances` on GitHub.
2. Upload `index.html` and `README.md` to the repository's main branch.
3. In the repository, go to Settings > Pages, set the source to "Deploy from a branch," choose `main` and `/ (root)`, and save.
4. The live URL will be `https://<your-github-username>.github.io/city-star-appliances/`.

## Before launch: items to update

- **Canonical URL, og:url, and JSON-LD `url`**: replace `https://example.com/` with the live address.
- **Service area** (JSON-LD `areaServed`): set it to the real area. None was supplied, so it is left as a note.
- **Contact form**: the form validates input but does not send anything until `FORM_ENDPOINT` in the script is set to a real form-handling service (for example Formspree or a serverless function). Until then, it tells visitors the request was not sent.
- **Google reviews link**: the "See our Google reviews" button opens a Google search for the business name. Replace it with the business's direct Google reviews URL.
- **Photography**: the site uses original illustrations instead of photos. Replace the illustrations with licensed or owned photos of technicians and appliances (for example, in the hero card and service tiles) before launch. Do not copy photos from another company's website.
- **Service hours**: the "Service hours" card says to call for availability. Add real hours if they are available.
- **Address**: none was supplied, so none is shown. Add one to the footer and schema if the business has a public address.

## Facts used on the site

- Phone: (202) 975-9620 (tel: links in the header, hero, contact section, footer, and floating mobile button)
- Rating: 5.0 stars from 578 five-star Google reviews, as supplied. No individual testimonials are included.

The JSON-LD markup deliberately omits `aggregateRating`. Google's guidelines restrict review markup on a page that does not show the reviews in a specific structured way, so it was left out to avoid a policy issue.
