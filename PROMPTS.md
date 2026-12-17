# Prompts for your coding agent

These are adapted from the [walkthrough](README.md). Copy one block at a time. If you have a different idea, swap the first paragraph for what you want to do when you open your app.

## 1. Describe the app

```text
I want to build Postmark, a travel journal. When I open it, I want to
spin a globe, see photos of places I’ve visited, and tap a photo to
read what I did in that city. I want to be able to write a short entry
and add photos from my phone.

Use Expo. I want to try the first version on my phone with Expo Go.
Start with sample trips to Kyoto and Lisbon. Plan for Supabase to
save each person’s trips and photos later.

Before writing code, check whether you have Expo Skills. If you need
me to install or sign in to anything, walk me through it.

Use grill-me if it’s available. Otherwise, ask me one question at a
time. Start with what happens when I tap a stamp. Recommend an answer
and tell me what I’d be giving up. Summarize the decisions and wait
for me to confirm the plan.
```

[Expo Skills setup](https://docs.expo.dev/skills/) · [grill-me setup](https://www.skills.sh/mattpocock/skills/grill-me)

## 2. Review the design

Attach a few references and explain the specific detail you want to borrow.

```text
I like the perforated edges in these references. Make each photo on
the globe feel like a postage stamp. Use that same photo in the Stamp
Book so I can recognize the trip in either view.

Show me the globe, the Stamp Book, the Kyoto journal, and the screen
where I add a memory. Walk me through tapping the Kyoto stamp and
getting back to the globe. Let me review each screen before you build.
```

## 3. Build one complete trip

```text
Build the approved screens in this project. First get one trip working
end to end with sample data. I should be able to spin the globe, stop
it with my finger, open Kyoto, swipe through the photos, add a note,
and find it again in the Stamp Book after reopening the app.

Keep the first version compatible with Expo Go on my phone. Before
adding a feature that requires a custom native build, explain the
tradeoff and ask me. Tell me what works and what still uses sample data.
```

Once the local version works, you can [connect Supabase](https://supabase.com/docs/guides/getting-started/quickstarts/expo-react-native).

```text
Show me how to connect a new Supabase project. Walk me through sign-in
and photo storage. Show me the access policies before applying them.
Use two test accounts to check that one person can’t see the other’s
entries or photos. Never ask me to paste a secret key into chat.
```

## 4. Test the build

You can run these checks by hand. If you want your agent to run them, start with the [Expo Simulators guide](https://docs.expo.dev/eas/simulators/get-started/) and [agent-device](https://docs.expo.dev/eas/simulators/how-to/drive-the-device/).

```text
Use demo data. Before starting cloud sessions, check my Expo Simulators
access and available capacity. Tell me what will use my plan and wait
for my approval. Keep the sessions private.

If you can run multiple agents, give each one a device and a task.
If we have fewer devices, run the checks one at a time.

1. On iPhone, flick the globe, stop it, and tap Kyoto. Does it stutter
   or open the wrong trip?
2. On Android, switch between the trip list and the globe. Does the
   selected trip stay in sync?
3. On a wider phone, swipe through Kyoto. Does each caption match
   its photo?
4. On a tablet, open the Stamp Book, rotate the screen, and check
   for clipped photos or buttons.

Show me what you actually tried, what failed, and a screenshot or
recording for each device. Mark any skipped checks. Stop every cloud
session you started when you finish, including if a test fails.
```

## 5. Get a QR code

```text
Check that this project works with the Expo Go version on my phone.
Start the Expo development server for Expo Go and show me the QR code.
Keep the server running. Walk me through opening it on my phone.
```

When you spot something, describe the gesture and what you expected. Try “When I flick the globe, the first tap should stop it. Only the next tap should open a trip.”
