# NIK Engineering website - Live

One-page website for NIK Engineering, an industrial tools and consumables supplier in Coimbatore.

## Files

- `index.html`: the whole page, with its styles and script
- `moon-map.js`: surface images for the 3D moon on the home screen
- `img/`: logos and product pictures
- `netlify.toml`: Netlify settings

## View it on your computer

Open `index.html` in a browser. An internet connection is needed for the Poppins font.

## Change the contact details

In `index.html`, search for these and replace every match:

- WhatsApp: `918220111844`
- Phone: `+91 82201 11844` and `+918220111844`
- Email: `nikengineering@outlook.com`

## Enquiry forms (Netlify Forms)

There are two forms: `enquiry` (Contact section) and `price-request` (the "Ask for a price" popup). They only send on a site hosted by Netlify.

1. Deploy this repository on Netlify. Leave the build command empty.
2. In the Netlify project, open **Forms** and select **Enable form detection**.
3. Deploy the site again, because Netlify looks for forms during a deploy.
4. Open **Forms > Submission notifications** and add an email notification for `nikengineering@outlook.com`.
5. If Netlify sends a confirmation email to that address, open it and select **Confirm**.
6. Send one test enquiry from the live site. Check the Junk folder too.

## Image rights

Brand logos and product photos belong to their owners. Get their permission before using them.
