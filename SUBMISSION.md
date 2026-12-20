# Week 7 Coding Challenge · Submission

Barbara · AI Development Residency (Premium)

## Links

- GitHub repository: https://github.com/barbsduch/ai-development-residency-week-7-career-coaching-chatbot
- Hosted Vercel app: https://career-coaching-chatbot-six.vercel.app

## Documents

- PRD (Notion): Week 7 · Career Coaching Chatbot (O*NET), https://app.notion.com/p/43a2851d587281198453cc59f684e5de
- Database diagram from Supabase: [docs/supabase-schema.svg](docs/supabase-schema.svg) (all 50 tables and 63 links, read from the live Supabase database) (also [docs/database-diagram.md](docs/database-diagram.md), key links only)
- Dataset files (the agent's brain): [dataset/](dataset/README.md)
- AI evals: [evals/](evals/cases.json)
- AI eval results (9 of 10 on the live site, then the failing one fixed): [evals/results.md](evals/results.md)
- Build log, step by step: [docs/build-log.md](docs/build-log.md)
- Technical decisions (ADRs): [docs/adr/](docs/adr/)

## What I Did

**1. Moved the project to the Week 7 brief**
- The newer brief made the chatbot the Week 7 challenge and added requirements: pay and job outlook, cited careers, coach-style questions, visible progress, a dataset folder and AI evals.
- I renamed the repo to the Week 7 name (GitHub keeps a redirect, so old links still work) and updated the PRD and Kanban ticket in Notion to match.

**2. Chose and combined the data**
- O*NET 31.1 covers duties, skills, knowledge, education and interests, but has no pay or outlook.
- I added two BLS tables: OEWS wages (May 2025) and Employment Projections (2025–35). BLS blocks download scripts, so I downloaded the spreadsheets in the browser and a script converted them to clean CSV.
- The sources join on the first 7 characters of the occupation code. 956 of 1,016 careers have pay data and 962 have outlook data.

**3. Built the database in Supabase**
- A script read all 47 O*NET CSV files, inferred each column's type and generated the schema, with foreign keys to the four reference tables.
- Row-level security makes every table read-only, so the app can safely use the publishable key.
- An importer bulk-loaded 1,121,763 rows with Postgres COPY in about 2 minutes and checked each table's row count against its source file. The database uses 255 MB of the free plan's 500 MB.
- A career_search table combines each career's titles, description, tasks, pay, growth and interest scores. Two Postgres functions use it: search_careers (full-text search) and filter_careers (interests, preparation level, minimum pay and growth).

**4. Drew the full database diagram**
- Supabase's Schema Visualizer only exports what fits on screen, which was about 6 of the 50 tables.
- A script reads the table, column, key and link definitions straight from the live database and draws one SVG: 50 tables, every column and 63 links.

**5. Made Pip answer only from our data (closed RAG)**
- Pip uses tool calling, so the model can't answer from memory. It calls one of four tools (search, career details, related careers, filter), and the server queries Supabase and returns the results.
- Free text works: "I like working with animals" matches job descriptions and tasks, so a user doesn't need to know a job title.
- The system prompt sets the rules: cite every career with its O*NET code, name the source (O*NET or BLS), ask a clarifying question when a request is vague, and say "I don't have that in my O*NET data" when nothing fits.
- A server-side guard checks every code in an answer against the tool results. An unverified code triggers one rewrite, and if it's still there it's replaced with "code not checked".
- The server streams each step (for example "Searching O*NET for nurse") so the user can follow the progress.

**6. Put Pip online**
- I created the Vercel project from the GitHub repo. It failed at first because Vercel's GitHub app could only see my Week 3 repo, so I gave it access to the new one.
- Vercel holds four environment variables: the Supabase URL, the publishable key, the OpenRouter key and the model list. The database password stays on my machine, because only the import needs it.
- All AI calls run in a server-only layer, so the OpenRouter key never reaches the browser. Every merge to main redeploys the site.

**7. Redesigned the experience**
- I did the redesign on its own branch (feat/design) and merged it into main through a pull request.
- Four guided starters ("What suits me?", "How do I start?", "What pays well?", "What's next?") each ask one question, offer three examples and turn the answer into a full prompt. Each also has an "I'm not sure" option that asks Pip to guide the person one question at a time.
- Dictation uses the browser's Web Speech API with on-device English recognition. The text lands in the input box, so it can be edited before sending.
- Light and dark themes follow the device setting, and the browser remembers the person's choice. Chats are never saved.

**8. Switched to free AI models**
- The paid model (gpt-oss-120b) cost about $0.07 in total before the credit ran out, and its free version had been withdrawn.
- Pip now uses four free OpenRouter models in fallback order. OpenRouter accepts up to three models per request, so the server sends the first three and tries the fourth only if they all fail.
- Free models allow 20 requests a minute and 50 a day, and one question uses 2 to 7 requests. The first overnight test run hit the per-minute limit after two questions, so I added a pause setting to the test script and re-ran the rest 65 seconds apart.

**9. Fixed the failed test**
- 9 of 10 tests passed on the live site. The filters test failed: Pip listed several jobs but gave an official code for only one.
- A database check showed why: "creative, little preparation, $50,000+" mostly returns building trades, so Pip described them loosely.
- I added two rules: every career gets its code, and if fewer than three careers really fit, Pip relaxes one filter and says which one. The test then passed on my local build.

## What I Learned

- **One question can use several requests.** Pip asks the model what to look up, runs the tools, then asks the model to write the answer. Each call counts toward the rate limit.
- **An occupation code makes every answer checkable.** I can open the original O*NET record and compare the pay and duties with what Pip said.
- **The design choice I'm proudest of is "I'm not sure".** Someone who feels stuck can still take a step without naming a career.

### What I'd do differently next time

- **Before building:** test three real questions (skills, pay, prospects) against the raw files, to check the data can answer them.
- **Before testing:** count the requests one question uses, and set the pauses before running all ten.
- **After a fix:** re-run the test on the live site and record it separately from the local result.
