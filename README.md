# ₹ealize Finance

> a money planner + tiny money school, made for people who get anxious when the salary hits and vanishes by the 15th.

No sign-up. No backend. No jargon. Just open `index.html` and start.

<img width="1400" height="875" alt="01-planner-sample" src="https://github.com/user-attachments/assets/d3ff92ef-e1a3-4583-8f11-01c539027cc5" />

---

## The story

I kept hearing the same thing from friends: *"I don't know where my money goes."*
Notebooks felt like homework. Budget apps felt like they were made for people who already understand money. And finance reels never connected to anyone's actual numbers.

So I designed something that does the boring part for you, tells you how you're doing in plain words, and teaches you the rest, one small card at a time.

I'm a designer, not a developer. I designed every screen, wrote every label, and **vibe coded** the whole thing with Claude. I decided how it should look and feel, Claude helped me turn it into code.

---

## what's inside this repo

| file | what it is |
|---|---|
| `index.html` | the whole app. Design, styles and code, all in one file |
| `README.md` | this page |

That's it. No folders of dependencies, nothing to install.

---

## how it works, step by step

### 1. Open it and look around
The app opens with a sample budget (₹60,000 a month) so you can see how everything fits together before you add your own numbers. Everything is on one screen: your income, where it goes, how healthy it is, your goal and a tip.

<img width="1400" height="875" alt="01-planner-sample" src="https://github.com/user-attachments/assets/6e19cce7-2d8c-4594-9090-43107cff9919" />
### 2. Start fresh
Hit **Reset all** and you get a clean slate. Every card says "Nothing here yet" instead of showing scary zeros.

<img width="1400" height="875" alt="02-planner-reset" src="https://github.com/user-attachments/assets/dcd265a9-30c0-4abc-aaa5-e4eff3746011" />

### 3. Type your income
Add what you take home each month. **Auto-fill** instantly splits it using the 50/30/20 rule: 50% Needs, 30% Wants, 20% for Emergency, Debt and Savings. It's a starting point, not a rule. Change any limit and auto-fill steps aside.

<img width="1400" height="875" alt="03-income-autofill" src="https://github.com/user-attachments/assets/3d5e159e-19ed-49c6-85a2-11f62606690a" />

### 4. Upload your bank statement
Click **Upload statement** and choose a `.csv` file from your bank. ₹ealize finds the description and amount columns, cleans up the messy bank text (so `UPI-SWIGGY-ORDER-4029...` becomes "Swiggy order"), and shows a review table. Tick what you want, choose a category for each row, then click **Add selected**. Nothing is added until you say so.

<img width="1400" height="875" alt="04-review-statement" src="https://github.com/user-attachments/assets/2bf6f204-04ba-480b-b171-06e1b0313fcf" />

### 5. Set a savings goal
Name it, set a target and say how much you've saved. ₹ealize tells you how many months are left and the month you'll get there at your current savings.

<img width="1400" height="875" alt="05-goal-edit" src="https://github.com/user-attachments/assets/294dd076-0c51-4fd7-8d86-c742224c6c13" />

### 6. See how you're doing
Your categories show plain-language status ("₹10,430 under limit"), the health score updates, and the tip card gives one specific next step.

<img width="1400" height="875" alt="06-planner-with-data" src="https://github.com/user-attachments/assets/05a17f4f-d2d1-4557-acc4-73fd817226e1" />

### 7. Understand your score
The **Financial health** score is out of 100 and comes from four checks: Needs within 50%, Debt under 20% of income, Emergency fund and Savings rate. Click **How is this calculated?** to see exactly how.

<img width="1400" height="875" alt="07-health-explained" src="https://github.com/user-attachments/assets/d5d40a51-3496-43a2-9c8c-b48e850a7691" />

### 8. Learn something
The **Learn** tab is a small money school. Short guides on basics, safety nets, debt, investing, government schemes, protection and business, plus a 12-month roadmap and a comparison table.

<img width="1400" height="875" alt="08-learn-home" src="https://github.com/user-attachments/assets/82936381-bbe4-4df8-826b-a55b07305e83" />

### 9. Do the maths in a guide
Guides end with something you can act on. The safety-net guide has a calculator (monthly basics × 3 or 6 months). It's pre-filled from your own plan, and **Add as goal** sends the target straight back to the planner.

<img width="1400" height="875" alt="09-guide-calculator" src="https://github.com/user-attachments/assets/40ae7b2d-15d2-4f5a-a1da-e88e53225efa" />
### 10. Export a PDF
**Preview & export** shows a clean one-page summary of your month. Download it as a PDF to keep or share.

<img width="1400" height="875" alt="10-preview-export" src="https://github.com/user-attachments/assets/cc516ae8-7bc5-492d-9f1f-24b8af8d6a08" />

### Little extras
- A floating **calculator** is always one tap away
- **Month picker** to move between months. A new month copies the last one so you're never starting from scratch
- **"All changes saved"** reminder, because everything saves automatically

<img width="1400" height="875" alt="11-floating-calculator" src="https://github.com/user-attachments/assets/15c3d37e-829d-45c2-96fc-8dff7845329d" />

It works on a phone too, with the layout stacking into one column.

<img width="320" height="500" alt="12-mobile" src="https://github.com/user-attachments/assets/447c96bd-7c22-4696-b7b2-c8108e6ec1f4" />

---

## the design process

> four rounds, and each one started with me being honest about what was wrong with the last.

### the short version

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

### 1. the problem

#### what I noticed
Friends and people around me kept bringing up the same worry: money. Salaries disappeared by mid-month, savings never happened, and investing felt confusing or "not for me".

#### the problem, in one line
> Young earners don't know where their money goes or whether they're doing okay, and the advice they find is generic, full of jargon, and disconnected from their real numbers.

#### why the options I found fell short
| option | the gap |
|---|---|
| Notebooks and spreadsheets | Manual and tedious, with no benchmark for "good" |
| Budgeting apps | Assume you know finance, and often need you to link accounts online |
| YouTube and Instagram finance content | Generic. It sits apart from your own budget, so nothing gets acted on |

---

### 2. talking to people

I had informal conversations with people around me about how they manage money, what worries them and what they've tried.

- Almost everyone was **worried about their finances**, but few had a system
- Some people **suggested what a solution might look like**, and those conversations sparked the idea

**What I took from it:**
- **Desktop and offline.** Money data feels personal, and people wanted it kept on their own device
- **Simple to start.** No sign-up and no complicated setup
- **Show what "okay" looks like.** A number means nothing without context

---

### 3. round 1: the manual planner

**My bet:** if people can see their income split across categories, they'll spend more mindfully.

**What I built:** an income input, four categories (Needs, Wants, Emergency, Debt) with items you can edit, projected savings, a simple health score and a savings goal.

**My own critique:**
> "It works, but this is something you could do in a notebook."

Typing every expense by hand is exactly the habit people give up on. The product worked, but it wasn't saving anyone any effort, so it wasn't solving the real problem.

**Decision:** change how the data gets in.

---

### 4. round 2: upload a statement

**My bet:** if the budget fills itself from a bank statement, people will keep using it.

**What changed**
- **Upload statement** became the main action, right in the header
- Uploaded transactions open in a **review table**. The messy bank text is cleaned up, you tick the rows you want, pick a category for each, and they flow into the budget
- **Manual entry stayed** as a smaller option for cash spends or things the statement misses

**Why I designed it this way**
- *Review before anything is added.* Automatic sorting can be wrong, so you stay in control of what goes into your budget
- *Change the priority, don't delete the feature.* Manual entry still helps some people. It just stopped being the default

**What I learned:** a feature can work and still not be worth using. Judge a product by the effort it saves, not by whether it functions.

---

### 5. round 3: something you can explore

**My critique of round 2:** the budget now filled easily, but it still did one job. You saw numbers, and nothing invited you to understand or act on them.

**My goal:** keep it simple for people who want the basics, with depth one click away for the curious.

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

**My principle:** keep the basics simple and put the depth one click away.

---

### 6. round 4: money school

#### the insight
Throughout this project I kept noticing that **many women I know have never been taught about personal finance or investing.** It's often handled by someone else in the family. A budget tool alone can't close that gap. People also need to understand *why*, and *what to do next*.

#### my goal
> Turn learning into doing: every guide should end with something you can apply to your own plan.

#### what I designed
- **A money school home** with 12 short guides across 7 topics: Basics, Safety net, Debt, Investing, Govt schemes, Protection and Business
- **A "first 12 months with money" roadmap** in three phases (know where you stand, build your cushion, start growing) that marks where you are based on your own budget
- **Topics chosen for real situations:** opening an account in your own name, Sukanya Samriddhi for a daughter, MUDRA and Stand-Up India loans for women starting a business, and insurance to protect what you've built
- **Interactive guides.** The safety-net guide has a calculator, and an **Add as goal** button that sends the target straight into your planner
- **A "compare options" table** covering savings account, liquid funds, PPF, Sukanya Samriddhi, index funds and gold
- **Connected both ways:** planner tips open the related guide, and guides send actions back to the planner

#### designing responsibly
- A clear **"for education, not financial advice"** note
- A reminder that **government rates change every quarter**, so check the latest one

---

### 7. decisions and trade-offs

| decision | the trade-off | why I chose it |
|---|---|---|
| Offline, data stays on the device | No sync across devices | Privacy and trust came up as the top concern |
| 50/30/20 as an editable default | Doesn't fit every situation | Beginners need a starting point, and experienced users can override it |
| Emergency and Debt as their own categories | More categories to understand | They're the two habits that most affect financial health |
| One savings goal at a time | Less flexible | Keeps focus, and the app asks before replacing a goal |
| Short guides (2-5 minutes) | Less depth | Easier to finish, and each one ends in an action |
| Review before importing statement data | One extra step | You stay in control, so the data is accurate |

---

### 8. what I'd tell another designer

- **Start with people, not features.** The idea came from listening
- **Critique your own work honestly.** "This could be a notebook" was the most useful feedback I got, and it came from me
- **Change priority instead of deleting.** Manual entry survived, just not as the main way in
- **Keep it simple, with depth for those who want it**
- **Design for who's left out.** Money school exists because the people who most need financial knowledge are often the least likely to be taught

---

## tech stack

For the developers. It's intentionally simple.

| what | how |
|---|---|
| **Structure** | Plain HTML, one file (`index.html`) |
| **Styling** | Plain CSS with custom properties (variables) for colours and spacing, no framework |
| **Logic** | Vanilla JavaScript, no framework and no build step |
| **Storage** | Browser `localStorage`. Data never leaves the device |
| **Statement import** | `FileReader` API parses a `.csv` in the browser. Column detection looks for description / particulars / narration and amount / debit / withdrawal headers |
| **PDF export** | [html2canvas](https://html2canvas.hertzen.com/) 1.4.1 + [jsPDF](https://github.com/parallax/jsPDF) 2.5.1, loaded from cdnjs |
| **Font** | [Poppins](https://fonts.google.com/specimen/Poppins) from Google Fonts |
| **Icons & logo** | Inline SVG |
| **Hosting** | Static file. Works from your desktop, GitHub Pages or any static host |
| **Dependencies to install** | None |

### how the code is organised
Everything lives in `index.html`, in this order: styles, markup, then one script block.

- **State.** One `store` object holds every month's budget (income and items per category), the savings goal, the emergency fund and the current month. It is saved to `localStorage` after every change, and a sample budget loads the first time you open the app
- **Categories.** Needs, Wants, Emergency and Debt are defined once and drive the cards, colours, limits and export
- **Health score.** Four weighted checks with partial credit, calculated in one function so the "how is this calculated" panel always matches the score
- **Money school.** The guides are a plain array of objects, so adding a guide means adding one object (id, topic, read time, title, summary, sections and a closing callout)
- **Rendering.** Small functions rebuild each card from the store, so the UI always matches the data

### run it locally
No install. Download the repo and double-click `index.html`.
(PDF export and the Poppins font need an internet connection.)

---

## how it looks and feels

- **Font:** Poppins. Round and friendly so money feels less scary
- **Colours:** one calm blue, plus a fixed colour for each category (Needs blue, Wants purple, Emergency amber, Debt red, Savings green) so you learn them without trying
- **Layout:** three-column dashboard on desktop that stacks into one column on mobile
- **Tone:** plain words, no jargon. "₹8,000 under limit", not "variance"

---

## privacy

There's no account, no server and no tracking. Your numbers live only in your own browser. Clearing your browser data or pressing **Reset all** removes them.

*₹ealize is for learning, not financial advice. Government rates change, so always check the latest one.*

---

## made with

- Figma for the design
- HTML, CSS and JavaScript, vibe coded with [Claude](https://claude.ai)

---

## what's next

- [ ] test it with the friends who inspired it
- [ ] work with more bank statement formats
- [ ] more interactive guides
- [ ] more than one savings goal

---

made by **Kokil Tamta**, product designer in Uttarakhand 🏔️
[portfolio](https://kokiltamta.in) · [linkedin](https://linkedin.com/in/kokil-tamta)
