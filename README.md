# Smart Travel Research and Task Agent

A travel-domain research and productivity assistant built in **Google Colab** with **LangGraph**, **Groq**, **Tavily Search**, **Wikipedia**, and **SQLite**. The agent selects the tools needed for a request, executes them through a LangGraph workflow, and generates a response from the returned results.

## Project overview

The Smart Travel Research and Task Agent helps users research travel topics, understand destinations and tourism concepts, calculate trip-related figures, check dates and times across time zones, manage travel notes, and create sample itineraries.

### Required tools

| Tool | Implementation | Purpose |
|---|---|---|
| Tavily Search | Tavily Python client | Search recent travel and tourism news and return source URLs. |
| Wikipedia | Wikipedia / MediaWiki API via `requests` | Retrieve background information about destinations and travel concepts. |
| Calculator | Restricted Python AST evaluator | Perform arithmetic without using unrestricted `eval()`. |
| Date and Time | `datetime` and `zoneinfo` | Return the date, time, weekday, and days remaining in the month for a requested time zone. |
| Notes Manager | SQLite | Save, list, search, and delete travel notes. Saving and deleting require user approval. |
| Custom Travel Tool | `travel_itinerary_planner` | Generate a sample day-by-day itinerary from a destination, trip length, and interests. |

The notebook also includes a LangGraph planner, tool-execution node, conditional routing, final-response node, SQLite checkpoint memory, retry handling, and approval handling for note changes.

## Repository contents

```text
Smart_Travel_Research_and_Task_Agent/
├── Smart_Travel_Research_and_Task_Agent.ipynb
└── README.md
```

The notebook creates a project folder in Google Drive at:

```text
MyDrive/Smart_Travel_Research_Agent/
```

The notes database (`agent_notes.db`) and LangGraph checkpoint database (`agent_checkpoints.sqlite`) are stored in that folder when the relevant notebook cells are run.

## Requirements

- A Google account with access to Google Colab and Google Drive
- A Groq API key
- A Tavily API key
- Internet access while running the notebook

## Setup and installation

### 1. Open the notebook in Google Colab

Upload `Smart_Travel_Research_and_Task_Agent.ipynb` to [Google Colab](https://colab.research.google.com/) or open it from your GitHub repository.

### 2. Add API keys to Colab Secrets

In Colab, open the **Secrets** panel (key icon) and add these two secrets:

| Secret name | Value |
|---|---|
| `GROQ` | Your Groq API key |
| `TAVILY` | Your Tavily API key |

Enable notebook access for both secrets. Do not paste API keys into notebook cells or commit them to GitHub.

### 3. Install dependencies

Run the notebook's installation cell. The main packages are:

```bash
pip install -qU langgraph langchain-core langchain-groq tavily-python wikipedia langgraph-checkpoint-sqlite
```

The notebook also uses Python standard-library modules including `os`, `ast`, `operator`, `math`, `sqlite3`, `datetime`, `zoneinfo`, `json`, and `re`. It uses `requests` for the Wikipedia API and Colab-provided modules for Secrets and Google Drive.

### 4. Mount Google Drive

Run the Drive mounting cell and authorize access when prompted. The notebook creates the project folder automatically and stores the SQLite databases there.

### 5. Run notebook cells in order

Run the cells from top to bottom. This is important because later sections use functions, database connections, and graph objects created earlier.

## How to use the agent

The notebook includes individual tests for each tool and a LangGraph workflow. Use the provided test cells to verify the tools before running the full challenge.

Example prompts:

**Tavily Search**

- `Search for the latest travel and tourism news and include source links.`
- `Find recent news about sustainable tourism in Pakistan.`

**Wikipedia**

- `Explain sustainable tourism using Wikipedia.`
- `Give me background information about Istanbul.`

**Calculator**

- `Calculate the total trip cost if flights are 450, hotel is 300, food is 150, and transport is 100.`
- `If six people share a trip costing 2400, how much does each person pay?`

**Date and Time**

- `What is the current date and time in Asia/Karachi?`
- `Compare the current time in Pakistan and London.`
- `How many days are left until the end of this month?`

**Notes Manager**

- `Save a note titled Paris Trip with the plan to visit the Eiffel Tower and Louvre Museum.`
- `List all my saved travel notes.`
- `Search my notes for Paris.`
- `Delete note ID 1.`

The notebook's note functions require approval for saving and deleting. Follow the approval prompt or approval/resume test cells; do not assume a note was changed unless the tool reports success.

**Custom Travel Itinerary Planner**

- `Create a 5-day itinerary for Istanbul focused on history, food, and sightseeing.`
- `Plan a 3-day budget-friendly visit to Lahore.`

The custom itinerary tool creates general sample suggestions. It does not verify live opening hours, current safety conditions, transport schedules, visa rules, prices, or booking availability. Check current official sources before making travel arrangements.

## Required challenge scenario

The assignment requires the agent to complete the following tasks in one conversation:

> Search for the latest news in my field, explain the main concept using Wikipedia, calculate how many days are left until the end of this month, and save a summary to my notes.

For this travel-domain project, use this prompt in the notebook's challenge section:

```text
I am interested in the travel and tourism industry. Search the latest news
about sustainable tourism using Tavily and provide source links. Then use
Wikipedia to explain the main concept of sustainable tourism. Calculate how
many days are left until the end of the current month. Finally, combine the
search findings, Wikipedia explanation, and date calculation into a clear
summary and save it in my Notes Manager with the title 'Travel Industry Research'.
```

The challenge section gathers the research results, prepares a summary, asks for approval, saves the note, and then lists saved notes for verification. Confirm that all requested tools ran and that the final note appears in the Notes Manager.

## Architecture at a glance

```text
User request
    |
    v
LangGraph planner (Groq)
    |
    v
Select required tool(s)
    |
    v
Tool execution node
    |
    +--> Tavily Search
    +--> Wikipedia
    +--> Safe Calculator
    +--> Date and Time
    +--> SQLite Notes Manager
    +--> Custom Travel Itinerary Planner
    |
    v
Collect tool results
    |
    v
Groq final-response node
    |
    v
Answer to user
```

LangGraph conditional routing determines whether the workflow should execute another planned tool or generate the final response. SQLite is used for saved notes and, in the persistent-memory section, graph checkpoints associated with conversation thread IDs.

## Safety and design notes

- The calculator parses expressions into an AST and permits a limited set of numeric operators. It does not use unrestricted `eval()`.
- The notes database uses parameterized SQL queries.
- Saving and deleting notes are designed to require explicit user approval.
- The agent is instructed not to invent search results, links, prices, schedules, or travel requirements.
- Search results and travel rules can change. Verify important decisions using current official sources.
- Keep API keys in Colab Secrets. Never commit credentials or private database contents to the repository.

## Troubleshooting

- **Missing API key:** Check that the Colab Secrets are named exactly `GROQ` and `TAVILY`, and that notebook access is enabled.
- **Groq request error:** Confirm that the Groq key is valid and that the configured model is available to your account.
- **Tavily request error:** Confirm that the Tavily key is valid and that the runtime has internet access.
- **Import error:** Rerun the installation cell. If packages were installed after imports, restart the Colab runtime and run cells again from the beginning.
- **Timezone error:** Use a valid IANA time-zone name, such as `Asia/Karachi`, `Europe/London`, or `America/New_York`.
- **Notes not found:** Check the note ID or search keyword and confirm that the notebook is using the expected Google Drive project folder.
- **Checkpoint/resume issue:** Run the SQLite checkpoint setup cell before using workflow features that rely on persistent checkpoints. Use the same `thread_id` when continuing a conversation.

## Submission checklist

- [ ] Upload the notebook and this README to the GitHub repository.
- [ ] Confirm that API keys are not included in the repository.
- [ ] Run the notebook from the first cell to the last required test cell.
- [ ] Test each of the six required tools individually.
- [ ] Run the complete challenge scenario in one conversation.
- [ ] Verify the research summary was saved in SQLite Notes Manager.
- [ ] Add screenshots of successful tests to the assignment submission if requested by the instructor.

## Technologies

`Python` · `Google Colab` · `LangGraph` · `LangChain Core` · `Groq` · `Tavily` · `Wikipedia / MediaWiki API` · `SQLite`
