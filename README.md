<img src="docs/readme/hero.png" width="100%" alt="EasiMeal: turns what's in your kitchen into dinner. A cartoon chef waves beside the app's pantry screen.">

# EasiMeal

Tick what's in your kitchen and EasiMeal writes a full recipe around it, then walks you through cooking it. I designed and built it for iPhone, iPad and Android.

**Coming soon.** This page shows how the app works. The source code is private.

## Watch it

<a href="docs/easimeal.mp4?raw=true"><img src="docs/readme/preview.gif" width="100%" alt="Showcase video: ticking ingredients, getting a recipe, cooking step by step, spinning the wheel and planning a week of meals"></a>

Here is the full 28 seconds, with sound:

https://github.com/user-attachments/assets/e995ad92-e5f3-44a9-a289-0acacd86294c

## What it does

- **Cooks from what you have.** Tick your ingredients, or ask for a specific dish.
- **Guides you step by step.** Cook mode shows one step at a time, with timers.
- **Respects your diet.** Set your diet, allergies and the ingredients you avoid.
- **Decides for you.** Spin the wheel for something quick, spicy, cosy or sweet.
- **Keeps track of your kitchen.** Move what you bought from the shopping list to the pantry.
- **Plans your week.** Premium fills in breakfast, lunch and dinner, and you can swap any meal.

<p>
  <img src="docs/screens/1-home.png" width="24%" alt="Home screen with a recipe search, the weekly planner and ingredients to use soon">
  <img src="docs/screens/2-pantry.png" width="24%" alt="Pantry ingredients ticked by category">
  <img src="docs/screens/3-cook.png" width="24%" alt="Cook mode on step 2 of 3 with a timer and the ingredients for that step">
  <img src="docs/screens/4-planner.png" width="24%" alt="Meal planner showing breakfast and lunch for Monday">
</p>

On iPad, the pantry and shopping list sit side by side:

<img src="docs/screens/5-ipad.png" width="100%" alt="iPad layout with a sidebar, the pantry and the shopping list">

## How it works

The app never talks to an AI provider directly. Each request goes through my backend, which checks the account, writes the recipe and checks the result before sending it back.

```mermaid
flowchart LR
  A[Flutter app] --> B[Edge function]
  B --> C[Recipe search]
  C --> D[AI model]
  D --> E{Diet and allergy check}
  E -- passes --> A
  A <--> F[(Postgres)]
  A <--> G[(Offline copy)]
```

- **Starting from real food.** The backend can search about 57,000 published recipes, so the AI can adapt a dish that exists instead of inventing one.
- **Checking the AI.** Code compares each recipe with your diet and allergies. Telling the AI about them isn't enough on its own.
- **Staying available.** If the first AI provider is busy, a second one takes over.
- **Working offline.** Your pantry, shopping list and saved recipes are kept on the device.
- **Fair billing.** The server decides who has Premium, based on signed messages from the payment service.

| Part | Built with |
| :-- | :-- |
| App | Flutter, Riverpod, SQLite |
| Backend | Supabase: Postgres, Auth and Edge Functions in TypeScript |
| Recipe search | pgvector with full-text search |
| AI | Groq, with Gemini as backup |
| Subscriptions | RevenueCat |

Recipes and some dish pictures are made by AI, so always check ingredients for allergens yourself.

## Credits

Music in the video: "Happy Beats Business Moves Vol. 1" by Sascha Ende, [ende.app](https://ende.app), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It was trimmed to fit.

© 2026 Abdullah Mahmood. All rights reserved.
