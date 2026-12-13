# IT Support Assistant Workflow Architecture

```mermaid
flowchart TD
    User[Employee / IT Admin] --> UI[Streamlit app]
    UI --> Identity[Employee ID lookup]
    Identity -->|verified user and message| Router[Request router]

    UI -. conversation thread_id .-> Checkpoint[(LangGraph SQLite checkpoints)]
    Router -. state and messages .-> Checkpoint

    Router --> InputCheck{Input guardrail}
    InputCheck -->|blocked| Blocked[Blocked response]
    InputCheck -->|allowed| Pending{Ticket confirmation pending?}
    Pending -->|no| Scope[Scope classifier]
    Pending -->|yes| Confirm{Yes, no, or unclear?}
    Confirm -->|yes| Create[Revalidate and create ticket]
    Confirm -->|no| Cancel[Cancel ticket]
    Confirm -->|unclear| Clarify[Ask for yes or no]

    Scope -->|out of scope| Fixed[Fixed out-of-scope response]
    Scope -->|IT support, ticket, or smalltalk| Agent[LLM agent]
    Agent -->|IT support; search not yet run| KBSearch[Force knowledge_search]
    Agent -->|other tool call| ToolCall[Selected ticket or knowledge tool]
    Agent -->|final answer| OutputCheck[Output grounding and safety checks]

    KBSearch --> Tools[Tool execution]
    ToolCall --> Tools
    Tools -->|knowledge_search| RAG[Hybrid retrieval]
    Docs[(Knowledge-base documents)] -->|indexed| Index[(FAISS + BM25 indexes)]
    Index -->|search results| RAG
    RAG -->|retrieved context and sources| ToolResults[Process tool results]
    Tools -->|ticket tools| SupportDB[(Support SQLite database)]
    SupportDB -->|tool result| ToolResults
    ToolResults -->|prepared ticket ready| Preview[Ticket preview and confirmation request]
    ToolResults -->|other result| Agent

    Preview --> UI
    OutputCheck -->|final response| UI
    Blocked --> UI
    Fixed --> UI
    Create --> SupportDB
    Create --> UI
    Cancel --> UI
    Clarify --> UI

    Identity --> SupportDB
    SupportDB --- Employees[(Employees)]
    SupportDB --- Tickets[(Tickets and status history)]
```

## Flow notes

- Employee ID lookup determines the user's identity and role before chat requests are sent to the graph.
- The router checks input and handles the next reply when a ticket confirmation is pending.
- Normal requests are classified; out-of-scope requests get a fixed response, while other requests reach the agent.
- IT support questions force a knowledge-base search before the agent can answer. Other requests may invoke the relevant ticket or knowledge tool.
- Tool results return to the agent, except a successfully prepared ticket, which is previewed and requires an explicit yes/no reply.
- Confirmed ticket creation is revalidated and written by the graph to the support database. The LangGraph checkpointer separately persists conversation state by `thread_id`.
- Long-term user memory is not part of this workflow.
