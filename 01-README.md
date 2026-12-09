# ₹ealize Finance

> a money planner + tiny money school, made for people who get anxious when the salary hits and vanishes by the 15th.

No sign-up. No backend. No jargon. Just open `index.html` and start.

<img width="1400" height="875" alt="01-planner-sample" src="https://github.com/user-attachments/assets/d3ff92ef-e1a3-4583-8f11-01c539027cc5" />

---

## the story

I kept hearing the same thing from friends: *"I don't know where my money goes."*
Notebooks felt like homework. Budget apps felt like they were made for people who already understand money. And finance reels never connected to anyone's actual numbers.

So I designed something that does the boring part for you, tells you how you're doing in plain words, and teaches you the rest, one small card at a time.

I'm a designer, not a developer. I designed every screen, wrote every label, and **vibe coded** the whole thing with Claude. I decided how it should look and feel, Claude helped me turn it into code.

---

## what's inside this repo

| file | what it is |
|---|---|
| `index.html` | the whole app. Design, styles and code, all in one file |
| `` | the screenshots you see on this page |
| `README.md` | this page |
| `process` | notes from my design process |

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
<img width="780" height="1688" alt="12-mobile" src="https://github.com/user-attachments/assets/447c96bd-7c22-4696-b7b2-c8108e6ec1f4" />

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
