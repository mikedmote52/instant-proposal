# Deploy InstantProposal to Vercel

## Option 1: One Command (Fastest)
Open Terminal, navigate to this folder, and run:

```bash
cd ~/Documents/side\ gig\ bot/prototypes/proposal-generator && npx vercel --prod
```

Follow the prompts. It will deploy to a live URL instantly.

## Option 2: GitHub + Vercel (Better for updates)
1. Create a new GitHub repo called `instant-proposal`
2. Push this folder to it
3. Go to vercel.com/new → Import the repo → Deploy

## Option 3: Drag and Drop
1. Go to https://vercel.com/new
2. Click "Create Empty Project"
3. Drag the `index.html` file into the project

The site is a single static HTML file. No build step needed. Zero dependencies.
