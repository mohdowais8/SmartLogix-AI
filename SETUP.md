# SmartLogix AI source

Download **SmartLogix-AI-source.zip** from this repository and extract it. Open the directory containing package.json. The archive includes the React frontend, TypeScript backend, optimizer, Firestore rules, synthetic data and tests.

## Local development

1. Install Node.js 24 and npm. Run `npm install --legacy-peer-deps` in the extracted directory. Review package scripts before running them.
2. Use a separate Firebase project with Google sign-in enabled and localhost authorized. Set up Firestore, review firestore.rules and apply the rules to that database. For email login enable Email/Password and verify your email.
3. Copy `firebase-applet-config.example.json` to `firebase-applet-config.json`. Supply your Firebase web app configuration and correct Firestore database ID. Do not use a service-account key.
4. Copy `.env.example` to `.env` for local development. Provide your own GEMINI_API_KEY to the server only. Keep both local configuration files out of Git. For hosted environments use a secret manager. Live calls may incur charges.
5. Run `npm run dev` and open http://localhost:3000. Use the demo workspace and synthetic invoices for testing.

## Checks

From the extracted project directory with Node.js 24:

```sh
node tests/validateOptimizer.ts
node tests/verifySaasIsolation.ts
node firestore.rules.test.ts
```

These checks cover the optimizer, isolation logic and static rule assertions. Run emulator and signed-in integration tests separately. After installing dependencies and configuring Firebase, run `npm run lint` and `npm run build`.

## Public export

The deployed Firebase configuration, redundant rules backup and AI Studio editor link are excluded. The sample environment is blank. Phone and tax examples use dummy values. Two modules use explicit TypeScript import extensions for the Node tests. The hosted demo is a separate deployment.
