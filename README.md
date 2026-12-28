# GlowAI · Personalized makeup
**Khadija Absi** · Computer Engineering, Birzeit University · Graduation project with Tasneem and Maisam

What happens when someone saves two colors of the same lipstick? A product ID alone loses the distinction. GlowAI keeps the selected shade with the favorite so the user can return to the same color.

![Offline demonstration of the product and shade picker](media/selection.png)

[Watch the shade walkthrough](media/GlowAI-Demo.mp4) · [Inspect the standalone demo](index.html)

### Try it locally

Download this repository, extract the ZIP and open **index.html** in a browser. Select **Rosewood**, save it, then do the same for **Apricot**. Open **My Favorites** and remove Rosewood. Apricot should remain selected when you return to its product page.

The screenshots and silent video show an interactive web prototype built for this portfolio. It uses fictional shades and in-memory state. Refreshing clears the selection. The Flutter application, personal photos, training data and model weights stay private.

## How the team application works

GlowAI helps users explore recommended looks, try a reference style on a portrait, and revisit saved looks and products. A custom reference lets the user bring their own example.

```mermaid
flowchart TD
  A[Flutter client] -->|Portrait| B[FastAPI]
  B --> C[Face validation and alignment]
  C --> D[Facial masks and features]
  D --> E[Reference ranking]
  E -->|Suggested looks| A
  A -->|Selected or custom reference| F[Makeup transfer]
  F -->|Generated look| A
  A -->|Saved looks and shade favorites| G[(Supabase)]
  G -->|Product catalog| A
```

## My engineering work

- **Image preprocessing.** I worked on single-face validation, alignment and facial masks. Alignment gives the downstream models a consistent starting point even when a portrait is tilted.
- **Model training.** I trained a BiSeNet face parser for 30 epochs on 1,588 pseudo-labeled images. The labels came from a model, so training loss alone cannot establish accuracy against human annotations.
- **Backend integration.** I connected Flutter screens to FastAPI and worked on storing generated looks and facial analysis in Supabase. I also deployed parts of the backend on Modal for testing.
- **Product data.** I connected the product views to catalog records and worked on storing favorites by shade. The migration preserved older records and used matching catalog entries where available.

## A small design decision

| Action | Saved shade IDs in the demo |
| --- | --- |
| Save Rosewood | BL-2 |
| Save Apricot from the same product | BL-2, BL-3 |
| Remove Rosewood | BL-3 |

The demo uses a set of shade IDs to prevent duplicate entries. The full app also needs an account boundary so two users can keep independent collections. This example was written separately for the portfolio and contains no private application code.

[More projects by Khadija](https://github.com/khadijaAbsi)

![Two favorite shades from one product](media/favorites.png)
