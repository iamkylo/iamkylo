<p align="center">
  <a href="https://kaushik-sahoo.is-a.dev"><img src="assets/hero.svg" width="100%" alt="Hi, I'm Kaushik. Some questions are too interesting to leave unanswered."></a>
</p>

<p align="center">
  I'm a Computer Science student at IIIT Bhubaneswar, class of 2027.<br>
  I pick a question, then build something that answers it.
</p>

<p align="center">
  <a href="https://kaushik-sahoo.is-a.dev"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/kaushik-kumar-sahoo-a20a1928b"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:sahookaushik1797@gmail.com"><b>Email</b></a>
</p>

## Open source

Five fixes merged into [microsoft/FreeHand](https://github.com/microsoft/FreeHand). I reported each bug, fixed it and added a regression test.<br>
<sub>Swipe or scroll sideways to see all four →</sub>

<!-- GitHub shrinks images inside tables. The &emsp; line keeps every card 560px wide so the row scrolls. -->
<table><tr>
<td nowrap valign="top" width="560">
<h3>Why do two threads share one file?</h3>
<a href="https://github.com/microsoft/FreeHand/pull/1202"><img src="assets/freehand.svg" width="560" alt="Before: two threads write to the same temporary file and collide. After: each thread has its own file."></a><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;<br>
Threads could overwrite each other's temporary file while saving auth data.<br>
Now each thread writes to its own file.<br><br>
<b>Merged in <a href="https://github.com/microsoft/FreeHand/pull/1202">#1202</a></b>
</td>
<td nowrap valign="top" width="560">
<h3>Why does undo crash the session?</h3>
<a href="https://github.com/microsoft/FreeHand/pull/1199"><img src="assets/freehand-undo.svg" width="560" alt="Before: a snapshot error in /undo crashes the session. After: the error is reported and the checkpoint is kept."></a><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;<br>
A failed or corrupt snapshot made <code>/undo</code> crash the terminal session.<br>
Now it shows the error and keeps the checkpoint.<br><br>
<b>Merged in <a href="https://github.com/microsoft/FreeHand/pull/1199">#1199</a></b>
</td>
<td nowrap valign="top" width="560">
<h3>Who closed my new terminal?</h3>
<a href="https://github.com/microsoft/FreeHand/pull/1257"><img src="assets/freehand-daemon.svg" width="560" alt="Before: a shutdown request stops the daemon while a new terminal runs. After: the daemon refuses with 409 and keeps running."></a><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;<br>
A terminal that opened just before a daemon shutdown was killed.<br>
Now the daemon shuts down only if it is idle.<br><br>
<b>Merged in <a href="https://github.com/microsoft/FreeHand/pull/1257">#1257</a></b>
</td>
<td nowrap valign="top" width="560">
<h3>Why retry a request that can't fit?</h3>
<a href="https://github.com/microsoft/FreeHand/pull/1259"><img src="assets/freehand-retry.svg" width="560" alt="Before: a request that is too long is sent three times. After: it is sent once and stops."></a><br>
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;<br>
Context-overflow errors were retried when the server sent <code>Retry-After</code>.<br>
Now they stop after the first attempt.<br><br>
<b>Merged in <a href="https://github.com/microsoft/FreeHand/pull/1259">#1259</a></b>
</td>
</tr></table>

## Projects

### Can an AI remember our last chat?

<a href="https://github.com/iamkylo/Mnemosyne"><img src="assets/mnemosyne.svg" width="100%" alt="A decision made in Monday's chat is stored in a memory graph and answers a question in Friday's new chat."></a>

**Mnemosyne** saves the decisions from your AI chats and brings the right ones into the next chat.<br>
<sub>FastAPI · PostgreSQL · Qdrant · Redis · Docker</sub><br>
[Code](https://github.com/iamkylo/Mnemosyne) · [Watch the video](https://youtu.be/YwkY_AjPkGQ)

### Can hospitals learn together without sharing data?

<a href="https://github.com/iamkylo/FedMint"><img src="assets/fedmint.svg" width="100%" alt="Four hospitals keep their data and send only model updates to a shared model, then receive rewards."></a>

**FedMint** trains one model across simulated hospitals. The raw data never moves, and a smart contract rewards each contribution.<br>
<sub>Flower · Opacus · FastAPI · React · Solidity</sub><br>
[Code](https://github.com/iamkylo/FedMint) · [Live demo](https://fedmint-frontend.vercel.app)

### Can a rough sketch become a diagram?

<a href="https://github.com/iamkylo/Mirova"><img src="assets/mirova.svg" width="100%" alt="A wobbly hand-drawn flowchart is redrawn as a clean, editable diagram."></a>

**Mirova** is a whiteboard that turns a messy sketch into a clean diagram you can still edit.<br>
<sub>React · HTML Canvas · Express · Vision AI</sub><br>
[Code](https://github.com/iamkylo/Mirova) · [Live demo](https://mirova-eta.vercel.app)

### Is that request really in scope?

<a href="https://github.com/iamkylo/Nova.ai"><img src="assets/nova.svg" width="100%" alt="A client asks for one tiny extra page. The contract is scanned and the request is stamped out of scope."></a>

**Nova.ai** checks a new client request against the signed scope of work, shows the clause and drafts a reply.<br>
<sub>Next.js · TypeScript · Amazon Bedrock · S3 · DynamoDB</sub><br>
[Code](https://github.com/iamkylo/Nova.ai)

## What I build with

| | |
| --- | --- |
| **Languages** | Python, TypeScript, JavaScript, C++, Solidity |
| **Web** | React, Next.js, Tailwind CSS, FastAPI, Node.js, Express |
| **AI and ML** | RAG, LLM integration, PyTorch, scikit-learn, federated learning |
| **Data** | PostgreSQL, Redis, Qdrant, MongoDB, Firebase |
| **Cloud and tools** | Docker, AWS, GitHub Actions, Vercel, Git |

<p align="center"><b>Got a question that's too interesting to leave unanswered?</b><br><a href="mailto:sahookaushik1797@gmail.com">Send it to me.</a></p>
