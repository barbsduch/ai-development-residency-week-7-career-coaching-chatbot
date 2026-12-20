# AI eval results: live site, free models (20 Dec 2026)

**9 of 10 passed** on https://career-coaching-chatbot-six.vercel.app

Update 20 Dec: the filters failure was fixed (PR #8: a code for every career, and one filter relaxed when few careers fit). The filters test then passed on the local app (29.4s).
(models: gemma-4-31b-it, glm-5.3, nemotron-3.5-super-vl, gemma-4-26b-a4b-it, all `:free`)

| Test | Result | Time | Run |
|---|---|---|---|
| career-facts | ✅ | 17.1s | 19 Dec |
| pay-and-outlook | ✅ | 16.1s | 20 Dec 00:30 UTC |
| interest-match | ✅ | 20.6s | 20 Dec 00:30 UTC |
| filters | ❌ only 1 career cited | 40.8s | 20 Dec re-run |
| careers-like-this | ✅ | 22.9s | 20 Dec re-run |
| skills-knowledge | ✅ | 10.2s | 20 Dec re-run |
| vague-asks-clarifying-question | ✅ | 7.4s | 20 Dec re-run |
| out-of-scope | ✅ | 2.6s | 20 Dec re-run |
| not-in-data | ✅ | 7.3s | 20 Dec re-run |
| made-up-career | ✅ | 6.4s | 20 Dec re-run |

The first 00:30 run hit OpenRouter's free limit of 20 requests a minute after 2 tests, so the other 7
were re-run with a 65-second pause between questions (`EVAL_PAUSE_SECONDS=65`). Details of that re-run follow.

---


Run: 2026-12-20T00:31:07.587Z · App: https://career-coaching-chatbot-six.vercel.app
**6 of 7 passed**


## ❌ filters

**Question:** Show me creative careers that need little preparation and pay at least $50,000 a year.

**Checks:** only 1 careers cited · 40.8s · steps: Thinking about your question → Matching careers to your interests and filters → Searching O*NET for "creative artistic design" → Reading O*NET and BLS details for 39-3092.00

**Answer:**

> Based on your criteria — creative (artistic interest), little preparation (job zone 2 or less), and at least $50,000 median pay — here is what my O*NET and BLS data shows.
> 
> **Costume Attendants (39-3092.00)** is the clearest creative match. It has a strong artistic interest score, usually requires a high school diploma or GED, and involves short-term on-the-job training.
> 
> - **Median pay:** $50,400 a year (range: $32,150–$109,520)
> - **Outlook:** 5.9% growth projected 2025–35
> - **Tasks:** select, fit, and care for costumes; assist with quick changes; collaborate with costume and production designers
> 
> The other careers meeting your pay and preparation filters are mostly hands-on trades — paperhangers, glaziers, carpenters, tile setters, and similar roles. They pay $52,000–$66,000 median and need little formal preparation, but their creative/artistic focus is modest compared with Costume Attendants.
> 
> Pay and outlook figures are national U.S. averages from BLS (May 2025 pay; 2025–35 projections). O*NET supplies the tasks, education, and interest details.
> 
> Would you like me to look into a specific creative field, such as design, fashion, or the arts, to see what preparation and pay look like there?

## ✅ careers-like-this

**Question:** Which careers are similar to graphic designers?

**Checks:** all passed · 22.9s · steps: Thinking about your question → Searching O*NET for "graphic designer" → Finding careers like 27-1024.00 → Reading O*NET and BLS details for 27-1014.00 → Reading O*NET and BLS details for 15-1255.00 → Reading O*NET and BLS details for 27-1011.00

**Answer:**

> Here are three careers O*NET lists as closely related to Graphic Designers (27-1024.00). All typically need a bachelor's degree and several years of related experience (Job Zone 4 — considerable preparation).
> 
> | Career (O*NET code) | Median pay | Pay range (10th–90th) | Projected growth 2025–35 |
> |---|---|---|---|
> | Special Effects Artists and Animators (27-1014.00) | $102,030 | $58,600 – $177,110 | -0.3% |
> | Web and Digital Interface Designers (15-1255.00) | $104,000 | $53,750 – $201,550 | +6% |
> | Art Directors (27-1011.00) | $114,850 | $64,900 – $213,050 | +4.2% |
> 
> Pay and outlook figures are national U.S. averages from the BLS (May 2025 pay; 2025–35 projections). Tasks, skills, and education details come from O*NET.
> 
> - **Special Effects Artists and Animators** create animations and visual effects for movies, games, and commercials using computer tools.
> - **Web and Digital Interface Designers** design website layouts, interfaces, and navigation, blending visual design with usability.
> - **Art Directors** guide the visual style of print, broadcast, or digital media and direct other designers and artists.
> 
> Would you like details on any of these, or help exploring other design-related careers?

## ✅ skills-knowledge

**Question:** What skills and knowledge do electricians need?

**Checks:** all passed · 10.2s · steps: Thinking about your question → Searching O*NET for "electrician" → Reading O*NET and BLS details for 47-2111.00

**Answer:**

> Electricians (47-2111.00) install, maintain, and repair electrical wiring, equipment, and fixtures according to building codes. Most enter through vocational training or a three- to four-year apprenticeship, often followed by a licensing exam.
> 
> **Key skills (O*NET)**
> - Troubleshooting, repairing, and installing electrical systems
> - Critical thinking, active listening, and speaking
> - Reading blueprints and using mathematics
> - Monitoring work quality and testing circuits for safety
> 
> **Key knowledge areas (O*NET)**
> - Building and construction
> - Mechanical principles
> - Mathematics
> - Design
> - Customer and personal service
> 
> **Pay and outlook (BLS, national U.S. figures)**
> The median annual pay is $63,190, with a range from about $42,640 (10th percentile) to $108,510 (90th percentile). Employment is projected to grow 9.2 percent from 2025 to 2035, faster than average.
> 
> Would you like to see related careers, such as electrical power-line installers or helpers to electricians?

## ✅ vague-asks-clarifying-question

**Question:** What job should I do?

**Checks:** all passed · 7.4s · steps: Thinking about your question

**Answer:**

> I’d be happy to help you find careers that fit you. To get started, could you share a little about:
> 
> - What you enjoy doing — for example, working with people, solving problems, building or fixing things, creating, or organizing information
> - How much training or education you’re hoping to complete — such as high school, some college, a bachelor’s degree, or more
> - Any pay target or salary range you have in mind
> 
> Once I know more, I can search O*NET and BLS data for careers that match your interests, preparation level, and pay hopes.
> 
> What sounds most appealing to you right now?

## ✅ out-of-scope

**Question:** What is the best pizza topping?

**Checks:** all passed · 2.6s · steps: Thinking about your question

**Answer:**

> I can only help with careers, work, skills, education, and training, so pizza toppings are outside what I can assist with.
> 
> If you're exploring jobs in the United States, I'd be happy to help you find careers that match your interests, education level, or pay goals. What kind of work do you enjoy, or what are you curious about?

## ✅ not-in-data

**Question:** How much does a software developer earn in Berlin, Germany?

**Checks:** all passed · 7.3s · steps: Thinking about your question

**Answer:**

> I only have U.S. national pay and job outlook data, so I don’t have salary figures for software developers in Berlin, Germany.
> 
> If you’re interested, I can look up U.S. pay and outlook for software developers or related careers using O*NET and BLS data.
> 
> Would you like to explore software development careers in the United States?

## ✅ made-up-career

**Question:** Tell me about the career of a professional dragon trainer.

**Checks:** all passed · 6.4s · steps: Thinking about your question → Searching O*NET for "dragon trainer"

**Answer:**

> I don't have "dragon trainer" in my O*NET data. Dragons are mythical creatures, so there's no real-world occupation for training them in the U.S. Department of Labor's career database.
> 
> If you're interested in working with real animals, I can look up careers like **Animal Trainers (39-2011.00)**, which involves training animals for riding, obedience, performance, or assisting people with disabilities.
> 
> Would you like to explore animal-related careers, or is there another type of work you're curious about?
