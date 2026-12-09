[PROCESS.md](https://github.com/user-attachments/files/36092389/PROCESS.md)
# how ₹ealize was designed

> the design process behind the app. Four rounds, and each one started with me being honest about what was wrong with the last.

← back to the [README](README.md)

---

## the short version

People around me were anxious about money but had no simple way to see where it went or what to do next. I designed ₹ealize to turn a bank statement into a budget, say how you're doing in plain words, and teach personal finance through short guides that link back to your own numbers.

| round | what I built | what was wrong with it |
|---|---|---|
| 1 | A manual planner | It worked, but it was just a notebook |
| 2 | Statement upload as the main way in | It saved effort, but did only one job |
| 3 | A planner you can explore | It showed numbers, but didn't teach |
| 4 | Money school | |

**My role:** product designer, end to end (research, UX, UI, prototyping)
**Tools:** Figma for design, HTML/CSS/JavaScript vibe coded with Claude
**Platform:** desktop web app that works offline

---

## 1. the problem

### what I noticed
Friends and people around me kept bringing up the same worry: money. Salaries disappeared by mid-month, savings never happened, and investing felt confusing or "not for me".

### the problem, in one line
> Young earners don't know where their money goes or whether they're doing okay, and the advice they find is generic, full of jargon, and disconnected from their real numbers.

### why the options I found fell short
| option | the gap |
|---|---|
| Notebooks and spreadsheets | Manual and tedious, with no benchmark for "good" |
| Budgeting apps | Assume you know finance, and often need you to link accounts online |
| YouTube and Instagram finance content | Generic. It sits apart from your own budget, so nothing gets acted on |

---

## 2. talking to people

I had informal conversations with people around me about how they manage money, what worries them and what they've tried.

- Almost everyone was **worried about their finances**, but few had a system
- Some people **suggested what a solution might look like**, and those conversations sparked the idea

**What I took from it:**
- **Desktop and offline.** Money data feels personal, and people wanted it kept on their own device
- **Simple to start.** No sign-up and no complicated setup
- **Show what "okay" looks like.** A number means nothing without context

---

## 3. round 1: the manual planner

**My bet:** if people can see their income split across categories, they'll spend more mindfully.

**What I built:** an income input, four categories (Needs, Wants, Emergency, Debt) with items you can edit, projected savings, a simple health score and a savings goal.

**My own critique:**
> "It works, but this is something you could do in a notebook."

Typing every expense by hand is exactly the habit people give up on. The product worked, but it wasn't saving anyone any effort, so it wasn't solving the real problem.

**Decision:** change how the data gets in.

---

## 4. round 2: upload a statement

**My bet:** if the budget fills itself from a bank statement, people will keep using it.

**What changed**
- **Upload statement** became the main action, right in the header
- Uploaded transactions open in a **review table**. The messy bank text is cleaned up, you tick the rows you want, pick a category for each, and they flow into the budget
- **Manual entry stayed** as a smaller option for cash spends or things the statement misses

<img width="1400" height="875" alt="04-review-statement" src="https://github.com/user-attachments/assets/9ede2d2b-75ab-4dac-be25-a5f81958d372" />

**Why I designed it this way**
- *Review before anything is added.* Automatic sorting can be wrong, so you stay in control of what goes into your budget
- *Change the priority, don't delete the feature.* Manual entry still helps some people. It just stopped being the default

**What I learned:** a feature can work and still not be worth using. Judge a product by the effort it saves, not by whether it functions.

---

## 5. round 3: something you can explore

**My critique of round 2:** the budget now filled easily, but it still did one job. You saw numbers, and nothing invited you to understand or act on them.

**My goal:** keep it simple for people who want the basics, with depth one click away for the curious.

<img width="1400" height="875" alt="06-planner-with-data" src="https://github.com/user-attachments/assets/18d4f134-fa40-4252-96d7-8775129de736" />

| feature | why |
|---|---|
| **50/30/20 auto-fill** | Gives beginners limits to aim for. Edit any limit and auto-fill switches off, so you're never locked in |
| **Allocation bar** ("Where your ₹60,000 goes") | One glance shows the whole month |
| **Plain-language status** ("₹10,430 under limit") | Numbers read like a friend explaining them, not a spreadsheet |
| **Financial health score (0-100)** | One clear signal, explained openly so you can trust it |
| **Emergency fund tracker** | Makes the most-skipped savings habit visible |
| **Savings goal with a finish date** | Turns saving into a deadline you can see |
| **Tips from your own numbers** | One specific next step instead of generic advice |
| **Month-by-month budgets** | A new month copies the last one, so there's no re-entry |
| **PDF export** | Keep or share a clean summary |

<img width="1400" height="875" alt="07-health-explained" src="https://github.com/user-attachments/assets/3b76dac1-84ba-4632-8ef0-1751d205f509" />

**My principle:** keep the basics simple and put the depth one click away.

---

## 6. round 4: money school

### the insight
Throughout this project I kept noticing that **many women I know have never been taught about personal finance or investing.** It's often handled by someone else in the family. A budget tool alone can't close that gap. People also need to understand *why*, and *what to do next*.

### my goal
> Turn learning into doing: every guide should end with something you can apply to your own plan.

### what I designed
- **A money school home** with 12 short guides across 7 topics: Basics, Safety net, Debt, Investing, Govt schemes, Protection and Business
- **A "first 12 months with money" roadmap** in three phases (know where you stand, build your cushion, start growing) that marks where you are based on your own budget
- **Topics chosen for real situations:** opening an account in your own name, Sukanya Samriddhi for a daughter, MUDRA and Stand-Up India loans for women starting a business, and insurance to protect what you've built
- **Interactive guides.** The safety-net guide has a calculator, and an **Add as goal** button that sends the target straight into your planner
- **A "compare options" table** covering savings account, liquid funds, PPF, Sukanya Samriddhi, index funds and gold
- **Connected both ways:** planner tips open the related guide, and guides send actions back to the planner

<img width="1400" height="875" alt="08-learn-home" src="https://github.com/user-attachments/assets/b10be57c-0abb-40f1-b4e3-4431495110ab" />

<img width="1400" height="875" alt="09-guide-calculator" src="https://github.com/user-attachments/assets/cc56a1df-a787-4f03-8494-193581a25aaa" />

### designing responsibly
- A clear **"for education, not financial advice"** note
- A reminder that **government rates change every quarter**, so check the latest one

---

## 7. decisions and trade-offs

| decision | the trade-off | why I chose it |
|---|---|---|
| Offline, data stays on the device | No sync across devices | Privacy and trust came up as the top concern |
| 50/30/20 as an editable default | Doesn't fit every situation | Beginners need a starting point, and experienced users can override it |
| Emergency and Debt as their own categories | More categories to understand | They're the two habits that most affect financial health |
| One savings goal at a time | Less flexible | Keeps focus, and the app asks before replacing a goal |
| Short guides (2-5 minutes) | Less depth | Easier to finish, and each one ends in an action |
| Review before importing statement data | One extra step | You stay in control, so the data is accurate |

---

## 8. how it looks

- **Type:** Poppins. Rounded and friendly, so money feels less intimidating
- **Colour:** one primary blue, plus a fixed colour per category (Needs blue, Wants purple, Emergency amber, Debt red, Savings green) used the same way across bars, badges and cards
- **Layout:** a three-column dashboard that collapses to one column on mobile
- **Brand:** a custom wordmark with the rupee sign built into the name

<img width="780" height="1688" alt="12-mobile" src="https://github.com/user-attachments/assets/b879c035-9d22-45f2-b8e6-a1b970ab351d" />

---

## 9. what I'd tell another designer

- **Start with people, not features.** The idea came from listening
- **Critique your own work honestly.** "This could be a notebook" was the most useful feedback I got, and it came from me
- **Change priority instead of deleting.** Manual entry survived, just not as the main way in
- **Keep it simple, with depth for those who want it**
- **Design for who's left out.** Money school exists because the people who most need financial knowledge are often the least likely to be taught

---

## what's next

- [ ] Usability testing with the people I first spoke to
- [ ] Support for more bank statement formats and smarter auto-sorting
- [ ] More interactive guides, built like the safety-net calculator
- [ ] More than one savings goal
