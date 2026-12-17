![From idea to app with Expo. A Kyoto photo stamp sits on a globe.](assets/cover.jpg)

# Build a travel journal with Expo

I wanted to spin a globe, tap a photo from Kyoto, and remember what I did there. That’s how I ended up building **Postmark**.

Have an app idea living in your head? [Copy the first prompt](PROMPTS.md#1-describe-the-app) and swap in your idea. This is a guide, so you can leave GitHub open and build in a fresh folder.

**Before you build, [give your agent this checklist](CHECKLIST.md).** Have it prove the services work first. Then make it show you what happens after someone taps Save, closes the app, signs back in and deletes their data.

## Follow along

| In the video | What to do |
| --- | --- |
| 0:13 · Pick an agent | You can talk through the idea with [Grok](https://grok.com/), [ChatGPT](https://chatgpt.com/) or [Claude](https://claude.com/). For the build, use a coding agent that can edit files and run commands. |
| 0:22 · Set up accounts | [Sign up for Expo](https://expo.dev/signup). I also set up [Supabase](https://supabase.com/dashboard/sign-up) to save trips and photos. [Check your connection](https://supabase.com/docs/guides/getting-started/quickstarts/expo-react-native). |
| 0:35 · Open a workspace | I used [T3 Code](https://t3.codes/docs/install) to talk to my agent and [Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) as the model. Open an empty project folder in your own setup. |
| 0:55 · Describe the app | Start with [the Postmark prompt](PROMPTS.md#1-describe-the-app). Give your agent one thing you want to be able to do from beginning to end. |
| 1:21 · Get questions first | Install [Expo Skills](https://docs.expo.dev/skills/) for your agent. I used Matt Pocock’s [grill-me](https://www.skills.sh/mattpocock/skills/grill-me) to work through decisions before building. |
| 1:51 · Show what you mean | I found references on [Pinterest](https://www.pinterest.com/). I told my agent which detail I wanted to keep. Each place on the globe should have a photo inside a postage stamp. |
| 2:14 · Review the screens | [Ask for a preview](PROMPTS.md#2-review-the-design) of each screen. Talk through what you like, what’s missing, and what should happen when you tap. |
| 2:34 · Test the app | [Expo Simulators](https://docs.expo.dev/eas/simulators/get-started/) lets agents try the app on remote devices. At 3:05, watch the globe on the left and the Kyoto photos on the Duo. [Here’s what to test](PROMPTS.md#4-test-the-build). |
| 3:48 · Try it yourself | Install [Expo Go](https://expo.dev/go) and [open your project on your phone](#open-it-on-your-phone). At 4:15, you can see the globe spin and the Kyoto journal open. |

## Open it on your phone

Once your agent has a version that works in Expo Go, put your computer and phone on the same Wi-Fi. Ask for [a QR code](PROMPTS.md#5-get-a-qr-code) or run this inside **your app’s folder** with [Node.js LTS](https://nodejs.org/en/) installed.

```sh
npx expo start --go
```

Scan the QR code with Camera on iPhone or **Scan QR code** in Expo Go on Android. If prompted, sign in with the same Expo account on both devices. Keep the terminal running while you make changes. [Expo’s setup guide](https://docs.expo.dev/get-started/start-developing/) covers connection issues.

Try one small change. Ask your agent to make the Kyoto stamp bigger, then check whether it’s easier to tap.

## Before you share it

- **Cloud testing is optional.** Expo Simulators requires a paid plan. Check [usage and device limits](https://docs.expo.dev/eas/simulators/reference/usage-and-billing/) before starting sessions. The wall in the video used three cloud devices and a local iPad mini simulator. A teammate on Windows or a phone can use a [shared browser preview](https://docs.expo.dev/eas/simulators/how-to/hand-off-a-session/).
- **Keep trips private.** Use sample data while testing. For real accounts, use a [publishable key](https://supabase.com/docs/guides/getting-started/api-keys) in the app and set [row-level security](https://supabase.com/docs/guides/database/postgres/row-level-security) so people can only access their own entries. Keep secrets out of the app, chat and Git.
- **Try the whole app.** [Check every screen](CHECKLIST.md#walk-every-screen), [test real sign-up and deletion](CHECKLIST.md#make-a-real-account-and-follow-the-data), then [verify the installed build](CHECKLIST.md#before-you-call-it-ready).

[Build with Tori](https://www.buildwithtori.com/)
