<a href="https://hemanthreddychappidi.github.io/"><img src="header.jpg" width="100%" alt="Hemanth Reddy Chappidi · Cloud, DevOps and Machine Learning · Darmstadt, Germany"></a>

<p align="center">
  <strong><a href="https://hemanthreddychappidi.github.io/">Portfolio</a></strong> &nbsp; · &nbsp;
  <a href="#projects">Projects</a> &nbsp; · &nbsp;
  <a href="#architecture">Architecture</a> &nbsp; · &nbsp;
  <a href="#experience">Experience</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/hemanth-reddy-chappidi-5932781b9/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="mailto:chappidihemanthreddy@gmail.com">Email</a>
</p>

I’m **Hemanth**, an AI and machine learning master’s student at **TU Darmstadt**. At AU Small Finance Bank, I administered and maintained **Linux and Windows servers** and **AWS infrastructure**. I also built CI/CD pipelines for machine learning services. My projects here cover model training, deployment and automation.

**Open to working student roles** · 20 hours a week · Frankfurt area or remote within Germany

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/HemanthReddyChappidi/Conversational-RAG-Assistant"><img src="search.jpg" width="100%" alt="Document search"></a>
<h3><a href="https://github.com/HemanthReddyChappidi/Conversational-RAG-Assistant">Document search on AWS</a></h3>
<p>Ask questions about uploaded files. The assistant retrieves relevant passages and uses them to generate an answer.</p>
<p><code>FastAPI</code> <code>FAISS</code> <code>EC2</code></p>
<details><summary><strong>How I deployed it</strong></summary>
<p>I packaged the Streamlit interface and FastAPI service with Docker, hosted the application on EC2 and put Nginx in front as a reverse proxy.</p>
</details>
</td>
<td width="50%" valign="top">
<a href="https://github.com/HemanthReddyChappidi/predictive-maintenance-rul"><img src="engine.jpg" width="100%" alt="Aircraft engine"></a>
<h3><a href="https://github.com/HemanthReddyChappidi/predictive-maintenance-rul">Turbofan life prediction</a></h3>
<p>How many cycles does an engine have left? My XGBoost model achieved an <strong>RMSE of 9.64 cycles</strong> on NASA C-MAPSS FD001.</p>
<p><code>XGBoost</code> <code>LSTM</code> <code>MLflow</code></p>
<details><summary><strong>How I compared the models</strong></summary>
<p>I used rolling windows to capture changes in sensor readings, compared XGBoost with an LSTM and logged the experiments in MLflow. I built dashboards to inspect where the predictions missed.</p>
</details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/HemanthReddyChappidi/Fondational_LLM"><img src="model.jpg" width="100%" alt="Classical sculpture dissolving into pixels"></a>
<h3><a href="https://github.com/HemanthReddyChappidi/Fondational_LLM">A transformer from scratch</a></h3>
<p>I built a GPT-style model in PyTorch and fine-tuned it to answer questions.</p>
<p><code>PyTorch</code> <code>BPE</code> <code>TinyStories</code></p>
<details><summary><strong>Inside the training process</strong></summary>
<p>I trained a byte-pair encoding tokenizer on TinyStories and implemented temperature, top-k and top-p sampling to control how the model selects its next token.</p>
</details>
</td>
<td width="50%" valign="top">
<a href="https://github.com/HemanthReddyChappidi/Yoga_Pose_Detection"><img src="vision.jpg" width="100%" alt="Yoga pose"></a>
<h3><a href="https://github.com/HemanthReddyChappidi/Yoga_Pose_Detection">Real-time yoga feedback</a></h3>
<p>A webcam app that compares your posture with a reference while you hold a yoga pose.</p>
<p><code>OpenCV</code> <code>TensorFlow</code></p>
<details><summary><strong>From camera to feedback</strong></summary>
<p>For my final-year project at SRM, I used OpenCV to capture live frames and TensorFlow to classify the pose. A comparison with the reference posture gave the user immediate feedback.</p>
</details>
</td>
</tr>
</table>

## Architecture

### What happens when you ask a document a question?

<img src="architecture.svg" width="100%" alt="Streamlit sends a question to FastAPI. FAISS retrieves relevant passages. The language model uses those passages and the question to generate an answer for the user.">

<details>
<summary><strong>Why separate retrieval from generation?</strong></summary>

When a response is wrong, the first thing I want to know is whether the model saw the right passage. If the passage is missing, I can inspect the document index and search results. If the passage is there, I can examine how the model used it.

[Explore the document assistant](https://github.com/HemanthReddyChappidi/Conversational-RAG-Assistant)

</details>

### A Git push worked. Why was the CI job still pending?

I ran into this while configuring GitLab CI on a Linux VM. A successful push told me the repository had accepted my code. The job still needed an eligible runner.

<details>
<summary><strong>See how I checked the runners</strong></summary>

| Check | What I looked for |
| --- | --- |
| Runner selection | Did the job tags match an available runner? |
| Execution environment | Did the job need the Docker executor or the shell executor? |
| Build tools | Could the runner’s own service account start Java and Maven? |

I configured two runners and routed jobs using the tags `docker_exec` and `shell`. For the shell runner, I checked the tools under the same account that ran the job.

```bash
sudo -u gitlab-runner java -version
sudo -u gitlab-runner mvn -version
```

</details>

## Experience

**AU Small Finance Bank** · Senior Unit Manager, Data Centre Infrastructure  
July 2024 – August 2025 · Bengaluru, India

- Managed day-to-day operations for **Linux and Windows servers**, including patching and hardening **100+ servers** during the bank’s migration to AWS.
- Administered and maintained **AWS infrastructure**, including EC2 instances, S3 storage, VPC networking and IAM permissions.
- Automated recurring configuration and patch installation with Bash and Ansible Tower.
- Built Jenkins pipelines for Python ML services and Java applications, with SonarQube for code analysis and Black Duck for dependency checks.

<details>
<summary><strong>Second place · AU Small Finance Bank hackathon</strong></summary>

Our four-person team built a prototype that classified identity documents and extracted information from images. I built the backend and trained and deployed the classification model.

</details>

**Fincare Small Finance Bank** · IT Intern  
April – July 2024 · Bengaluru, India

## Tools I use

| Area | Technologies |
| --- | --- |
| Systems administration | `Linux` `Windows Server` `Docker` `Nginx` |
| AWS administration | `EC2` `S3` `IAM` `VPC` `CloudFormation` |
| Automation | `GitLab CI/CD` `Jenkins` `Ansible Tower` `Bash` `Git` |
| Models and experiments | `Python` `PyTorch` `TensorFlow` `scikit-learn` `XGBoost` `MLflow` |
| APIs and data | `FastAPI` `Streamlit` `FAISS` `PostgreSQL` `pandas` |

## Education

**Technische Universität Darmstadt** · 2025 – present  
M.Sc. Artificial Intelligence and Machine Learning

**SRM Institute of Science and Technology** · 2020 – 2024  
B.Tech. Computer Science and Engineering (Internet of Things) · GPA 8.61/10

---

**Working on cloud infrastructure or ML deployment?** [Send me an email](mailto:chappidihemanthreddy@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/hemanth-reddy-chappidi-5932781b9/).
