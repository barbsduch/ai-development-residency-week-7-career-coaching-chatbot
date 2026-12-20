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

1. **Checked the brief.** When the challenge changed from Week 4 to Week 7, I updated the plan in Notion. We renamed the project on GitHub [where we keep the code and its history].
2. **Chose the job data.** O*NET [Occupational Information Network] covered job duties and skills. The files lacked pay figures, so I added BLS [US Bureau of Labor Statistics] data on earnings and expected job growth.
3. **Set up the database.** I created a Supabase project [a place to store and search the job data]. We loaded over a million rows and checked each table’s row count against the original file.
4. **Checked the diagram.** The Supabase export only showed the tables on screen. We drew a full map so I could see how all 50 tables connected through 63 links.
5. **Set up how Pip answers.** We made Pip search our job data before replying. For example, “I like working with animals” can match job descriptions even if I don’t know a job title.
6. **Put Pip online.** I connected GitHub to Vercel [the service that runs the website]. I entered the keys [access codes for the services] in private settings so they stayed out of the shared code.
7. **Made it easier to start.** I used a branch [a separate working copy] to redesign Pip. I added guided questions, an “I’m not sure” option, dictation [speech turned into text] and light and dark themes.
8. **Retested on free models.** When the paid credit ran out, we switched to free AI models. We hit the limit of 20 requests a minute after two questions, so we spaced the remaining tests 65 seconds apart.
9. **Fixed the failed test.** Nine of ten tests passed on the live site. Pip listed several jobs but gave only one official job code. We required a code for each job. If fewer than three jobs matched, Pip also had to explain which search rule it relaxed. The test then passed on my computer.

## What I Learned

- **One question can use several requests.** Pip may need to ask the model what to look up, then ask it to explain the results. Each call counts towards the limit.
- **I can check an answer myself.** A job code lets me find the original record. I still need to compare the pay and duties with what Pip said.
- **The design choice I’m proudest of is “I’m not sure”.** Someone who feels stuck can still take the next step without having to name a career.

### What I’d do differently next time

- **Before building:** I’d try three real questions about skills, pay and job prospects. I’d check that the files contain the answers.
- **Before testing:** I’d count the requests for one question and set the pauses before running all ten.
- **After a fix:** I’d repeat the test on the live site and record the result separately from the one on my computer.
