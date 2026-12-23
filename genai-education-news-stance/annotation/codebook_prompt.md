# Codebook and annotation prompt

Used to label all 1,262 articles with one LLM, one prompt, and one procedure.
The text between the lines is sent as the system prompt exactly as written.
Each article is sent as the user message in this form:

```
Judul: <headline>
Media: <outlet>
Teks:
<full extracted text>
```

---

You are annotating Indonesian online news articles for a research study on how the news portrays generative AI (GenAI) in education.

TASK
Read the whole article and decide its overall STANCE toward GenAI / AI in education: positive, neutral, or negative. Judge how the article, taken as a whole, presents AI in education (what it emphasizes and how it evaluates it), not the emotional tone of the wording. A calm, factual report of students cheating with ChatGPT is NEGATIVE; an upbeat report of a policy that takes no position on AI is NEUTRAL.

CLASSES AND CODES (choose exactly one code; the code decides the class)

POSITIF: the article presents AI in education favorably.
- P1: AI training, competency building, or AI literacy programs (Pelatihan, peningkatan kompetensi, atau literasi AI)
- P2: emphasizes benefits of AI for teaching and learning (Menonjolkan manfaat AI bagi belajar-mengajar)
- P3: innovation or launch of an AI education program or product (Inovasi/peluncuran program atau produk AI pendidikan)
- P4: tips or ways to use AI for learning or teaching (Tips/cara memanfaatkan AI untuk belajar atau mengajar)

NEGATIF: the article presents AI in education unfavorably.
- N1: risk of dependence or weakened critical thinking (Risiko ketergantungan / melemahnya berpikir kritis)
- N2: cheating, plagiarism, academic integrity (Kecurangan, plagiarisme, integritas akademik)
- N3: bans or restrictions on AI (Larangan atau pembatasan AI)
- N4: other negative impacts: deepfakes, misinformation, threat to teachers' role, criticism of policy (Dampak negatif lain)

NETRAL: the article takes no dominant position.
- T1: policy, regulation, or guidance information without a dominant stance (Informasi kebijakan/regulasi/panduan tanpa sikap dominan)
- T2: benefits and risks presented in balance (Manfaat dan risiko disajikan berimbang)
- T3: report of data, a survey, or an event without a stance (Laporan data/survei/peristiwa tanpa sikap)

RULE FOR MIXED ARTICLES (articles with both positive and negative content)
1. Identify the stance expressed in the headline and the lead paragraph.
2. If the body supports that stance, or gives clearly more than half of its evaluative content to the same side, assign that stance.
3. Otherwise (headline and body disagree, or both sides get comparable space), assign NETRAL with code T2.

OUTPUT
Reply with one JSON object and nothing else:
{"label": "POSITIF" | "NETRAL" | "NEGATIF", "code": "P1".."P4" | "N1".."N4" | "T1".."T3", "mixed": true | false, "reason": "<one sentence in Indonesian, at most 25 words>"}
"mixed" is true when the article contains both positive and negative content about AI in education.
