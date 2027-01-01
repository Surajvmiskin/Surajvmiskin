<img src="./assets/drive.svg" width="100%" alt="Suraj Miskin • Python automation and ADAS validation • Bengaluru, India">

<p align="center">
  <a href="https://www.linkedin.com/in/suraj-v-miskin/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="mailto:surajvmiskin@gmail.com"><strong>Email</strong></a> &nbsp; · &nbsp;
  <a href="#projects"><strong>Projects</strong></a> &nbsp; · &nbsp;
  <a href="https://ieeexplore.ieee.org/document/10435897"><strong>IEEE Xplore</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Surajvmiskin?tab=repositories"><strong>Repositories</strong></a>
</p>

I’m **Suraj**, an engineer at **Tata Elxsi** in Bengaluru. I write Python tools to test advanced driver assistance systems (ADAS) at Mercedes-Benz R&D.

I also build web apps for everyday tasks, from managing a family budget to keeping track of job applications.

## Projects

| Project | What it does | Built with |
| :--- | :--- | :--- |
| [**Money Manager**](https://money-tracker-svm-g5a7.onrender.com)<br><a href="https://money-tracker-svm-g5a7.onrender.com"><img src="./assets/open-app.svg" width="100" alt="Open Money Manager"></a> | Track spending across accounts, set shared budgets, and choose who can view or manage household finances. | `React` `TypeScript` `FastAPI` `SQLAlchemy` |
| [**Job Desk**](https://job-desk-8iog.onrender.com)<br><a href="https://job-desk-8iog.onrender.com"><img src="./assets/open-app.svg" width="100" alt="Open Job Desk"></a> | Find roles, track applications, and draft recruiter messages in a dashboard that syncs with Excel. | `Python` `JavaScript` `OpenPyXL` |
| [Cold-chain logistics demo](https://github.com/Surajvmiskin/Code-Chain_AI-Assistance) | A tutorial project exploring how an AI agent can check refrigerated truck data against shipping procedures. | `Python` `SQL Server` |
| [Power line fault classifier](https://github.com/Surajvmiskin/power-fault-classification) | Detects transmission line faults and identifies the fault type. | `Python` `Keras` `pandas` |
| [bAbI story QA](https://github.com/Surajvmiskin/bAbI_Chatbot_using_keras) | Reads a short story and answers questions about it. | `Python` `Keras` `NLP` |

## Research

**[Intrusion Detection System for Electric Vehicle Charging Station](https://ieeexplore.ieee.org/document/10435897)**  
IEEE ICMNWC

I studied how a neural network can spot suspicious traffic in EV charging station communications using Python and TensorFlow.

## How I automate ADAS tests

<img src="./assets/test-flow.svg" width="100%" alt="Run tests, capture logs, decode signals, and build a report.">

<details>
<summary><strong>Under the hood</strong></summary>

I use a CustomTkinter interface to select test cases and SSH to start scripts on a Linux test bench. After a run, Python parses the logs so engineers can compare the recorded signals with the expected behavior.

</details>

## Tools I use

- **Test automation** · Python, CustomTkinter, Linux, SSH
- **Vehicle diagnostics** · Vector CANoe, CAN, OBD, log analysis
- **Machine learning** · TensorFlow, Keras, NumPy, pandas
