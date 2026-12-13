# DREAMSheet AI

[Open the public MVP](https://dreamsheet-ai-mvp.vercel.app/) | [See the walkthrough](https://bishalkumarpandey.vercel.app/work/dreamsheet-ai)

DREAMSheet helps a coach and client turn a broad goal into a plan. Pick a **Domain**, compare current and target **Ratings**, define **End-goals**, record **Affirmations** and assemble a **Masterplan**.

The hosted app starts with account access. The React interface uses browser storage for progress and Supabase for authentication and saved plans. Browser data can disappear when site data is cleared. Use fictional examples for testing.

## Try the manual path

The [earlier public version](https://github.com/Prakashbishal/dreamsheet-ai-mvp/tree/a519b9d) in the walkthrough runs locally without sign-in. Choose Add Custom, enter Creative writing, complete the discovery questions and create focus areas. If suggestions fail, review the defaults or add your own. Continue to Ratings and refresh to check the restored domain and scores. This recording uses simulated user details with API requests blocked.

## Local development

Use a current Node.js LTS release with npm.

~~~sh
npm ci
npm run lint
npm run build
npm run dev -- --host 127.0.0.1
~~~

Open the local URL printed by Vite. The lint script runs TypeScript checks. A successful build alone does not enable hosted services.

For signed-in flows, configure VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY in an untracked .env.local using a dedicated development instance. Review the [migrations](supabase/migrations) against the existing schema and check [access controls](supabase/manual-tests) before testing with accounts. Vite alone does not run the serverless functions. Keep service credentials out of the browser bundle, including values in Vite define settings.

This repository documents the public MVP. Commercial beta workflows, customer records and private service configuration are outside this guide.
