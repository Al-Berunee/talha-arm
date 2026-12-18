# Talha Auto Rice Mill

GitHub Pages ready static website. No build step, no server needed.

## Structure

- `index.html` : the whole site (HTML, CSS, JavaScript in one file)
- `images/` : all site images, linked with relative paths

## Publish on GitHub Pages

1. Create a new GitHub repository.
2. Upload everything in this folder to the repository root, so `index.html` and the `images` folder sit at the top level.
3. In the repository go to Settings, then Pages.
4. Under Build and deployment choose Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
5. The site goes live at `https://<username>.github.io/<repository>/`.

## Edit prices, phone, capacity

Open `index.html` and edit the `CONFIG` block near the top of the script.
Prices, stock, daily capacity, phone and WhatsApp number all live there in one place.
Current prices and the 48 ton capacity are placeholders taken from the reference
site, replace them with Talha Auto Rice Mill's real figures before taking orders.

## Replace images

Drop new files into `images/` keeping the same file names, for example
`images/rice-sack.webp` for the hero sack photo and `images/mill-exterior.webp`
for the mill photo. No code change needed.

## Orders and messages

Order and contact forms open WhatsApp at +880 1949-496358 with the details
prefilled. There is no payment gateway and no server form.
