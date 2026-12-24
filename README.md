# private ai chatbot: How Private Is Aderra Really, and Which One Should You Actually Choose?

A private AI chatbot can mean three very different things: a model that runs entirely on your phone, a cloud assistant that promises not to train on your chats, or an assistant whose conversations are deleted quickly. Aderra belongs to the second group. That distinction matters, and it is the fastest way to avoid buying the wrong product.

If you want a capable web assistant with chat, file uploads, image and video generation, and paid plans built around heavy usage, Aderra is a credible option. If your main requirement is that conversations never sit on a company’s servers, Aderra is not that product.

You can test the free tier before paying through my [👉 Aderra free plan and account link](https://aderra.ai/r/5DS3G7FV). I may earn a commission if you later subscribe. That gives me a reason to be direct about Aderra’s limitations: a subscription that fails your privacy requirements is not a good outcome, whether or not it generates commission.

## Aderra plans, prices, and what you get

Prices below are the currently displayed Aderra prices. Annual billing is confirmed for Plus and Pro; I have not assumed an annual discount for Creator.

| Plan | Price and billing | Main limits and differences | Get started |
| --- | --- | --- | --- |
| **Free** | $0, no card needed | 10 chat messages per day; 1,000 credits per month for images and video, with the final 200 credits reserved for chat; 128k-token context; access to unfiltered models | [ Try Aderra Free](https://aderra.ai/r/5DS3G7FV) |
| **Plus** | $20/month, or $200/year | 21,000 credits per month; 256k-token context; unfiltered image and video generation; terminal integrations | [ Get Aderra Plus](https://aderra.ai/r/5DS3G7FV) |
| **Creator** | $50/month; no annual price verified here | 52,500 credits per month, described as 2.5× Plus usage; up to 1.1B tokens; 1M-token context; unfiltered image and video generation; terminal integrations | [ Get Aderra Creator](https://aderra.ai/r/5DS3G7FV) |
| **Pro** | $100/month, or $1,000/year | 105,000 credits per month, described as 5× Plus usage; 1M-token context; unfiltered image and video generation; terminal integrations | [ Get Aderra Pro](https://aderra.ai/r/5DS3G7FV) |

The annual Plus and Pro plans each give you two months without the corresponding monthly charge. Plus works out to about $16.67 per month when paid annually, saving $40 against twelve monthly payments. Pro works out to about $83.33 per month, saving $200. Paying annually only makes sense after you know you will use the service.

One detail is easy to miss in the free plan: credits are not a simple equivalent of chat messages. Image, video, and chat usage draw on the plan’s credit system, and Aderra does not publish a fixed “one credit equals one message” conversion in the pricing material used here. Judge the free tier by the hard limit you can see—10 chat messages per day—and treat the credit allowance as a separate allowance for visual generation and eligible usage.

## What Aderra keeps about your conversations

Aderra’s own privacy documentation is clearer than many “private AI” advertisements, but its policies require more than a casual skim.

Aderra says it does **not** use your conversations to train AI models and does not sell them. That is meaningful, but it does not mean your conversations remain on your device.

Your conversations are stored in your account so that you can return to them. They remain there until you delete the conversation or your account. Your prompts are also sent to the AI providers running the models, because that is how Aderra generates an answer. Aderra says those providers are contractually barred from training on your prompts. Contractual restrictions are not the same as end-to-end encryption or local inference: the model provider still has to process the content of your request.

For ordinary use, the practical privacy picture is:

- **Stored by Aderra:** your conversations, including archived ones, remain in your history until deleted.
- **Sent elsewhere for processing:** your messages go to the AI model providers Aderra uses.
- **Not used for model training according to Aderra:** neither Aderra nor the providers it contracts with are supposed to train on them.
- **Not anonymously usable on the web:** using Aderra’s web service requires an account, created with an email address or Google account. The website is for adults aged 18 and over.
- **Some technical data is logged:** server logs can include your IP address, browser, requested pages or endpoints, and on some events your account ID or email. Most logs are gone within weeks according to the privacy documentation, which also says there is no fixed deadline for all server logs.

So Aderra’s strongest privacy promise is **policy-based non-training plus account-level deletion controls**. It is not a promise that nobody at a service provider can ever process your data, and it is not a zero-retention architecture.

If your questions involve health symptoms, debt, legal exposure, intimate relationships, or other material you would not want associated with an account, ask yourself a blunt question: would “we do not train on it” be enough? For many people it will be. For someone seeking to keep a conversation off cloud servers altogether, it will not.

## Temporary chat helps, but it is not immediate disappearance

Aderra offers **temporary chats** for conversations you do not want in your normal history. Each message in one of these chats is deleted **24 hours after it was sent**, rather than waiting for you to clean up your account.

There is an important backup qualification. The same documentation says a backup copy can exist for up to two more weeks. Its general backup section describes backups as being overwritten on a rolling cycle of roughly two weeks, while noting that the formal Privacy Policy permits up to **90 days**.

That does not make temporary chat useless. It substantially reduces how long content is intentionally retained and removes it from your ordinary history. It just should not be described as “deleted forever after 24 hours.”

Aderra also collects ordinary account information:

- Your password is stored only as a salted hash.
- Your account record—email, name, avatar, and password hash—remains until you delete the account.
- Payment and credit records retain amounts, dates, your plan, and payment status for as long as tax and accounting law requires. These records do not contain your conversations.
- Usage records can include the model used, token counts, credits, and time. They likewise remain for accounting purposes and do not hold your conversation text.
- Support conversations are not automatically deleted. They are kept so Aderra can follow up, including in backups, unless you ask for deletion.

After account deletion, Aderra’s privacy policy says your account, conversations, and generated media are removed within **30 days**, with backups overwritten on their own cycle within **90 days**.

## Deleting a chat does not necessarily delete everything attached to it

This is one of the most useful things to understand before uploading sensitive material. Deleting a conversation and deleting your data are related actions, but they are not always the same action.

| Content | What deletion actually does |
| --- | --- |
| **One conversation** | Delete it from its sidebar menu. Images Aderra generated inside it are deleted with it. Files you uploaded are **not** deleted by this step. |
| **Your entire chat history** | Use **Settings → Data & Privacy → Delete all chats**. This still leaves uploaded files and generated images behind. |
| **Uploaded files and generated images** | Go to **Settings → Data & Privacy → Manage files**, or delete your whole account. |
| **Generated videos and songs** | Deleted 30 days after creation. Until then, anyone who has the link can play them. Removing the chat removes the link, not necessarily a provider’s own copy. |
| **Studio pictures and voice-overs** | Normally deleted after 30 days. Enabling **Temporary storage** in the Studio’s Gallery reduces this to 24 hours. Files you add in the Studio are deleted after one day. |
| **Code sandbox contents** | Code, installed packages, and sandbox files are deleted seven days after the last code run in that conversation. |
| **The entire account** | Use **Settings → Account → Delete account**. The removal timelines above still apply. |

The video and music rule deserves special attention. If a generated item is accessible through a link, “delete the chat” is not a reliable way to make that media unavailable to everyone holding the link. Do not treat private generation as access-controlled publication.

## Ads, analytics, and cookies deserve a straight explanation

Aderra’s position that it does not sell conversations or train on them does not mean its website is completely free of marketing technology.

It uses **Umami**, a self-hosted, cookieless analytics tool, to count visits and see referring pages. Umami is described as storing no personal data and sharing nothing with third parties. When you arrive from another site, Aderra can also set a first-party cookie named `aderra_src`. It records the referring site’s domain, not the full address, plus campaign tags. If you register, it can be retained with your account for attribution; it is not used for advertising and expires after 90 days.

The more consequential case is arrival from a Google or Reddit advertisement. In that situation, Aderra sets a first-party click-reference cookie for 30 days, and the advertising platform’s tag can report your visit, sign-up, and plan purchase. The information reported for a purchase includes the plan’s list price, currency, and a payment reference. The platform can also receive your IP address and browser information.

Aderra says that platform never receives your email, name, chats, files, or anything you write. It also says these tags do not load if you did not arrive through one of those ads, and that they never load in the phone apps. In the EEA, the UK, and Switzerland, it says Google’s tag sets no cookies and is not used for ad personalisation.

For most buyers, that is a reasonable trade-off. For someone who wants zero advertising-platform contact under any circumstances, how you reach the site matters.

## Where Aderra is genuinely good value

Privacy is only one part of the buying decision. A chatbot can have an admirable policy and still be poor value if its limits do not fit your work.

Aderra is strongest when you want **one account for several kinds of AI work**. Its plans combine chat with image and video generation on a shared credit balance. Higher tiers add larger contexts, and the service also offers terminal integrations for Claude Code, Codex, and Cursor running on Aderra models. Its developer API supports OpenAI- and Anthropic-compatible workflows, with chat, image, video, and speech endpoints.

That makes Plus more defensible at $20 than its price alone suggests **if** you will use both chat and generation. Paying separately for a general chatbot and a visual-generation service can cost more, and managing separate balances is annoying. Conversely, if all you want is text chat, you may end up paying for capability you barely touch.

Plus is the sensible first paid tier for most people because it doubles the context window from Free’s 128k to 256k tokens and raises the monthly credit allowance from 1,000 to 21,000. Creator is a substantial jump rather than a mild upgrade: 52,500 credits and a 1M-token context. Pro is for people who already know Plus and Creator are too small, not a default choice for casual users.

Before committing to a year, use the free plan for a week and count three things: how often you hit the ten-message ceiling, whether you need files and long contexts, and how quickly visual generation consumes credits. If you already know you need more than occasional chat, [👉 start Aderra and move from Free to Plus when the limits become real](https://aderra.ai/r/5DS3G7FV).

## Aderra compared with more private alternatives

There is no universal winner here. The right answer depends on whether your threat model is “I do not want my provider training on my life” or “I do not want my life to leave this phone.”

| Service | Where processing and storage happen | Privacy trade-off | Cost and best fit |
| --- | --- | --- | --- |
| **Aderra** | Cloud service; prompts go to model providers, and ordinary conversations stay stored until deleted | Strong non-training and non-sale commitments, but not local-only and not zero-retention | Free, then $20/month Plus. Best for cloud convenience, multimodal work, files, and heavier generation |
| **Private.ai** | Saved chats are described as stored encrypted on your device, but questions are sent for processing | More restrictive storage claims and anonymous account-number sign-up; not simply an offline-only product | $12.99/month or $129/year. Better for people prioritising chat privacy controls over Aderra’s broader media workflow |
| **Private LLM** | Models run offline on iPhone, iPad, or Mac after download | Chats stay on the device; no account, ads, or tracking. Web search is optional and connects your device to search and result sites | $4.99 one-time listing price. Strong fit for Apple users who want local models and document or image handling |
| **Cloaked** | AI runs on the iPhone or iPad; offline except model downloads and web search | No account or tracking, and detailed disclosure of what search sends. Local models can still make mistakes | Free listing price. Good for low-cost offline chat on compatible Apple devices |
| **Brello** | Chat and photo analysis run on an Android device; offline chat; web search only when enabled | No account or cloud by default. Only data leaves for a web search you initiate, according to its listing | Android-focused local option; Google Play showed 100+ downloads at the time of the listing, so it is a much smaller product to assess |

### Private.ai: closer on privacy positioning, different in scope

Private.ai’s monthly price is lower than Aderra Plus, and its annual plan is $70 cheaper than Aderra’s $200 Plus annual plan. It offers encrypted local storage for saved chats, deletion controls including a one-tap **Panic Wipe**, a **Privacy Veil** that blurs older messages on screen, and memory that remembers only what you choose. It also permits an anonymous account number instead of an email address.

Its marketing needs careful reading, though. The website repeatedly says conversations “never leave your device,” while its FAQ says messages are encrypted on the device before they are sent, and its Google Play description states that each question is encrypted, sent for processing, and not stored once the answer returns. Those statements can fit together if local storage and remote inference are both involved, but they are not identical claims. A buyer seeking fully offline processing should not assume that Private.ai provides it merely because the homepage uses broad wording.

Its Play Store data-safety section also declares potential collection of personal and financial information and sharing of device or other IDs with third parties. Store declarations can cover app functions such as payments and do not automatically contradict “no ads” or “no chat history on servers,” but they are worth noticing when comparing absolute privacy slogans.

Choose Private.ai over Aderra when encrypted local history, anonymous sign-up options, and privacy-screen features matter more to you than Aderra’s combined image, video, terminal, and API offering.

### Private LLM and Cloaked: better when “off the cloud” is non-negotiable

Private LLM runs downloadable open models on your Apple hardware. It supports PDFs and text or Markdown documents, image questions on compatible models, optional web search, on-device JavaScript code execution, incognito chats, and export to Markdown. Its main barrier is hardware and software compatibility: the listing specifies iOS 27 or iPadOS 27, or macOS 27, and Apple silicon on Mac. Larger models also require more memory, with the largest intended for Macs.

Cloaked is less demanding in several respects. It requires iOS or iPadOS 17.6 or later and comes with a small Qwen model ready to use. Its 3.0 release adds projects, eight built-in assistants, PDF and scanned-document handling, Siri and Shortcuts, backup, and 13 models in total. Some models can process images, and nine can spend time reasoning before answering.

Cloaked’s search disclosure is unusually specific. A search can send up to ten search words derived from your message—and the preceding message for a follow-up—rather than your whole message. It excludes certain email addresses, phone numbers, long numbers, very long words, and information stored in About me, although names you type can still be sent. You can make every search pause so you can review and edit the search words first. DuckDuckGo and result sites can still see your IP address, as they would through a browser.

Also note that Cloaked’s manual backup file **is not encrypted**. Keep it somewhere safe. And its own description warns that small models can be wrong. Local inference protects the conversation from a cloud chat provider; it does not make the model infallible.

Choose either of these over Aderra when server storage is unacceptable and you are willing to accept smaller local models, device requirements, and fewer cloud-heavy features.

## Who should choose Aderra

Aderra makes sense for you if all of these statements are broadly true:

- You are comfortable with conversations being stored in a cloud account until you delete them.
- Non-training, non-sale, provider contracts, and deletion controls satisfy your privacy needs.
- You want more than text chat, especially image and video generation or file-based work.
- You will use enough of the service to get value from its credits and larger contexts.
- You want the option to start free without entering card details.

It is a poor fit if you require end-to-end encrypted conversations that only you can read, fully offline inference, anonymous web use without an account, or guaranteed immediate erasure from every backup and third-party system.

There is also a middle path. Use Aderra for ordinary research, drafts, coding support, and media generation, and keep genuinely sensitive material in a local, offline chatbot. Many privacy mistakes come from demanding that one service handle every category of thought at the same standard.

## My recommendation before you spend anything

Start with Free, not Plus. Ten daily messages are enough to learn whether you like Aderra’s answers and interface, and image or video generation can be tested within the credit allowance. Upload nothing sensitive during that trial, and pay particular attention to how it handles files and generated media.

Move to Plus when one of three things becomes routine: you repeatedly need more than ten messages a day, you need its larger context and credit allowance, or you are using visual generation often enough to justify a bundled subscription. Choose Creator or Pro only from observed usage, not from wanting extra headroom “just in case.”

If your real requirement is local-only privacy, skip Aderra entirely and choose an on-device option such as Private LLM or Cloaked. If cloud processing is acceptable but retention-free non-training promises and a broad toolset are what you want, Aderra is worth testing.

You can open the service and check the live plan details here: [👉 Try Aderra’s private-positioned AI chatbot on the free plan](https://aderra.ai/r/5DS3G7FV). Subscribe only after its storage model matches what you mean by “private.”
