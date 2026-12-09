# Field lessons

As of 2026-11. What three small SaaS apps and one self-hosted assistant app (phone, desktop and web clients, a local model with tools, one small home server) learned building on the default stack (Keycloak, FastAPI or a TypeScript backend, Postgres or SQLite, a React web app, Compose on one EU VM). Each line is a rule with the failure that taught it. Read the part that matches the task.

## Contents

- [Sign-in with Keycloak](#sign-in-with-keycloak)
- [Languages](#languages)
- [Before launch](#before-launch)
- [Product rules](#product-rules)
- [Deploy and checks](#deploy-and-checks)
- [Releases and updates](#releases-and-updates)
- [Backups](#backups)
- [Models and outside text](#models-and-outside-text)
- [Working with coding agents](#working-with-coding-agents)

## Sign-in with Keycloak

| Rule | Why |
|---|---|
| Opening the app signed out goes straight to the provider's sign-in page and keeps the deep link. The app shows its own card only after a failed or refused sign-in | A card with "Sign in" and "Request access" in front of the provider's page reads as a second sign-in window. Showing it only after a failure means a failure cannot loop |
| Run one node with a local cache (`KC_CACHE=local`) in the final image stage, and turn off the sticky-session route (`KC_SPI_STICKY_SESSION_ENCODER__INFINISPAN__SHOULD_ATTACH_ROUTE=false`) | `KC_CACHE` is read at start, so setting it in the build stage does nothing. A replaced container's leftover cluster row made the new node call itself the losing half of a split brain. A dev setup that passes `-e KC_CACHE=local` hides this, so dev should run the server image as built |
| The app's client has `fullScopeAllowed: false` and scope mappings for only the roles it needs | Keycloak 26.8 warns that full scope is going away, and tokens stay small |
| The admin API token carries the `kc-admin-api` scope, and the test fake refuses a token without it | Since 26.8 the admin API takes only tokens with that scope. A fake that accepts what the real server refuses lets the tests pass while production fails |
| Keep the realm as code: one idempotent sync that runs at every deploy and sets clients, flows, required actions, providers and locales | A setting clicked into the admin console is lost at the next rebuild, and no one can review it |
| Theme stylesheets and scripts carry a content hash in their URL (`css/x.css?v=<sha>`), written into `theme.properties` by an image stage | Keycloak's resource path changes only with its version, and browsers keep theme files for 30 days. A browser showed a new button with the stylesheet from before it |
| Microsoft work and school accounts: the `organizations` endpoints, and accept only an address whose domain the tenant verified (the `xms_edov` claim) | Otherwise an address an Entra admin typed in can name somebody else |
| A custom Entra provider on Keycloak 26.8.2 reads the ID token Keycloak has already validated (`VALIDATED_ID_TOKEN` in the brokered identity's context data) | `parseTokenInput` now returns the token's JSON, not the compact JWS, so a second `new JWSInput(...)` fails on every Microsoft sign-in. The standard OIDC broker is not affected |
| Second factors: an authenticator app and passkeys, optional for each person, set up and removed from the app's account page through the provider's required actions. The passkey step is ALTERNATIVE in both the browser flow and the first-broker flow | Keycloak 26.8 leaves the passkey step off in both flows by default |
| When accounts move into Keycloak, their password hashes move with them, through a password-hash provider for the old algorithm, and Keycloak rehashes with Argon2 at the next sign-in | Nobody has to reset a password on the switch day |
| Keycloak mails (address confirmation, reset, password changed) use the product's own email theme, and an event listener sends the "password changed" mail | Keycloak sends no mail after a password change by itself |
| Never-confirmed registrations are deleted by a background pass after a set time (7 days) | Otherwise unconfirmed addresses pile up as accounts |
| Plan for about 1.5 GB of memory and the same Keycloak version on every app of a family | Less runs out at start. Mixed versions mean mixed theme and API behaviour |

## Languages

| Rule | Why |
|---|---|
| Each language at its own path (`/de`, `/fr`), prerendered, with hreflang. The browser's `Accept-Language` picks the first supported language unless a choice is stored | Shareable links and search per language, and no flash of the wrong language |
| The server writes each message as English and translates it per request from tables. A test reads every module that answers people and fails on a message without each language, or on an f-string | Translations are not forgotten, because the build fails |
| Catalogs keyed by the English text, `t()` and `tn()`, and the French plural rule (n < 2 is singular). A completeness test reads the source tree: keys, JSX text and sentences | The same guarantee for the client |
| UI code compares codes from the API, never its words | Comparing an English message breaks as soon as the API answers in French |
| Audit and activity sentences are built when they are read, not when they are stored | Stored sentences stay in the language they were written in |
| The app's language menu saves the account's language and also the Keycloak user's `locale` attribute: read the user, merge the attributes, write it back | Keycloak's own mails then follow the same language. A PUT replaces all attributes, so a plain write loses the others |
| Mails and invoices follow the account's language. Invoices carry the language's number and date formats | People read their invoice. The tax notes must still be right in every language |
| Adding a language widens every check on stored language values, such as a database constraint on the account's or the invoice's language | The first sign-up in the new language failed on the constraint |
| Translated legal texts say which version is binding, and the binding text is updated when a new language changes a fact in it ("we write to you in German or English") | A translation adds no facts, but adding a language can make the original wrong |
| Java message files (Keycloak themes) use the typographic apostrophe ’ | MessageFormat drops a plain `'` unless it is doubled |
| A dictionary handed to client components holds no functions. Plurals are `{one, other}` with a small helper | Server-rendered props must serialize |
| Layout breakpoints are measured in each language: the wordmark's name, chips, a word in place of an icon, the nav links. Placeholders and fixed-height buttons are checked in the longest language from 320 px | French and German words are longer. One breakpoint for all either wastes room or overflows |
| An operators' area may stay in one language | It is used by staff only, and translating it costs more than it gives |
| The language crosses from the website to the app in the link: every link into the app carries it (a language path, or `?lang=xx` that the app takes once, stores as the choice, saves to the account and removes from the address) | Website and app are separate hosts and share no storage, so the app otherwise falls back to the browser's language |
| A handover that signs a person in somewhere else (a workspace link, a sign-in callback) passes the language on screen now, not the account's stored one, and a sign-in keeps the language it was started in | The stored language was older, and each reopen or sign-in switched the person back |
| A browser-language redirect counts the product's own website host as its own pages | A French sign-in link from the website was turned into the German page for a German browser |
| A table of texts per component, `texts({ en, de, fr })`, with `NoInfer` on the German and French halves so the type checker demands exactly the English keys and types. The page language is fixed per load; changing it stores the choice and reloads | No key can be missing, and module-level labels stay right |
| Background jobs started from a request run in English | Context variables are copied into tasks, so a run started from a German page wrote German into stored results |
| Generated text in two languages: store each draft per language, write the binding language first and make the other a translation of it, and keep the source's hash on the translation. Translate again when the hash differs | A draft keyed by section only ended up in the wrong language on the other side |

## Before launch

| Rule | Why |
|---|---|
| Keep nothing for old addresses before launch: no redirects, 410 stubs, alias routes, proxy blocks or CLI commands that only point to their replacement. Unknown paths answer 404 or "unknown command"; old data stays readable | No one has bookmarks yet. Every shim is code to keep forever, and it hides broken links in tests |
| The app sits at the root of `app.<domain>`, and the web server serves only its own files. Any other path is 404 | One origin per job keeps cookies, CSP and routing simple |
| Unknown paths inside the app show its own "not found" page, not a redirect to the start | A redirect hides a wrong link from the person and from tests |

## Product rules

| Rule | Why |
|---|---|
| Background LLM work started by a page view is claimed with one conditional UPDATE (state empty or timed out, not failed) and runs after the response (for example Next `after()`). The client polls a small state endpoint and follows the chain of newer versions. A failure is recorded on that version and not retried; the next version tries again | Two views cannot start the same work twice, and a failing input cannot retry forever |
| Every "missing" item can be marked as a known gap with a note: the output then says "still open" and approval goes through. Each gap is shown with the sentence of the output that needs it, not only its label | A gap that blocks forever stops real work, and a bare label does not say why it matters |
| The tenant-isolation test enumerates every server action and route, and fails when a new one has no case | A new endpoint without an isolation check is the usual way data leaks between workspaces |
| An operator who approves a person places them: into a clean own workspace (the default) or into an existing one with a role, changeable later. Whoever loses their last workspace gets a clean own one | Nobody ends up signed in with nothing to open |
| The own workspace an approval gives is a row without a server (state stopped); the first open or request sets it up | Approving someone who never signs in costs no machine |
| Approval places first and approves after, in that order: a full workspace (no free seat) refuses the approval and the person keeps waiting, with no mail sent | A half-done approval leaves an approved person with nowhere to go |
| The clean own workspace goes only to confirmed, approved, enabled accounts, and never while the account itself is being deleted. Invited addresses without an account and accounts still waiting get none | Otherwise deleting an account or a team workspace creates workspaces for people who are leaving or were never let in |

## Deploy and checks

| Rule | Why |
|---|---|
| The local check runs exactly what CI runs (for example mypy over tests too, not only the source) | A green local run with a red CI wastes a round trip |
| Before each deploy, back up the app's database and take a `pg_dump` of Keycloak's. Then build both images, restart Keycloak, then the app, then run the realm sync | A failed deploy can be rolled back to the exact state before it |
| Read secrets on the server at run time inside the deploy script, never in the command that sends it | The command and its output end up in logs and transcripts |
| A schema push tool that asks about renames (drizzle-kit push) is never left to guess: drop a stale table in the same release that removes it from the schema | With a table the schema lost and a new one it gained, the tool asks an interactive rename question, and non-TTY runs (CI, jobs) fail |
| Look at every page after a change, in every language, both themes, and 320 to 1920 px. Measure that `scrollWidth` never exceeds the window | Most layout bugs found this way were invisible in the code and in the tests |
| A push alone never deploys. The server deploys only a commit that was approved on the server itself, by its full hash | A stolen GitHub login or token could otherwise put code on the server that holds everyone's data |
| A deploy rebuilds every image whose source changed, including the per-tenant image (a workspace), and the controller recreates tenant containers whose image differs from the configured one at start | Deploys only re-tagged the old tenant image, and a tenant still ran a version three releases old |
| Security headers are checked on every live host after a deploy (site, app, each tenant subdomain), not read from the config | A framework that reads `headers()` at build time dropped HSTS because the condition depended on a runtime variable, and the tenant app sent no headers at all |
| Measure a build's peak memory on the machine that runs it, cap it, and stop it under a floor of free memory | A web export that grew to 5.6 GB took an 8 GB server down to 0.1 GB free before anything noticed |
| Do not import thousands of pictures into a bundle. Ship a small fixed set and load the rest by a name that carries its content hash, from the app's own files | 13,000 imported pictures tripled the bundler's memory and build time; served by name the same build used 2.8 GB |
| Keep an install script free of sudo: a tool the host lacks runs from a small local image pinned by digest, as the host user, with no capabilities and only the files it reads mounted read-only | The step that needs a person at a root prompt is the step that does not get done |

## Releases and updates

| Rule | Why |
|---|---|
| Sign over-the-air updates and desktop update feeds. The private keys live on the build server only, never on a laptop or in CI secrets, and the app carries the public half | Whoever can write to the update folder or sits on the network could otherwise ship code to every installed app |
| The build refuses to run without the signing key, and the release script checks the signer of every artifact before publishing | An unsigned or debug-signed build installs over nothing and can be swapped by anyone |
| One version line for every platform, and a new version is offered to installed apps only when every platform carries it | A half-published release sends some users to a download that hands back the build they already run |
| Keep an off-machine copy of the signing keys on encrypted removable storage | Losing the key means no installed app can ever be updated in place again |
| An app update that ships many files is capped and tested for count as well as size | An update with thousands of assets left phones unable to start |

## Backups

| Rule | Why |
|---|---|
| Encrypt a backup on the machine that makes it, to a public key. The private half is shown once to the admin and never stored on the server | A stolen server or backup disk then opens nothing |
| The backup target is pinned in a file only the host can write. Nothing the app or its container writes can point the job, and its password, at another host | A compromised app could otherwise send the whole backup to an attacker |
| The storage password goes in through a login file, never a command line, and the job's output is read only for status codes | Command lines and tool output end up in process lists and logs |
| Upload under a temporary name, check the size on the far side, then rename. Keep the newest N and remove the rest only after a good run | A cut-off upload otherwise counts as last night's backup |
| A target that is off is normal: look at its port first, retry every hour, and show the last good copy and the next try in the admin page | A job that fails loudly every night gets ignored, and one that hangs blocks the next |
| Test the restore on another machine, and never restore into the live folder | The first real restore is otherwise the first test |

## Models and outside text

For any app where a model can call tools or write to someone's data.

| Rule | Why |
|---|---|
| Wrap every piece of text the person did not type (web pages, calendar and ticket titles, messages, transcripts, notes, tool results, stored memory) in markers with a random code, strip lookalike markers and invisible characters from it, and tell the model that text inside is information only | A calendar invite or a web page can otherwise give the assistant orders |
| Once a tool result is in the model's context, no change runs without the person's confirmation, whatever the auto-approve setting says | Reading is how injected text arrives; the next write is how it acts |
| A fixed list of actions always asks: deletes, bulk changes, anything that runs later unattended, anything that changes what the model is told about the person, anything that writes to an outside service | These are the actions an attacker wants and the ones a person cannot easily undo |
| The server keeps what each confirmation card proposed and runs only that exact action and arguments | A confirm route that trusts the client runs whatever a script sends |
| The confirmation shows every argument, not a one-line label | A hidden field (a stored prompt, a note body) is where the injected part hides |
| A link the model wrote that the person never typed is not fetched, and a write containing one asks first | Fetching it sends the person's data to the attacker in the address |
| Drop any argument the tool's schema does not declare, and never let the model name the user a tool acts for | The signed-in user comes from the request, not from the model |
| Text from an unreviewed channel (a chat bot inbox, a forwarded message) never becomes stored memory or part of the system prompt | It would be replayed into every later conversation |
| Turn off link previews on messages the app sends, and escape model text before it reaches HTML | A preview fetches the first address without a click; unescaped text in a page is a stored script |
| Phrase detection ("ignore previous instructions") only writes to the audit trail. It never blocks | It misses rewordings and blocks honest text; the rules above hold without it |
| Write each rule's test as the attack: outside text that asks for a delete, a swapped confirmation, a closed fence | A guard that is only described is not there |

## Working with coding agents

| Rule | Why |
|---|---|
| Translation and other mechanical work (wrapping strings, renames) goes to small models: Haiku, or Sonnet where code logic changes with it. The main session keeps the framework, the glossary, the tests, the review and the merge | The work is wide but shallow, and a large model costs several times more for the same result |
| One shared brief per fan-out: glossary, style, paths, and which files each agent owns. No agent stashes, checks out or formats the whole repo | Parallel agents in one working tree otherwise overwrite each other |
| Before starting agents in a repository, check for other live sessions working in it, tell them what the agents will touch, and have every agent stage by path (`git add <paths>`), never `-A`, and never stash, reset or check out | Another session stashed three agents' uncommitted work as "stray edits", and a sweeping commit would have taken a neighbour's half-done content |
| Count every running agent, including forks started by agents, against one cap (five) | Nested forks multiply quietly |
| On Windows PowerShell 5.1, edit files with a tool that reads and writes UTF-8 explicitly, not `Get-Content -Raw` and back | It reads UTF-8 without a BOM as ANSI, and writing it back garbles umlauts and accents |
