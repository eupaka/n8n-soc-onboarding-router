Automated SOC Analyst Onboarding & Regional Access Router (n8n)

An end-to-end security operations (SecOps) and Identity & Access Management (IAM) automation workflow built in n8n. This workflow ingests raw new-hire records from Google Sheets, isolates incoming SOC Analysts, routes employees by geographic region, emails the Access Management team for immediate provisioning, and dispatches a downloadable CSV report of pending international hires to Telegram.

**The Problem Statement**
Manually sorting employee spreadsheets to identify security hires and determine regional system access slows down onboarding and introduces human error. This workflow automates candidate filtering, data minimization, and multi-channel notifications in seconds.

**Workflow Architecture**
<img width="1353" height="782" alt="image" src="https://github.com/user-attachments/assets/46e96384-f35c-47b7-9201-ca9d049c9029" />

**Pipeline Overview**
1.** Trigger & Data Ingestion:** Fetches raw employee records from a Google Sheets database.
2. **Role Filtering (Filter Node)**: Isolates rows where Profession matches SOC Analyst.
3. **Regional Routing (If Node):** Evaluates Country using OR logic (Nigeria OR United States) to split priority regions from other locations.
4. **Data Sanitization (Edit Fields Node)**: Strips extraneous metadata, retaining only First Name, Last Name, and Country.
5. **True Branch (Priority Regions — NG & US**):
	• Aggregation (Aggregate Node): Bundles matching hires into a single list (employees) to prevent duplicate alert fatigue.
	• Provisioning Alert (Gmail / Email Node): Sends one formatted summary email to the Access Management team.
6.** False Branch (Other Regions)**:
	• File Generation (Convert to File Node): Compiles remaining records into pending onboarding employees.csv.
	• Bot Dispatch (Telegram Node): Sends the .csv document directly to a designated Telegram chat/group for follow-up tracking.

**Step-by-Step Implementation**

**Step 1: Data Ingestion & Role Filtering**

A. Created data using gemini from google sheets on the web
<img width="681" height="866" alt="image" src="https://github.com/user-attachments/assets/b51280c4-f75e-43b3-bac2-1f9e46fd3fc0" />

B. Connected Google Sheets (Get row(s) in sheet) to ingest the employee directory, followed by a Filter node configured with case-insensitive matching on {{ $json.Profession }} to isolate SOC Analyst records.
<img width="1370" height="635" alt="image" src="https://github.com/user-attachments/assets/bb448344-bcbf-4dc7-a59e-fcd52af17551" />

C. After filing the parameters and clicking the execute button, the data populated.
<img width="1352" height="815" alt="image" src="https://github.com/user-attachments/assets/eed14b6e-34c2-48e4-bd5f-2b8b253adc5c" />

D. filtered for SOC Analysts employees 
<img width="1160" height="803" alt="image" src="https://github.com/user-attachments/assets/da7973ae-2ca8-48ce-a979-27f42e278ec1" />

**Step 2: Regional Conditional Routing**

A. Added an If node using OR logic to check whether {{ $json.Country }} equals Nigeria or United States.
<img width="1851" height="862" alt="image" src="https://github.com/user-attachments/assets/406db776-6af5-4d6c-9979-5eecb7e260b8" />

**Step 3: Data Hygiene (Field Mapping)
**
A. Applied Edit Fields (Set) nodes on both branches with Include Other Input Fields disabled so downstream teams only receive necessary identifiers (First Name, Last Name, and Country).
<img width="1851" height="779" alt="image" src="https://github.com/user-attachments/assets/e93ebc53-cfdc-4f17-b67a-245e31511c8b" />

**Step 4: True Branch — Aggregated Access Management Email
**
A. Used an Aggregate node (All Item Data Into a Single List) before the email step so the Access Management team receives a single, clean bulleted list of analysts requiring regional access.
<img width="1854" height="756" alt="image" src="https://github.com/user-attachments/assets/44ee94ff-3298-466e-b8f2-f42580a9ca85" />

B. Added the gmail node and filled in all necessary parameters.
<img width="1854" height="756" alt="image" src="https://github.com/user-attachments/assets/b763a8c8-4b45-43af-a599-dbd8d2228815" />

C. Executed and got the email.
<img width="931" height="334" alt="image" src="https://github.com/user-attachments/assets/f0f1b8f5-8498-4b12-9420-177ffe229de2" />

**Step 5: False Branch — CSV Export & Telegram Delivery**

A. Repeated step 3a using the Edit fields node for the false branch
<img width="1854" height="555" alt="image" src="https://github.com/user-attachments/assets/aa96be89-6999-4e2d-b0e1-c130db7a45b2" />

B. Converted remaining non-NG/US records into pending onboarding employees.csv using Convert to File (Convert to CSV) and routed the binary output (data) to a Telegram bot (Send Document).
<img width="1854" height="467" alt="image" src="https://github.com/user-attachments/assets/c88edf83-9d6c-41b1-b66f-df5d1113087c" />

C. Open Telegram, search for @BotFather, send /newbot, follow the prompts, and copy the HTTP API Token it gives you. 
<img width="1440" height="1312" alt="image" src="https://github.com/user-attachments/assets/074f2ac6-b357-4678-9005-be61b054141f" />
<img width="1440" height="1304" alt="image" src="https://github.com/user-attachments/assets/73a3c47d-3a82-46e8-bf88-cf1f7e20877a" />

D. Got ChatID from personal telegram account not the Bot ID. 
<img width="1298" height="814" alt="image" src="https://github.com/user-attachments/assets/6b0211f7-4967-425e-8ac8-4a1769399ead" />

E. Attached the telegram node on n8n, signed in my telegram account using token provided, filled in necessary parameters and executed step
<img width="1832" height="696" alt="image" src="https://github.com/user-attachments/assets/1020284a-7b0b-4333-a02c-7be29aa912da" />

F. got the message on telegram after step E executed. 
<img width="1940" height="1082" alt="image" src="https://github.com/user-attachments/assets/7d581609-ab68-4ce4-b0d3-c6a680a69fed" />

G. opened file downloaded in Numbers on Mac.
<img width="1940" height="584" alt="image" src="https://github.com/user-attachments/assets/fe603a79-67b5-4b09-bc65-58f01dd47d2d" />


**How to Use This Workflow**

1. Download the soc-onboarding-router.json file from this repository.
2. Open your n8n instance, create a new workflow, click the top-right menu (...), and select Import from File.
3. Connect your own Google Sheets, Email (Gmail/SMTP), and Telegram Bot credentials.
4. Update the Telegram Chat ID and recipient email address, then click Execute workflow.

**🔐 Security & Privacy Practices Applied**

• Data Minimization: Excluded unnecessary personal attributes (such as age and internal row numbers) before external transmission.
• Credential Hygiene: API tokens, OAuth credentials, and personal chat IDs were stripped prior to exporting the workflow .json.
