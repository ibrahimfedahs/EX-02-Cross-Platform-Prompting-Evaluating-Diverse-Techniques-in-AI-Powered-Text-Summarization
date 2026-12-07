# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:
Accuracy

Coherence

Simplicity

Speed

User experience


## Algorithm

##  PROMPT 1 - ZERO SHOT PROMPT 

### CHATGPT
Blockchain is a decentralized technology that securely stores and shares data using connected blocks, ensuring transparency, security, and reliability. It is widely used in banking, healthcare, education, and supply chain management to improve data protection and transaction efficiency.


### GEMINI
Blockchain is a secure, shared digital ledger across a computer network that records hard-to-change data for uses like banking, healthcare, supply chains, and digital IDs.


### CLAUDE
Blockchain is a decentralized digital ledger that securely records transactions in linked blocks across many computers, used in banking, healthcare, supply chains, and education.

## PROMPT 2 FEW SHOT PROMPT

### CHATGPT
Blockchain is a modern digital technology used to store and share information securely across multiple computers. It works by recording transactions in groups called blocks, which are connected to form a chain. Each block contains transaction details and a unique cryptographic code called a hash. The network verifies transactions through a process called consensus before adding them to the blockchain.

The main features of blockchain are decentralization, transparency, security, and immutability. It does not depend on a single central authority, making information more reliable and difficult to modify.

Blockchain has several applications in real life. In banking, it supports secure digital payments. In healthcare, it helps share medical records safely. In supply chain management, it tracks products and reduces fraud. In education, it helps verify certificates and prevent fake qualifications.

Although blockchain has some limitations, such as high costs and slow processing, it has great potential to improve digital security and transform various industries.


### GEMINI

Blockchain is a shared digital record system spread across many computers, called nodes, instead of one central authority. First popularized by Bitcoin and Ethereum, it groups verified transactions into blocks linked together in a chain. Each block stores transaction details, a timestamp, and a unique security code called a hash. Computers on the network approve new blocks through a group agreement process called consensus. Once added, records become very hard to change, creating strong security, transparency, and trust without middlemen. Smart contracts also run tasks automatically when preset rules are met.

Blockchain has many practical uses, including banking payments, hospital medical records, tracking products in supply chains, verifying academic certificates, digital IDs, and voting systems. Despite benefits like traceability and security, it faces challenges such as high energy use, slow speeds, high costs, legal rules, and permanent records. Combining blockchain with AI, IoT, and cloud computing could expand its future impact.

### CLAUDE
Blockchain is a decentralized digital ledger that stores information securely across many computers, called nodes. Data is saved in blocks. Each block contains transaction details, a timestamp, and a unique code called a hash. It also links to the previous block, forming a chain.

How it works: a user starts a transaction, the network checks it, and it is placed in a block. The network approves the block through consensus, and the block is added to the chain. Once recorded, the data is very hard to change.

Main concepts: decentralization, transparency, cryptographic security, immutability, and distributed ledgers.

Applications: banks use it for secure payments, hospitals for sharing medical records, companies for tracking products, and schools for verifying certificates. It also supports digital identity and voting.

Blockchain offers strong security, traceability, and smart contracts, but it can use much energy, run slowly, and cost a lot. Its future looks bright with AI and IoT.


## PROMPT 3 Chain-of-Thought Prompting

### CHATGPT
Step 1: Basic Concept
Blockchain is a decentralized digital ledger that stores information and transactions across multiple computers without depending on a central authority.

Step 2: How Blockchain Works
Transactions are verified by network participants, grouped into blocks, and connected using cryptographic hashes to form a secure chain.

Step 3: Important Features
- Decentralization – No single authority controls the network.
- Transparency – Transactions can be verified.
- Security – Cryptography protects data.
- Immutability – Recorded information is difficult to change.
- Distributed Ledger – Data is shared across multiple computers.


Step 4: Applications
- Banking – Secure digital payments.
- Healthcare – Safe sharing of medical records.
- Education – Verification of academic certificates.
- Supply Chain – Tracking products and preventing fraud.
- Digital Identity – Secure identity management.
  
Step 5: Advantages and Future
Blockchain improves security, transparency, and reliability. Although it faces challenges such as high costs and slow processing, its integration with AI and IoT may create new opportunities across industries.


### GEMINI
1.Initiate a transaction:A user starts a digital action or transfer across the network.

2.Verify the transaction:Network nodes check the transaction against predefined rules to confirm it is valid.

3.Group into a block:Verified transactions are bundled together into a block with a timestamp and a cryptographic hash.

4.Reach network consensus:Nodes follow a consensus process to agree that the new block is legitimate.

5.Add to the chain:The approved block links onto the existing chain, making the record permanent and hard to modify.

### CLAUDE


Blockchain is a decentralized digital ledger that stores information securely across many computers, called nodes. Data is saved in blocks, and each block contains transaction details, a timestamp, and a hash. Every block links to the previous one, forming a chain.

How it works: a user starts a transaction, the network verifies it, and it is added to a block. The network approves the block through consensus, and the block joins the chain. Once recorded, data is very hard to change.

Main features: decentralization, transparency, cryptographic security, immutability, and distributed ledgers.

Applications: banks use it for secure payments, hospitals for sharing medical records, companies for tracking products, and schools for verifying certificates. It also supports digital identity and voting.

Blockchain offers security, traceability, and smart contracts, but it can use much energy, run slowly, and cost a lot. Its future looks bright with AI and IoT.

### PROMPT 4  -  ROLE BASED PROMPTING

### CHATGPT
Blockchain is a decentralized technology that securely stores and shares digital information through connected blocks. Its key features include security, transparency, and immutability. It is widely used in banking, healthcare, education, and supply chain management. Despite some limitations, blockchain has great potential to improve future digital systems.
### GEMINI
Think of blockchain as a shared database distributed across independent computers, or **nodes**, rather than one central server. Verified transactions bundle into **blocks** linked by cryptographic **hashes** and approved via network **consensus**. Once recorded, data is nearly impossible to alter, powering banking, healthcare, supply chains, and credential verification.
### CLAUDE
Blockchain is a decentralized digital ledger that records transactions in linked blocks across many computers called nodes. Each block holds a timestamp and a hash, and the network approves it through consensus, making data hard to change. It is used in banking, healthcare, supply chains, and education. Its main challenges are energy use, speed, and cost.

## OUTUPUT

| Platform | Zero-shot | Few-shot | CoT | Role | Overall |
| -------- | --------- | -------- | --- | ---- | ------- |
| Claude   | 9.1       | 9.1      | 8.8 | 9.3  | 9.1     |
| ChatGPT  | 8.9       | 8.9      | 9.0 | 8.9  | 8.9     |
| Gemini   | 8.8       | 8.2      | 9.1 | 9.0  | 8.8     |


| Constraint      | ChatGPT | Gemini | Claude | Best    |
| --------------- | ------- | ------ | ------ | ------- |
| Accuracy        | 8.75    | 8.9    | 9.4    | Claude  |
| Coherence       | 9.1     | 8.9    | 9.25   | Claude  |
| Simplicity      | 9.0     | 8.75   | 8.75   | ChatGPT |
| Speed           | 8.75    | 8.75   | 8.9    | Claude  |
| User Experience | 9.0     | 8.6    | 9.1    | Claude  |
| Overall average | 8.9     | 8.8    | 9.1    | Claude  |

## CONCLUSION

Claude is the best overall. It's strongest in accuracy and coherence, but its few-shot and CoT outputs are a bit long and look alike.

ChatGPT is the most consistent and the simplest to read. Its outputs are beginner-friendly, but a few are generic.

Gemini is the weakest overall, mainly because its few-shot output is too dense. It does well on CoT and role-based prompts, where it gives clean process steps and a good analogy.

## RESULT
Role-Based Prompting + Claude gives the best summary, with an average of 9.3/10. Marks are out of 10. They are my own judgement of the outputs you pasted, and I didn't run any timing tests. Speed is estimated from how short and direct each output is.
