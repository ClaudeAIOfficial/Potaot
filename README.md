# Potatoes Against AI

The movement's website. Made by humans. Imperfect on purpose.

## How joining works

1. Someone fills in the **Join Potatoes** form and uploads a photo of a potato they carved.
2. The request arrives by email (sent through [FormSubmit](https://formsubmit.co), photo attached).
3. You decide. Nothing goes on the site until you approve it.

## Approving a potato

1. Save the photo from the email into the `potatoes/` folder, e.g. `potatoes/sad-gerald.jpg`.
2. Add an entry to `potatoes.json`:

```json
[
  {
    "image": "potatoes/sad-gerald.jpg",
    "potato_name": "Sad Gerald",
    "name": "Anna",
    "from": "Hamburg",
    "why": "Because my grandfather farmed too."
  }
]
```

3. Commit and push. It shows up on the Potato Wall.

Only `image` is required. Never put people's email addresses in `potatoes.json`, since the file is public.

## Setup (once)

In `index.html`, replace `YOUR_EMAIL_HERE` in the form's `action` with the email that should receive join requests.
The first submission triggers a confirmation email from FormSubmit; click it to activate the form.
FormSubmit then gives you a random alias to use instead of your real address, so it isn't visible in the page source.
