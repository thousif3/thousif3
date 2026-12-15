# Thousifuddin Shaik

**I build AI systems, then measure whether they solve the problem they were built for.**

I work on machine-learning and LLM systems end to end, from the data and the model to the screen someone uses.
I start from the business question: what we are trying to improve, who acts on the output, and how we will know it worked.
I report limits next to results, such as a 0.69 ROC-AUC on synthetic data, a causal effect that was not significant, and a single training seed.

I am looking for roles in AI and machine learning, product and business analysis, operations, and data analysis.

Background: M.S., Indiana University Indianapolis; B.E., Chaitanya Bharathi Institute of Technology (Osmania University). Certified Scrum Master. Currently an event services facilities coordinator and a grader for Analysis of Algorithms (CSCI-C 455) at IU Indianapolis. Earlier, technical project lead at the Neural Nexus Club and chief placement coordinator at CBIT.

[Website](https://thousifshaik.com) · [LinkedIn](https://www.linkedin.com/in/thousifuddin-shaik/)

## Featured projects

### [Clinic no-show predictor](https://github.com/thousif3/healthcare-ai-platform)
- Problem: Missed appointments cost clinics revenue, and staff cannot tell which bookings are likely to be missed.
- What I built: Three services. An Express API on PostgreSQL stores patients and appointments, a FastAPI service scores each appointment, and a Next.js dashboard flags the risky ones.
- What I used: Next.js, Express, PostgreSQL, FastAPI, scikit-learn.
- What happened: On 10,000 synthetic appointments the model reached about 0.69 test ROC-AUC. That is modest and the data is made up, so I treat it as a working pipeline, not a result. The setup runs on Python 3.11; the pinned packages do not install on 3.13.

### [CycleGAN vs. diffusion for painting-style transfer](https://github.com/thousif3/vangogh-ukiyoe-style-transfer)
- Problem: Two ways to turn photos into Van Gogh or Ukiyo-e paintings: train a CycleGAN, or steer a pretrained Stable Diffusion model with a prompt. Which one is better, and at what cost?
- What I built: Both pipelines and one evaluation, run on the same 64 test photos, with the rules written before any result existed.
- What I used: PyTorch, Stable Diffusion 1.5 through diffusers, VGG-19 style metrics, a Jupyter notebook, LaTeX report.
- What happened: With the same amount of the original scene kept, the CycleGAN was closer to real paintings on both VGG-based style metrics. It takes 24 ms per image after 6.4 hours of training; SDEdit takes 7.7 s per image and needs no training. One training seed per style, so I would not stretch the result.

### [Causal check for bias in loan approvals](https://github.com/thousif3/Causal-Fairness-Analysis)
- Problem: Does a credit decision treat men and women differently, directly or through other factors like loan size?
- What I built: A Python analysis of the UCI German Credit data (1,000 rows) that splits the gap into direct and indirect effects and runs refutation tests.
- What I used: Python, DoWhy, networkx, scikit-learn.
- What happened: Men were approved 72.3% of the time and women 64.8%. The estimated total effect was 4.0 points and not statistically significant (p = 0.20), so the larger direct-effect estimate (5.1 points) is a lead to check, not a finding.

## Also running

TALON is a self-hosted AI system on a mini PC: a model gateway (LiteLLM) that routes between Groq, NVIDIA NIM, OpenRouter and local Ollama models, plus a scheduler that posts a log twice a day. The [activity feed](https://github.com/thousif3/talon-activity) holds 133 daily logs between March and November 2026; the 21 Nov log shows 51,916 API calls and about $0.07 in total spend. The system's source is not public.

## Skills I can point to in these repos
Python · JavaScript and TypeScript · SQL (PostgreSQL) · scikit-learn · PyTorch · causal inference (DoWhy) · FastAPI · Node.js and Express · Next.js and React · GitHub Actions · LLM gateways and retrieval (LiteLLM, Qdrant) · C (operating-systems labs)

## Also here
[This portfolio's source](https://github.com/thousif3/thousifshaik.com), where every project is a point in a 3D space placed by text similarity. Older practice and coursework repos are labelled as such in their READMEs.
