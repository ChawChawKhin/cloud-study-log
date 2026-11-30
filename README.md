# Cloud Study Log

Bilingual (မြန်မာ + English) study notes for the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam, written as a small static website.

**Live site:** `https://<your-username>.github.io/<repo-name>/`

---

## What this is

Each concept from the SAA-C03 syllabus gets its own page. Every page is written in Burmese first, with the English line right below, so you can read in whichever language is easier and check the exact AWS term in the other.

The notes stay close to what the exam asks. Wherever the original notes were out of date or wrong, the page says so and links to the current AWS documentation.

## Who it's for

- Engineers studying for SAA-C03 who are short on time and want one clear page per topic
- Burmese speakers who learn faster in their own language but need the English AWS terms for the exam
- Study groups that want a shared set of notes to read and discuss together

## How we use it in study sessions

The notes are built to be read **together**:

1. **Take turns reading.** One participant reads a section aloud (a paragraph, a table or a diagram), then hands over to the next person.
2. **Discuss as you go.** After each section, the group talks it through: what it means, where it shows up in real work, and how it might appear in an exam question.
3. **Facilitator comments.** The facilitator adds extra context, real-world examples and exam tips during the discussion. Points that come up often are added back into the notes.
4. **Practise with questions.** Each study day has a Q&A PDF of exam-style questions with a Burmese translation and explanation, grouped by topic.

## Page structure

Most pages follow the same pattern:

| Part | What you'll find |
|---|---|
| **Concept** | The idea in Burmese and English, with numbered links [n] to AWS docs |
| **Diagram** | A light diagram drawn with AWS Architecture Icons |
| **Example: Bookinfo on AWS** | The same idea applied to one running example app |
| **Watch out** | Common mistakes, with a ✗ Don't / ✓ Do diagram |
| **Key takeaways** | Short points worth remembering |
| **References** | AWS documentation used for the page, grouped by source |

### The running example: Bookinfo

Every page uses the same example app, [Bookinfo](https://istio.io/latest/docs/examples/bookinfo/): a small online bookstore made of microservices (`productpage`, `details`, `reviews`, `ratings`). Using one app throughout makes it easier to see how IAM, KMS, Directory Service and other services fit together.

## Topics so far

| Day | # | Topic |
|---|---|---|
| Day 1 | 70 | AWS IAM |
| Day 1 | 80 | AWS Directory Service |
| Day 2 | 73 | IAM Policy Structure, Conditions & Evaluation Logic |
| Day 2 | 74 | AWS Key Management Service (KMS) |

The home page lists every concept in the syllabus. Topics without a page yet are marked **Planned**.

## Repository layout

```
index.html                              Home page: study days + all concepts
70-aws-iam/index.html
73-iam-policy-evaluation-logic/index.html
74-aws-kms/index.html
74-aws-kms/img/                         Console screenshots
80-aws-directory-service/index.html
assets/fonts/                           Noto Sans Myanmar (bundled)
```

The site is plain HTML and CSS with no build step. Each page is a single self-contained file.

## View it locally

Download or clone the repo and open `index.html` in a browser. No server or install is needed.

## Hosting on GitHub Pages

1. Push the files to a public repository, with `index.html` at the top level.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**, and click **Save**.
4. The site will be live at `https://<your-username>.github.io/<repo-name>/` within a few minutes.

## Notes

- These are personal study notes, not official AWS material, and not affiliated with or endorsed by Amazon Web Services.
- AWS changes often. Always check the linked AWS documentation for the latest details before relying on a note.
- Diagrams use the [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/).
- Feedback and corrections are welcome. Please open an issue.
