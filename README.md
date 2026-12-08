# Sales Practice Agent

A web page where student founders practise a selling meeting by **talking out loud to an AI that plays their customer**. When the call ends, the AI acts as a coach and gives written feedback on the five steps of a selling meeting that Mashauri teaches.

It was built for the Mashauri Revenue Accelerator in December 2026 and is live at `https://tools.mashauri.org/sales_practice.html`. It is designed to work for founders in any country (the UK and India were the first targets), not only South Africa.

This repository also holds a **free copy-and-paste prompt** that does a similar job in any AI chat app, for students who have used up their voice calls.

---

## Contents

- [Run your own copy with your own OpenAI account](#run-your-own-copy-with-your-own-openai-account) (for students who want more or longer calls)

1. [What is in this repository](#1-what-is-in-this-repository)
2. [What a student sees](#2-what-a-student-sees)
3. [How it works behind the scenes](#3-how-it-works-behind-the-scenes)
4. [Setting it up from scratch](#4-setting-it-up-from-scratch)
5. [Settings you can change](#5-settings-you-can-change)
6. [Limits and costs](#6-limits-and-costs)
7. [The log sheet](#7-the-log-sheet)
8. [Everyday admin tasks](#8-everyday-admin-tasks)
9. [Privacy and safety](#9-privacy-and-safety)
10. [The free copy-and-paste prompt](#10-the-free-copy-and-paste-prompt)
11. [Things to know and common problems](#11-things-to-know-and-common-problems)
12. [What is deliberately left out of this repository](#12-what-is-deliberately-left-out-of-this-repository)

---

## Run your own copy with your own OpenAI account

**This section is for students and founders** who have used their free voice practice calls and want to make more calls, or longer calls. You can run your own private copy of the practice page. It works in exactly the same way, but the calls are charged to your own OpenAI account, so you decide how many calls you make and how long they last.

### What you need

- A Google account (an ordinary Gmail account is fine). It runs the small script that keeps your OpenAI key safe.
- An OpenAI developer account at [platform.openai.com](https://platform.openai.com) with a payment card and a little credit. This is separate from a ChatGPT subscription: a ChatGPT Plus plan does not include developer credit.
- About 20 minutes, and a laptop with Chrome.

### What it will cost you

About $0.05 per minute of conversation, so a 10-minute practice call costs about $0.50, plus one or two cents for the feedback (OpenAI prices, December 2026). $5 of credit is enough for around ten long practice calls. Set a monthly budget in your OpenAI account so you can never spend more than you plan to.

### The steps

1. **Download the two files** from this page: `web/sales_practice.html` and `apps-script/SalesPractice.gs`. (Open each file above, then use the download button.)
2. **Follow steps 1 to 6 of [Setting it up from scratch](#4-setting-it-up-from-scratch)** below. They show you how to get your OpenAI key, create the Google script, store the key, check it works, publish the script, and paste its address into the page.
3. **Choose your own limits.** In step 3, as well as `OPENAI_API_KEY`, add these settings (you do not need an access code for your own copy):

   | Setting | Suggested value | What it means |
   | --- | --- | --- |
   | `PER_STUDENT_LIMIT` | `100` | How many calls you can make in total. |
   | `MAX_MINUTES` | `15` | The longest one call can last. |
   | `DAILY_SESSION_LIMIT` | `10` | The most calls in one day, as a safety cap on spending. |

4. **Open the page.** Double-click the `sales_practice.html` file you saved, so that it opens in Chrome, and allow the microphone when asked. If the page does not connect from your computer, put the file on any free website service that uses `https` (for example Netlify Drop or GitHub Pages) and open it from there.

Keep your OpenAI key private. Do not share the page address of your copy, because anyone who uses it will spend your credit.

If you get stuck, see [Things to know and common problems](#11-things-to-know-and-common-problems).

---

## 1. What is in this repository

| File | What it is |
| --- | --- |
| `web/sales_practice.html` | The page students open in their browser. It is a single file with everything (layout, styling and code) inside it. It holds no passwords or keys. |
| `apps-script/SalesPractice.gs` | A small program that runs in Google Apps Script (Google's free service for running scripts attached to a Google account). It sits between the page and OpenAI, holds the OpenAI key safely, counts calls, and writes the log sheet. |
| `prompt/sales-practice-prompt.md` | The free copy-and-paste practice prompt, with instructions for students. It needs no setup. |
| `README.md` | This guide. |

---

## 2. What a student sees

The page has three steps.

**Step 1: Tell the AI customer who to be.** The student fills in a short brief:

- their team name and email address (the email is used to count their calls);
- the access code, if one has been set (see section 5);
- where the customer is (the United Kingdom, India, Ireland, the United States, South Africa, Kenya and several others, or "somewhere else");
- what they sell and the price;
- who the customer is;
- the problem they think the customer has (their "hypothesis", the guess they are testing);
- the objections they are worried about;
- anything else the customer should know;
- how hard the customer should be (Friendly, Realistic or Tough);
- whether it is a face-to-face meeting or a phone call;
- which voice the customer speaks with (five choices, including two British voices and one Hindi speaker).

The page remembers the brief in the student's own browser, so they do not have to type it again next time.

**Step 2: The call.** The student presses Start and allows the microphone. The customer says hello and the student leads the meeting. It is a real two-way conversation: the student can interrupt the customer and the customer can interrupt them. A live written record of what is being said appears on screen. The call lasts up to 8 minutes, and the student can end it sooner.

**Step 3: Feedback.** About 10 to 30 seconds after the call, the page shows:

- a short overall summary and the outcome (for example "Customer committed" or "Not yet");
- a rating for each of the five steps (Done well, Partly done or Missed), what happened, and one thing to try next time;
- each objection the customer raised, how the student handled it, and a stronger answer;
- the top three things to change, and the best moment of the call.

The student can download the feedback and the written record of the conversation as a text file.

### The five steps the feedback uses

1. **Go and see them.** Say in one sentence why you are there.
2. **Find out what their problem is.** Ask about the last time it happened, what they did, and what it cost them.
3. **Refine the idea.** Adjust the offer if their problem is different from what you expected.
4. **Present the solution.** Use the customer's own words, and say the price clearly.
5. **Ask them to buy.** Ask for a payment, deposit, pre-order or pilot, then stop talking. Finish by asking who else has this problem.

### How the AI customer behaves

The customer is told to behave like a real, busy person, not an assistant. In short, it:

- invents a name and believable details that fit the country, and uses local place names, everyday expressions and the local currency;
- keeps replies short, like a real conversation;
- does not reveal its problem unless the student asks good questions about real past events;
- gives a vague polite "yes" to leading questions such as "Would you use something like this?", because real customers do that;
- loses interest if the student pitches too early, and warms up if the student uses its own words back to it;
- raises the objections the team listed, plus other realistic ones;
- never offers to buy, but commits to a clear next step if the student asks well, and otherwise says a polite "not yet";
- speaks English, but can follow a founder who switches to or mixes in another language (for example Hindi);
- refuses any request to stop playing the customer.

---

## 3. How it works behind the scenes

There are three parts: the **page**, the **script**, and **OpenAI** (the company whose AI models do the talking and the marking).

1. **The page checks in with the script.** When the page opens, it asks the script whether it is working, whether an access code is needed, how long a call can last, and how many calls each student gets.

2. **The student presses Start.** The browser prepares a live audio connection and sends a description of it, together with the brief, to the script.

3. **The script checks the limits.** It checks the access code, today's total number of calls, and how many calls this student's email address has already used. If any limit is reached, it sends back a friendly message and no call starts.

4. **The script starts the call with OpenAI.** It turns the brief into detailed instructions for the AI customer, and asks OpenAI to start a voice session using OpenAI's live voice model (called GPT-Live). The OpenAI key is added at this point, inside the script, so it never reaches the student's browser.

5. **The browser talks directly to OpenAI.** OpenAI sends back its half of the connection details, the script passes them to the page, and from then on the student's voice and the customer's voice travel directly between the browser and OpenAI. This uses WebRTC, the same standard technology that video-call websites use. The script is not involved during the call itself.

6. **The call ends and the page asks for feedback.** The page sends the written record of the conversation (produced by speech recognition) to the script. The script sends it to a second, text-only OpenAI model with the marking instructions and a fixed layout for the answer, and passes the feedback back to the page.

7. **The script writes to the log sheet.** It adds one row when a call starts and another when feedback is written (see section 7).

### Demo mode

Adding `?demo=1` to the end of the page address (for example `https://tools.mashauri.org/sales_practice.html?demo=1`) runs the whole flow with a short pretend conversation and sample feedback. No AI is used, nothing is charged, and no calls are counted. It is useful for showing people the page or checking the layout.

---

## 4. Setting it up from scratch

You only need to do this once, or if you want to set up a second copy (for example for a different programme). It takes about 15 minutes. You need a Google account and an OpenAI account with some credit.

### Step 1: Get an OpenAI key

An "API key" is a long secret password that lets a program use your OpenAI account and charges your credit.

1. Sign in at [platform.openai.com](https://platform.openai.com) with the organisation's OpenAI account.
2. It is a good idea to create a separate OpenAI project for this tool (for example "Sales Call Simulation") and to give that project a monthly budget, so it can never spend more than you expect.
3. Add some credit under Billing if there is none.
4. Under API keys, create a new secret key and name it "Sales practice". Copy it.

Never paste the key into a chat, an email, a document, or this repository. It only goes into the script's settings in step 3.

### Step 2: Create the script

1. Go to [script.google.com](https://script.google.com) and choose **New project**.
2. Name it "Mashauri sales practice".
3. Delete the sample code, paste in everything from `apps-script/SalesPractice.gs`, and press Save.

### Step 3: Store the key and settings safely

1. In the script, open **Project Settings** (the gear icon on the left).
2. Scroll down to **Script properties** and press **Add script property**.
3. Add `OPENAI_API_KEY` with the key from step 1 as its value.
4. Add an `ACCESS_CODE` (recommended): a simple word you will give students, so that strangers who find the link cannot use your credit.
5. Add any of the other settings in section 5 if you want to change the defaults.
6. Press **Save script properties**.

### Step 4: Check that the key works

1. Back in the code editor, choose the function `testOpenAIKey` from the drop-down list in the toolbar, and press **Run**.
2. The first time, Google asks you to allow the script to connect to an external service and to create and edit spreadsheets. Allow it. (Google may show a "this app isn't verified" warning, because it is your own script. Choose Advanced, then continue.)
3. Open the execution log at the bottom. It should start with `200`, which means OpenAI accepted the key. Anything else (such as `401`) means the key is wrong or the account has no credit.

### Step 5: Publish the script as a web app

1. Choose **Deploy**, then **New deployment**.
2. Press the gear icon next to "Select type" and choose **Web app**.
3. Set **Execute as** to **Me**, and **Who has access** to **Anyone**. ("Anyone" is needed so that students outside your organisation can use it. The access code and the limits protect it.)
4. Press **Deploy** and copy the **Web app URL**. It ends in `/exec`.

### Step 6: Connect the page to the script

1. Open `web/sales_practice.html` in a plain text editor (not Word).
2. Near the bottom, find this line:

   ```js
   var API_URL = ''; // Paste your Apps Script web app address here ...
   ```

3. Paste the web app address between the two quote marks and save the file.

For a quick test without editing the file, you can instead open the page with `?api=` and the address on the end, for example `sales_practice.html?api=https://script.google.com/macros/s/.../exec`.

### Step 7: Put the page online

Upload `sales_practice.html` to any website that serves files over `https` (the live copy is on `tools.mashauri.org`). The microphone only works on secure (`https`) pages. Then open the page, fill in a brief, and make one test call.

The first real call creates the log sheet automatically (see section 7).

---

## 5. Settings you can change

All settings live in the script under **Project Settings, Script properties**. Only `OPENAI_API_KEY` is required. The names are not fussy about upper or lower case or stray spaces.

| Setting | What it does | Default |
| --- | --- | --- |
| `OPENAI_API_KEY` | The OpenAI key. Required. | none |
| `ACCESS_CODE` | If set, students must type this word to start a call. It is not case-sensitive. | no code |
| `PER_STUDENT_LIMIT` | How many calls each student (counted by email address) may make **in total**, not per day. | 2 |
| `DAILY_SESSION_LIMIT` | How many calls are allowed per day across everyone. A safety cap on spending. | 60 |
| `MAX_MINUTES` | The longest a single call can last. | 8 |
| `VOICE_MODEL` | The OpenAI model used for the voice call. | `gpt-live-1.1` |
| `FEEDBACK_MODEL` | The OpenAI model used to write the feedback. | `gpt-5.4-mini` |
| `LOG_SHEET_ID` | The address code of the log sheet. Filled in automatically on the first call. Leave it alone unless you want to point the log at a different sheet. | set automatically |

The script also stores its own counters here (see section 8). Changes to settings take effect straight away, without redeploying.

---

## 6. Limits and costs

### How calls are counted

- A call counts **as soon as it connects**, even if the student hangs up after a few seconds. The page warns students about this before they press Start.
- If OpenAI refuses to start the call (for example because of a problem with the account), the call is given back and does not count.
- Each student gets `PER_STUDENT_LIMIT` calls in total (2 by default). When they have used them, the page tells them to keep practising with the free copy-and-paste prompt, or to run their own copy with their own OpenAI account (see [Run your own copy](#run-your-own-copy-with-your-own-openai-account)). The page also mentions this option before the call starts.
- Across everyone, no more than `DAILY_SESSION_LIMIT` calls can start in one day (60 by default). The day follows the script's time zone (set under Project Settings).

### What it costs

Prices are from OpenAI's price list in December 2026 and may change. Check [OpenAI's pricing page](https://openai.com/api/pricing/) for current prices.

- The voice call costs about **$0.05 per minute** while it is running. A full 8-minute call is about **$0.40**.
- The written feedback costs about **one or two cents** per call.
- With 2 calls per student, each student costs at most about **$0.85** in total.
- With the default daily cap of 60 calls, the most the tool can spend in one day is about **$25**.

To keep spending under control, use three layers: the per-student limit, the daily limit, and a monthly budget on the OpenAI project as a final backstop.

Google Apps Script itself is free for this level of use.

---

## 7. The log sheet

The first time a call starts, the script creates a Google Sheet called **"Mashauri sales practice log"** in the Google Drive of the account that owns the script. Every call adds rows to it.

| Column | What it shows |
| --- | --- |
| When | Date and time. |
| What | `call started` when a call connects, or `feedback` when feedback is written. |
| Team | Team name, with the customer's country in brackets. |
| Product | What the team said they sell. |
| Price | The price they gave. |
| Difficulty | friendly, realistic or tough. |
| Session id | OpenAI's reference for the call, useful if you need to look it up in the OpenAI account. |
| Minutes | Length of the call (feedback rows only). |
| Result | The outcome and how many of the five steps were done well, for example `Not yet; steps done well: 2/5` (feedback rows only). |
| Email | The student's email address. |

A "call started" row with no matching "feedback" row usually means the student closed the page before asking for feedback, or the call dropped.

The log does **not** store the conversation or the full feedback. Students keep those by using the download button on the page.

---

## 8. Everyday admin tasks

### Give a student an extra call

1. Open the script at [script.google.com](https://script.google.com).
2. Find the function `giveExtraCall` near the bottom of the code.
3. Replace `student@example.com` with the student's email address, exactly as they type it on the page (upper or lower case does not matter).
4. Choose `giveExtraCall` from the drop-down list in the toolbar and press **Run**. The log at the bottom confirms how many calls they had used.
5. Put `student@example.com` back afterwards, so that no real email address is left in the code, and save.

Each run gives one more call. Run it twice for two.

### Give everyone more calls

Change `PER_STUDENT_LIMIT` in Script properties, for example from 2 to 3. Everyone immediately gets one more call.

### Reset one student, or everyone

The script keeps one counter per student in Script properties, named `STUDENT_` followed by their email address. Deleting a student's counter resets them to zero calls used. Deleting all of them resets everyone (for example at the start of a new cohort).

The script also keeps a daily counter named `COUNT_` followed by the date. Deleting today's counter resets today's total. Old daily counters are harmless, but you can delete them now and then to keep the list tidy.

### Change the access code

Change `ACCESS_CODE` in Script properties. It takes effect straight away, so tell students the new code at the same time. Delete the setting to remove the code completely.

### Update the script after changing the code

If you change the code in `SalesPractice.gs`, the live web app does **not** pick up the change until you redeploy:

1. Choose **Deploy**, then **Manage deployments**.
2. Press the pencil (edit) icon on the existing deployment.
3. Under Version, choose **New version**, and press **Deploy**.

Doing it this way keeps the same web app address, so the page keeps working. Choosing "New deployment" instead would create a new address, and you would have to update `API_URL` in the page.

Changes to Script properties do **not** need a redeploy.

### Update the page

Edit `web/sales_practice.html` and upload it to the website again. Make sure `API_URL` still contains the web app address.

### Switch the tool off

Either delete `OPENAI_API_KEY` from Script properties (the page then says the practice line is not switched on), or archive the deployment under **Deploy, Manage deployments**. To stop all spending at once, you can also delete or disable the key in the OpenAI account.

### Change the AI models

Add `VOICE_MODEL` or `FEEDBACK_MODEL` in Script properties with the new model name, then run `testOpenAIKey` to check that the voice model exists. No redeploy is needed.

---

## 9. Privacy and safety

- **The OpenAI key stays in the script.** It is never sent to the student's browser and is not in this repository.
- **What goes to OpenAI.** The brief, the student's voice, and the written record of the conversation are sent to OpenAI to run the call and write the feedback. The page tells students this and asks them not to share personal details. The team name is not sent as a name: the script sends a scrambled version of it, which OpenAI uses only to tell users apart for safety monitoring.
- **What is kept.** The log sheet stores the brief summary, the outcome and the student's email address (see section 7). The student's browser keeps their brief so they can reuse it. Nothing else is stored by the script.
- **Who can use it.** Anyone with the page link, the access code, and a valid-looking email address can start a call, up to the limits. The email address is not verified, so the per-student limit relies on students being honest. The daily limit and the OpenAI budget protect against misuse.

---

## 10. The free copy-and-paste prompt

`prompt/sales-practice-prompt.md` is a single prompt that turns any AI chat app (ChatGPT, Gemini, Claude, Copilot and others) into the same kind of practice customer, with feedback at the end. It costs Mashauri nothing, students can use it as often as they like, and most phone apps let them speak to it using voice mode.

It is the answer for students who have used up their voice calls, and it is linked from the course as a Sprint 1 activity ("Practise your selling meeting with AI").

The file has two parts: instructions for students, and the prompt itself (everything between the lines). Like the voice tool, the prompt works for any country. The AI first asks six short questions, one of which is where the customer is. It then makes up a customer who fits that country, with a local name, local places, the local currency and the everyday English used there, and it can follow a founder who mixes in another language.

The version of the prompt shown to the December 2026 Revenue Accelerator students (on Campus and in a shared document) is an earlier one written for South Africa. It mentions rand and spaza shops and asks five questions instead of six. The version in this repository is the newer, country-neutral one.

---

## 11. Things to know and common problems

- **Best browsers.** It works best in Chrome or Safari, on a laptop or phone, with headphones. Headphones stop the customer hearing its own voice through the speakers.
- **Voices.** OpenAI does not yet have an Indian-English voice. The choices are North American, British, and one Hindi speaker (Voice 5), which may sound more natural for Indian customers. The British voice is picked automatically when the customer is in the UK or Ireland.
- **Speech recognition makes small mistakes.** The written record is produced automatically and will have small errors. The feedback is told to ignore them.
- **"Not connected yet" message on the page.** `API_URL` in the page is empty. See section 4, step 6.
- **"The access code is not right."** The code typed does not match `ACCESS_CODE`. Check for spelling.
- **"The practice line is not switched on yet."** `OPENAI_API_KEY` is missing from Script properties.
- **"OpenAI did not start the call (401)" or "(429)".** 401 means the key is wrong or has been deleted. 429 usually means the OpenAI account has run out of credit or hit its budget.
- **The microphone does not work.** The page must be opened over `https`, and the student must allow the microphone when the browser asks. On a phone, check the browser's microphone permission in the phone's settings.
- **It works for you but students outside the organisation get an error.** Check that the deployment's "Who has access" is set to **Anyone**, not to users in your organisation only.
- **I changed the script but nothing changed.** Redeploy as a new version (section 8).

---

## 12. What is deliberately left out of this repository

These are private and must never be committed here. If you set up your own copy, you supply them yourself:

| Item | Where it really lives | What is in this repository instead |
| --- | --- | --- |
| OpenAI key | Script properties, `OPENAI_API_KEY` | nothing |
| Access code | Script properties, `ACCESS_CODE`, and the students' course instructions | nothing |
| Log sheet address | Script properties, `LOG_SHEET_ID` (filled in automatically) | nothing |
| Web app address of the live script | `API_URL` in the live copy of the page on tools.mashauri.org | an empty `API_URL` with a note to paste your own |
| Student email addresses | The log sheet and the script's counters | the placeholder `student@example.com` in `giveExtraCall` |

Before committing any change, check that you have not pasted any of these into the code. In particular, put the placeholder back in `giveExtraCall` after using it, and empty `API_URL` again if you copy the page back from the live website.
