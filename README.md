<p><picture>
  <source media="(max-width: 600px)" srcset="images/banner-phone.webp">
  <img src="images/banner.webp" width="100%" alt="Minseo Kim. I build web apps with AI coding tools, for people who don't code. Beside it, two of the apps: One-Screen Dashboard on a computer and Oegil on a phone.">
</picture></p>

I'm finishing a degree in English linguistics and language technology at Hankuk University of Foreign Studies in Seoul, and I used to teach English. Now I plan web apps, direct AI tools to write them, watch where people get stuck, and fix that.

English and Korean, both native · [LinkedIn](https://www.linkedin.com/in/dmskim)

## One-Screen Dashboard

<p><picture>
  <source media="(max-width: 600px)" srcset="images/dashboard-phone.webp">
  <img src="images/dashboard.webp" width="100%" alt="The dashboard is told to add 500,000 won to the budget. It asks whether that is income or an expense and shows a card saying Not saved yet, waiting for details. The budget next to it hasn't changed.">
</picture></p>

Tasks, classes, weather and a budget on one screen. You type a sentence in English or Korean, and it files it in the right place.

The first version passed all of its automated tests, then told a real person "Got it" and saved nothing. So I put together 60 test conversations and redesigned how it holds an unfinished entry until you've answered its question. It went from passing 38 of them to 57. When four people tried the new version, two missed it when the app filed ₩45,000 as ₩5,000. That part still isn't solved.

[Code and test results](https://github.com/dkim6878/one-screen-dashboard-eval) · [Live demo](https://one-screen-dashboard.vercel.app)

## Oegil

<p><picture>
  <source media="(max-width: 600px)" srcset="images/oegil-phone.webp">
  <img src="images/oegil.webp" width="100%" alt="Three phone screens showing what giving up one course does: graduation credits drop from 98 to 96, the semester GPA rises from 3.00 to 3.36 while the credits fall below the national scholarship's minimum, and university scholarships aren't affected.">
</picture></p>

A what-if calculator for students at my university who are thinking of giving up a course's credits. Dropping a D can raise your GPA and cost you a scholarship at the same time, because each scholarship counts the dropped course differently.

Fixed rules do the math, not a language model, and each result shows the notice it came from. When something is missing, it says "needs checking" instead of guessing. It covers one pair of majors so far. A student team entered it in our university's 2026 vibe-coding contest, and I built the app.

[Code](https://github.com/dkim6878/oegil) · [Try it](https://oegil.vercel.app) (in Korean; press 예시 학생으로 둘러보기 to load a sample student)

## Nature Housing

A live website ([naturehousing.co.kr](https://www.naturehousing.co.kr)) for a homebuilding company in Korea, built with a role-based admin portal so staff post houses, photos, and updates without a developer, alongside a live budget pipeline parsing vendor quotes and invoices with human approval. The company site and admin code are private.

One part is public: an agent connected to the company's work app (Flow) that sorts the crew's job-site photos, blurs faces, number plates and addresses, straightens the ones that lean, and puts usable candidates into website drafts, where a person approves every one. Claude answers fixed questions about each photo, and plain code decides where it goes. In testing it recognized only about half of the finished rooms and missed the accuracy bar on build stages, so automated stage tagging stays off and staff pick the stage themselves.

[Code and test results](https://github.com/dkim6878/job-site-photo-agent) · [Live site](https://www.naturehousing.co.kr)
