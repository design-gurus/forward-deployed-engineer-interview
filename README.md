# Forward Deployed Engineer Interview

> The free, open companion to **Grokking the Forward Deployed Engineer Interview** by [DesignGurus.io](https://www.designgurus.io/course/grokking-the-forward-deployed-engineer-interview?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme), created by Arslan Ahmad.

A forward deployed engineer (FDE) is a software engineer who works inside a customer's organization and makes a product work on that customer's data, systems, and rules. The interview loop therefore measures skills that a standard software engineer loop does not: turning a vague customer need into a plan, learning an unfamiliar system quickly, and earning trust in front of a customer. This repository explains each round and each company's reported loop in a short read. For worked problems, runnable exercises, and full mock loops, see the course.

[![GitHub stars](https://img.shields.io/github/stars/design-gurus/forward-deployed-engineer-interview?style=social)](https://github.com/design-gurus/forward-deployed-engineer-interview/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/design-gurus/forward-deployed-engineer-interview)](https://github.com/design-gurus/forward-deployed-engineer-interview/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

## Start here

| Your situation | Read this first |
|---|---|
| You have a recruiter call and do not know what the loop contains | [The interview loop](rounds/interview-loop.md) |
| You are a strong coder and have never done a decomposition round | [Decomposition](rounds/decomposition.md), then the [practice problems](cheat-sheets/decomposition-practice-problems.md) |
| You are interviewing at one specific company | [Loops by company](companies/README.md) |
| You are deciding between FDE, solutions architect, and software engineer roles | [The three roles compared](cheat-sheets/fde-vs-solutions-architect-vs-software-engineer.md) |
| You have about a month | [The four-week plan](cheat-sheets/four-week-plan.md) |
| You want every course lesson in order, one step at a time | [Forward Deployed Engineer Roadmap](https://github.com/design-gurus/forward-deployed-engineer-roadmap) |

## What is in this repository

### Rounds

| Page | What it covers |
|---|---|
| [The interview loop](rounds/interview-loop.md) | The stages, the round types, and what each one measures |
| [Decomposition](rounds/decomposition.md) | The signature round: a vague customer need turned into a buildable plan in 60 minutes |
| [Discovery and scoping](rounds/discovery-and-scoping.md) | The questions for the first ten minutes and the one-page scope |
| [The learning round](rounds/learning-round.md) | Extending unfamiliar code from documentation, in stages |
| [The re-engineering round](rounds/re-engineering-round.md) | Finding and fixing defects in code you did not write |
| [Practical coding](rounds/practical-coding.md) | Messy data, APIs, SQL, and code that grows with each requirement |
| [Applied AI system design](rounds/applied-ai-system-design.md) | Rules, models, and people; retrieval, agents, evaluation, and cost |
| [The take-home project](rounds/take-home-project.md) | Scoping, building in stages, the write-up, and the live review |
| [The project deep dive](rounds/project-deep-dive.md) | Presenting one past project and defending each decision |
| [Behavioral questions for customer work](rounds/behavioral-for-customer-work.md) | Motivation, difficult customers, scope, failure, and field feedback |

### Companies

| Page | Reported shape of the loop |
|---|---|
| [Palantir](companies/palantir.md) | Three onsite rounds drawn from five types, with decomposition in nearly every onsite |
| [OpenAI](companies/openai.md) | A take-home case study, staged coding, and system design with models |
| [Anthropic](companies/anthropic.md) | A technical use-case screen and a final values panel |
| [Google](companies/google.md) | A coding round in a shared document, a "vibe coding" round, and a hiring committee |
| [Cognition](companies/cognition.md) | A product take-home, an executive pitch, and a simulated customer call |

### Cheat sheets

| Page | What it covers |
|---|---|
| [Question bank](cheat-sheets/question-bank.md) | About 50 questions grouped by round |
| [Decomposition practice problems](cheat-sheets/decomposition-practice-problems.md) | 14 problem statements, each with its first two clarifying questions |
| [FDE, solutions architect, and software engineer](cheat-sheets/fde-vs-solutions-architect-vs-software-engineer.md) | One customer request handled by three roles |
| [Four-week plan](cheat-sheets/four-week-plan.md) | 32 hours of preparation, weighted toward the rounds that decide the loop |
| [Common mistakes](cheat-sheets/common-mistakes.md) | The errors that reject strong engineers, and the correction for each |

## Loops by company

No company below publishes a fixed FDE loop. Every row is commonly reported by candidates and preparation guides, and loops change often, so confirm the format with your recruiter.

| Company | Signature stage | Coding style | AI tools in live rounds | Reported length |
|---|---|---|---|---|
| [Palantir](companies/palantir.md) | Decomposition | Practical coding, plus learning and re-engineering | Not allowed | About a month |
| [OpenAI](companies/openai.md) | Take-home case study | Staged, easy to medium | Sometimes enabled in the coding screen | Three to six weeks |
| [Anthropic](companies/anthropic.md) | Final values panel | Multi-stage, requirements grow | Not allowed unless an interviewer says otherwise | Four to six weeks |
| [Google](companies/google.md) | "Vibe coding" and agentic design | Algorithms in a shared document | One report says not allowed in coding | Six to eight weeks |
| [Cognition](companies/cognition.md) | Executive pitch and customer call | Little; a take-home inside the product | The take-home uses the company's own AI product | Not reliably reported |

## FAQ

### What is a forward deployed engineer?

A forward deployed engineer is an engineer who is sent to a customer to make a product deliver a measured result there. The work includes discovery with the customer's staff, building against the customer's data, running a pilot, and handing the system to the customer's own team. The engineer also carries field feedback to the product team, which is how customer needs become product features.

### What is asked in an FDE interview?

Most loops combine four kinds of rounds: a customer problem worked out loud (decomposition or a case), practical coding, a design round that now usually includes models, and behavioral questions about customer work. Some companies add a take-home project, a project deep dive, a learning round, or a re-engineering round. The [interview loop](rounds/interview-loop.md) page maps each round to the job task it tests.

### What is a decomposition interview?

A decomposition interview is a round of about 60 minutes in which the interviewer plays a customer with a vague need, and the candidate turns it into a plan that could be built in weeks. It is graded on the questions asked, the named user, the data reasoning, and the first version, and far less on architecture. See [Decomposition](rounds/decomposition.md).

### Is forward deployed engineer a software engineering role?

Yes. FDEs write production code, and every reported loop includes at least one coding stage. The difference is where the work happens and what is graded: the code serves one customer's decision, and the loop gives more weight to scoping and communication than a standard software engineer loop does.

### How is an FDE different from a solutions architect?

A solutions architect usually designs and advises before and during a sale, and the customer or a partner builds the system. An FDE builds the system and stays until it works in production. The [comparison page](cheat-sheets/fde-vs-solutions-architect-vs-software-engineer.md) shows one request handled by all three roles, and the sibling repository [solutions-architect-interview](https://github.com/design-gurus/solutions-architect-interview) covers that loop.

### How long does it take to prepare?

About 8 hours a week for four weeks, or 32 hours, is enough for an engineer who already codes comfortably. More than a third of that time should go to decomposition, because it appears in nearly every loop in some form. The [four-week plan](cheat-sheets/four-week-plan.md) gives the split.

## Course lessons to start with

- [What a Forward Deployed Engineer Does](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/what-a-forward-deployed-engineer-does?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the work of the role and why companies hire for it, in Grokking the Forward Deployed Engineer Interview
- [How FDE Interview Loops Test the Job](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/how-fde-interview-loops-test-the-job?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): how each round maps to a part of the work, in Grokking the Forward Deployed Engineer Interview
- [Questions for the First Ten Minutes](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/questions-for-the-first-ten-minutes?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the discovery questions that open a customer case, in Grokking the Forward Deployed Engineer Interview
- [What Decomposition Means](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/what-decomposition-means?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): how to break a vague customer problem into parts, in Grokking the Forward Deployed Engineer Interview
- [Reading an Unfamiliar Codebase](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/reading-an-unfamiliar-codebase?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the reading order for the learning round, in Grokking the Forward Deployed Engineer Interview
- [A Method for Debugging Unfamiliar Code](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/a-method-for-debugging-unfamiliar-code?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the steps for the re-engineering round, in Grokking the Forward Deployed Engineer Interview
- [Choosing Between Rules, Models, and People](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/choosing-between-rules-models-and-people?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the first decision in an applied AI design, in Grokking the Forward Deployed Engineer Interview
- [Scoping a Take-Home Project](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/scoping-a-take-home-project?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): how to decide what to build in the time allowed, in Grokking the Forward Deployed Engineer Interview
- [Difficult Customers and Stakeholders](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/difficult-customers-and-stakeholders?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): behavioral answers about hard customer relationships, in Grokking the Forward Deployed Engineer Interview
- [The Two Reported Loop Shapes](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/the-two-reported-loop-shapes?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the two forms the Anthropic loop is reported to take, in Grokking the Anthropic Forward Deployed Engineer Interview

## Free reading on DesignGurus.io

- Free answer: [What is the forward deployed engineer interview process like, round by round?](https://www.designgurus.io/answers/detail/what-is-the-forward-deployed-engineer-interview-process-like-round-by-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the whole loop in one page.
- Free answer: [Forward deployed engineer vs. solutions architect vs. software engineer](https://www.designgurus.io/answers/detail/forward-deployed-engineer-vs-solutions-architect-vs-software-engineer-what-is-the-difference?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): how the three roles and their interviews differ.
- Free answer: [What is the Palantir decomposition interview?](https://www.designgurus.io/answers/detail/what-is-the-palantir-decomposition-interview-how-the-fde-round-works?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): how the best-known FDE round works.
- Free answer: [What is the Anthropic forward deployed engineer interview like, round by round?](https://www.designgurus.io/answers/detail/what-is-the-anthropic-forward-deployed-engineer-interview-like-round-by-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the Anthropic loop.
- Free answer: [What is the OpenAI forward deployed engineer interview like, round by round?](https://www.designgurus.io/answers/detail/what-is-the-openai-forward-deployed-engineer-interview-like-round-by-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the OpenAI loop.
- Free answer: [What is the Google FDE vibe coding round?](https://www.designgurus.io/answers/detail/what-is-the-google-fde-vibe-coding-round-how-it-works-and-how-to-prepare?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): how the round works and how to prepare.
- Free article: [AI system design interview: the complete guide](https://www.designgurus.io/blog/ai-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): preparation for the applied AI design round.
- Free article: [System design for RAG](https://www.designgurus.io/blog/system-design-for-rag?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): vector databases, chunking, and re-ranking for retrieval.

## Go deeper

This repository is an index. The courses hold the worked material.

- [Grokking the Forward Deployed Engineer Interview](https://www.designgurus.io/course/grokking-the-forward-deployed-engineer-interview?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the vendor-neutral course. It has a decomposition pattern bank with twelve worked problems, runnable learning-round and re-engineering exercises, and three written mock loops with rubrics.
- [Grokking the Anthropic Forward Deployed Engineer Interview](https://www.designgurus.io/course/grokking-the-anthropic-forward-deployed-engineer-interview?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the Claude-specific companion, with runnable staged coding exercises and the values round.
- [Grokking the Google Forward Deployed Engineer Interview](https://www.designgurus.io/course/grokking-the-google-forward-deployed-engineer-interview?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-interview&utm_content=readme): the Google-specific companion, covering the teams, the coding round, the "vibe coding" round, and the hiring committee.

Related free repositories: [forward-deployed-engineer-roadmap](https://github.com/design-gurus/forward-deployed-engineer-roadmap), [grokking-ai-system-design](https://github.com/design-gurus/grokking-ai-system-design), [solutions-architect-interview](https://github.com/design-gurus/solutions-architect-interview), and [staff-engineer-interview](https://github.com/design-gurus/staff-engineer-interview).

For the system design round, see [Grokking System Design](https://github.com/design-gurus/grokking-system-design), the free companion guide with 30 patterns, 59 question walkthroughs, and 35 cheat sheets.

## More free guides

Every guide below is free, follows the same short-page format, and comes from DesignGurus.io.

- **Core guides:** [Grokking System Design](https://github.com/design-gurus/grokking-system-design), [Grokking Coding Interview](https://github.com/design-gurus/grokking-coding-interview), [Grokking AI System Design](https://github.com/design-gurus/grokking-ai-system-design), [Design Patterns](https://github.com/design-gurus/design-patterns), [Best System Design Resources](https://github.com/design-gurus/best-system-design-resources), [Best System Design Courses](https://github.com/design-gurus/best-system-design-courses)
- **By interview round:** [System Design Numbers](https://github.com/design-gurus/system-design-numbers), [API Design Interview](https://github.com/design-gurus/api-design-interview), [Frontend System Design Interview](https://github.com/design-gurus/frontend-system-design-interview), [Mobile System Design Interview](https://github.com/design-gurus/mobile-system-design-interview), [Microservices Interview Questions](https://github.com/design-gurus/microservices-interview-questions), [Concurrency Interview](https://github.com/design-gurus/concurrency-interview)
- **By role:** [DevOps and SRE Interview](https://github.com/design-gurus/devops-sre-interview), [Data Engineering Interview](https://github.com/design-gurus/data-engineering-interview), [Forward Deployed Engineer Roadmap](https://github.com/design-gurus/forward-deployed-engineer-roadmap), [Solutions Architect Interview](https://github.com/design-gurus/solutions-architect-interview)
- **Seniority and behavioral:** [Staff Engineer Interview](https://github.com/design-gurus/staff-engineer-interview), [Engineering Manager Interview](https://github.com/design-gurus/engineering-manager-interview), [Amazon Leadership Principles](https://github.com/design-gurus/amazon-leadership-principles), [Software Engineer Levels](https://github.com/design-gurus/software-engineer-levels)
- **By company:** [Google Interview Guide](https://github.com/design-gurus/google-interview-guide), [Meta Interview Guide](https://github.com/design-gurus/meta-interview-guide), [Amazon Interview Guide](https://github.com/design-gurus/amazon-interview-guide), [Microsoft Interview Guide](https://github.com/design-gurus/microsoft-interview-guide), [Apple Interview Guide](https://github.com/design-gurus/apple-interview-guide), [Netflix Interview Guide](https://github.com/design-gurus/netflix-interview-guide), [OpenAI Interview Guide](https://github.com/design-gurus/openai-interview-guide), [Anthropic Interview Guide](https://github.com/design-gurus/anthropic-interview-guide)

## Contributing

Corrections and reports of how a round was run are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first. This guide is independent and is not affiliated with any company it names.

## License

The content is licensed under [CC BY 4.0](LICENSE). See [NOTICE.md](NOTICE.md) for what the license covers and how to attribute.
