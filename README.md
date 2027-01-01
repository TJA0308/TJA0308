<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Tejasv Agarwal. I build things, then try to break them." width="600">
</picture>
</div>

Hi, I'm Tejasv. I study computer science, starting at Georgia Tech in Spring 2027 after Penn State, and graduate in May 2028. **I'm looking for Summer 2027 internships.** Find me on [LinkedIn](https://www.linkedin.com/in/tejasv-a-5601b9287).

I like building things that help the people around me, and then checking whether they really do.

## AlphaNexus

**Does a trading rule survive data it has never seen?** A backtesting workbench that compares simple rules with buy-and-hold and shows every assumption behind the result.

[Live dashboard](https://alpha-nexus-ashy.vercel.app/) | [Code](https://github.com/TJA0308/AlphaNexus) | Python, FastAPI, Next.js, PostgreSQL

<details>
<summary><b>Guess first:</b> the best settings had a mean Sharpe ratio of 1.34 in training. What did they get on unseen data?</summary>
<br>

**0.14.** That is four short windows, so it is weak evidence, and the dashboard says so.

</details>

<a href="https://alpha-nexus-ashy.vercel.app/">
  <img src="https://raw.githubusercontent.com/TJA0308/AlphaNexus/HEAD/docs/demo.gif" alt="The dashboard running a backtest, its trade ledger and a walk-forward run" width="800">
</a>

## JobFit AI

**Which job requirements does a resume actually show?** It matches each requirement to an exact passage in the resume, and says so when it finds none. The passages are retrieved, not written by a model.

[Live app](https://jobfit-ai-u9cgsvbwqbduxbhfpbsbls.streamlit.app/) | [Code](https://github.com/TJA0308/jobfit-ai) | Python, Streamlit, FastAPI, TypeScript

<a href="https://jobfit-ai-u9cgsvbwqbduxbhfpbsbls.streamlit.app/">
  <img src="https://raw.githubusercontent.com/TJA0308/jobfit-ai/HEAD/docs/assets/app-evidence.jpg" alt="The app matching a job requirement to an exact sentence in a fictional resume" width="680">
</a>

## Bull vs. Bear

**Can you trust an AI judge?** Two AI agents argue a stock from its SEC 10-K filing. Plain code checks every quote: 190 of 192 were real.

[Live site](https://tja0308.github.io/Bull-vs-Bear/) | [Code](https://github.com/TJA0308/Bull-vs-Bear) | Python, Claude API, SEC EDGAR

<a href="https://tja0308.github.io/Bull-vs-Bear/">
  <img src="https://raw.githubusercontent.com/TJA0308/Bull-vs-Bear/HEAD/docs/demo.gif" alt="A debate replay where each quote is looked up in the filing and marked verified" width="800">
</a>

<details>
<summary><b>Guess first:</b> I swapped the model judging the same 32 debates. How far did the bear's share of wins move?</summary>
<br>

**From 65% to 29%.** One debate per company is noisy, so read it as one draw. [Full findings](https://github.com/TJA0308/Bull-vs-Bear/blob/HEAD/docs/FINDINGS.md)

</details>

## AgentGuard

**Who says no to an AI agent?** A proxy that allows, denies or holds each tool call, using rules that live outside the model.

[Code](https://github.com/TJA0308/AgentGuard) | [Case study](https://github.com/TJA0308/AgentGuard/blob/HEAD/docs/CASE-STUDY.md) | Python, MCP, Docker

<img src="https://raw.githubusercontent.com/TJA0308/AgentGuard/HEAD/docs/demo.svg" alt="AgentGuard output: a file read is allowed, reading .env is blocked and a write is held for a person" width="800">

On 27 held-out calls, an early version blocked **88% of unsafe calls**, but also 73% of safe ones. It is an early project, so don't rely on it for security.

## Calibrado

**Can a simple model beat the betting market?** No. I tested it on 759 Premier League and La Liga matches from 2025/26.

| Forecaster | Log loss (lower is better) |
| :--- | ---: |
| Betting market | **0.989** |
| My model | 1.015 |
| Home, draw and away averages | 1.066 |

<details>
<summary><b>See the calibration chart</b></summary>
<br>

<img src="https://raw.githubusercontent.com/TJA0308/Calibrado/HEAD/figures/calibration_2526.png" alt="Calibration chart for the 2025/26 season" width="800">

</details>

[Live predictions](https://tja0308.github.io/Calibrado/) | [Code](https://github.com/TJA0308/Calibrado) | Python, logistic regression, Elo ratings

## Sky Hop

A ten-level platformer with all art and sound generated in code. There's a bot if you would rather watch.

<a href="https://tja0308.github.io/Sky-Hop/">
  <img src="https://raw.githubusercontent.com/TJA0308/Sky-Hop/HEAD/docs/media/sky-hop-hero.gif" alt="Sky Hop gameplay. Select to play in your browser." width="800">
</a>

[Play in your browser](https://tja0308.github.io/Sky-Hop/) | [Code](https://github.com/TJA0308/Sky-Hop)
