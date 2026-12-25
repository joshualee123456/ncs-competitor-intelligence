<img src="images/cover.png" alt="Competitor intelligence dashboard. Ten company newsrooms in, the three stories that matter this week out." width="100%">

# Competitor intelligence dashboard

A tool that reads ten company newsrooms, works out which stories matter to NCS, and explains why.

| | |
|:--|:--|
| **When** | June to September 2026 |
| **Where** | NCS Group, CEO Office, as Growth and Innovation Intern |
| **Team** | Just me |
| **Built with** | Python, Streamlit, SQLite, BeautifulSoup, a custom GPT |
| **Code** | Private, because it belongs to NCS |

> **On my resume:** "Designed and deployed an AI-powered competitor intelligence dashboard on NCS servers, automating collection of official competitor updates and using AI to summarise developments, assess NCS relevance and surface weekly Top NCS insights."

## In short

Companies announce new contracts, partnerships and products every day. Reading ten newsrooms by hand takes time, and at the end you still have to decide which stories matter.

This dashboard does the collecting, and AI does the first read. Every story gets a summary, a category, a score out of 100 and a written reason. The three highest scores each week go on one page.

## What it does

- **Collects the news.** One click checks all ten newsrooms and saves the full text of anything new.
- **Shows the whole market in one grid.** Types of news run down the side and companies run across the top. Red means high relevance, yellow medium, green low. Click a cell to read every story behind it.
- **Picks the top three each week.** The ranking updates as new results come in.
- **Explains every score.** Open any story to see the summary, the reason for its score and a link to the original.
- **Lets people disagree.** Anyone can correct a story's categories by hand.
- **Works for other teams.** The list of newsrooms lives in one small file, so another department can follow different companies. A site with an unusual layout may need its own reader.

## How it works

```mermaid
flowchart LR
    A[Ten newsrooms] --> B[Collect the<br/>full articles]
    B --> C[Remove<br/>duplicates]
    C --> D[AI reads and<br/>scores each one]
    D --> E{Does the result<br/>pass the checks?}
    E -- yes --> F[Dashboard and<br/>weekly top three]
    E -- no --> G[Rejected, with<br/>a list of errors]
```

The AI step uses a custom GPT. The dashboard prepares one file, a person runs it through the GPT, and the results come back in. That adds a manual step, but it needs no outside AI connection, and nothing on the dashboard changes until a person approves it.

## How a story gets its score

"Is this important?" is too vague a question, for people or for AI. So the AI answers six smaller ones and the points add up.

<img src="images/scoring.png" alt="A made-up article scored on six questions, with a total of 82 out of 100, rated High." width="100%">

The last question does a lot of work. Press releases are written to sound impressive, so a story with no named customer, date or figure loses points however exciting it reads.

## Decisions that shaped it

**From keywords to questions.** The first version sorted stories by keyword. That can tell you a story mentions AI, but not whether anyone should care. I replaced it with the six questions.

**Check the AI before believing it.** AI can skip a row, make up a category, or give a score of 80 and call it "Low". Before anything reaches the dashboard, the tool checks that every article came back exactly once, every category is real, every score matches its label and every score has a reason. If one row is wrong, the whole batch is rejected.

**Nine websites, nine ways in.** Most newsrooms don't list their articles in plain HTML. Some hide them behind a search service, a feed or a block of code. One company's site map gives the date a page was *edited*, not published, so old news looked new. I wrote nine separate readers to handle this, and the tenth site uses a general one.

**One broken website shouldn't stop the rest.** Websites change without warning. If one fails, the other nine still finish and the failure shows up on a status page.

## What makes it different

A news alert tells you that something happened. This tells you whether it matters to one particular company, shows its reasoning, and lets you overrule it.

## What I'd do next

- Connect the AI step directly, once there is an approved way to do it, so no file has to be moved by hand.
- Have a few people score the same stories and compare their scores with the AI's.

## Skills this shows

| Skill | Where |
|:--|:--|
| Designing AI people can check | Six-question scoring, written reasons, checks on every batch |
| Data engineering | Nine custom readers, duplicate removal, safe imports |
| Product thinking | One grid and one weekly top three, not another inbox |
| Knowing the business | Scores built around NCS's market, not general news value |

<sub>The article, scores and grid in the pictures are made up. Nothing here comes from NCS's data.</sub>

[Back to my profile](https://github.com/joshualee123456)
