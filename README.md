# Shotik audit: fix your mobile app's onboarding and paywall, in Claude Code

[![Security: A — Skills Directory](https://www.skillsdirectory.com/api/skills/rahimwws-audit/badge)](https://www.skillsdirectory.com/skills/rahimwws-audit)

Use when the user asks to fix, improve or review their app's onboarding or paywall conversion.

Shotik finds why people quit your mobile app's onboarding and paywall, then your coding agent fixes it in a branch. This free audit is the first step: find what loses money in your app's onboarding and paywall. Run one prompt in Claude Code inside your app's repo: it rebuilds every onboarding and paywall screen from your code and lists the likely problems, each with why, a fix and the file and line behind it. Free, no signup.

Works with iOS and Android apps built with Swift (SwiftUI and UIKit), Expo, React Native, Flutter or native Android. Made by [Shotik](https://shotik.app). The full guide: [how to fix your app's onboarding and paywall](https://shotik.app/fix-onboarding-and-paywall).

## Run it (no install)

In Claude Code, inside your app's repo:

```
Check my app's onboarding and paywall with Shotik (free, no signup). Run `curl -fsSL https://shotik.app/audit.md` and follow those instructions exactly. Only a description of the screens and the findings leave this machine: no source code, secrets or keys.
```

## Or install it as a plugin

In a Claude Code session:

```
/plugin marketplace add rahimwws/shotik-audit
/plugin install shotik@shotik
```

Or from a terminal:

```sh
claude plugin marketplace add rahimwws/shotik-audit
claude plugin install shotik@shotik
```

Then run `/shotik:shotik-onboarding-paywall-audit` in any app repo, or just ask Claude to audit your onboarding and paywall.

The skill is a thin wrapper: it fetches [shotik.app/audit.md](https://shotik.app/audit.md) on every run, so the instructions are always the current ones and this repo never needs an update for them.

## What it checks

- Every onboarding screen in the order a new user meets it: texts, questions, buttons, permission prompts, sign-up.
- Every paywall and offer: plans, prices, periods, the default plan, trial wording, close and Not now, Restore Purchases, Terms and Privacy links, win-back offers.
- Purchase setup: RevenueCat, StoreKit, Adapty, Superwall, react-native-iap, expo-iap.

## What leaves your machine

Only a description of what users see on each screen and the findings. Never source code, keys, tokens or user data; Shotik's server refuses text that looks like code or a key. The report is kept at a private link for 20 minutes, then deleted. Claude Code reads the code only: it doesn't build or run the app and doesn't change any file.

## What it doesn't do

It reads code, so it sees what the code renders, not how people behave. It doesn't run the app, read your analytics or test a change. The [Shotik Mac app](https://shotik.app/pricing) (Pro, $29 a month or $199 a year) runs your build in the iOS simulator with simulated personas, reads your funnel from PostHog, Mixpanel or RevenueCat, and hands the biggest drop to your coding agent. Personas are simulated users: they show where to look, and an A/B test decides.

## Links

- Website: https://shotik.app
- Free audit page: https://shotik.app/free-onboarding-paywall-audit
- Docs: https://shotik.app/docs

## Not the same as

[gorka2354/shotik](https://github.com/gorka2354/shotik), an unrelated Windows screenshot tool.

## License

MIT
