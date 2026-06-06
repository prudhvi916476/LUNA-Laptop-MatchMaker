# LUNA - Laptop Matchmaker Architecture Flow

This document details the system design, component structure, and sequence execution flow for **LUNA**, an interactive, style-conscious laptop matchmaker agent.

## Architecture Diagram

The flowchart below visualizes how the Streamlit frontend, local session state, and the Google Gemini API with Google Search grounding interact.

```mermaid
graph TD
    %% Core Blocks
    User([User]) <--> UI[Streamlit Frontend]
    UI -->|Render History| HistoryStore[st.session_state.messages]
    UI -->|Submit Prompt| InputController[User Input Handler]
    
    %% Style Injection Engine
    subgraph UI Animation Controller
        Placeholder[thinking_animation_placeholder]
        ActiveCSS[Active Thinking CSS: Scaling + Glow]
        NormalCSS[Normal State CSS]
    end
    
    InputController -->|Trigger Processing| ActiveCSS
    ActiveCSS -->|Inject Style| UI
    
    %% API & Inference System
    subgraph Gemini API Pipeline
        GeminiSDK[Google GenAI SDK]
        LLM[Gemini 2.5 Flash]
        SystemPrompt[System Instructions]
        WebTool[Google Search Tool Tool.GoogleSearch]
    end
    
    InputController -->|Format Last 6 Messages| GeminiSDK
    GeminiSDK -->|Assemble History + Instructions| LLM
    SystemPrompt -.-> LLM
    WebTool <-->|Grounding Search Queries| LLM
    
    %% Streaming & Rendering
    LLM -->|Stream Chunk Response| StreamHandler[st.write_stream]
    StreamHandler -->|Render Text Real-time| UI
    
    %% Finalize & Cleanup
    StreamHandler -->|Save to History| HistoryStore
    StreamHandler -->|On Complete/Error| NormalCSS
    NormalCSS -->|Clear CSS Overlay| Placeholder
    
    %% Styling
    style UI fill:#2d1b4e,stroke:#7c3aed,stroke-width:2px,color:#fff
    style LLM fill:#5b1137,stroke:#ec4899,stroke-width:2px,color:#fff
    style WebTool fill:#113a47,stroke:#00d2ff,stroke-width:2px,color:#fff
    style ActiveCSS fill:#3f1437,stroke:#ff007f,stroke-width:1px,color:#fff
```

---

## Detailed Step-by-Step Execution

Below is the procedural lifecycle of a user query inside LUNA:

| Step | Component | Phase | Action / Data Flow Description |
|:---|:---|:---|:---|
| **1** | **Streamlit UI Initialization** | Setup | Streamlit configures the page (icons, layout, sidebar). It reads the background image `bh.jpg` as base64 and injects the base premium CSS variables (custom scrollbars, glassmorphic headers, chat bubble tails, and historical activity cards). |
| **2** | **Google GenAI Config** | Setup | Configures `google.generativeai` with the provided Gemini API key. Initializes standard greeting messages in `st.session_state.messages`. |
| **3** | **Input Capture** | User Interaction | The user inputs a laptop query in the `st.chat_input` box, which gets appended to the UI message history. |
| **4** | **Animation Trigger** | UI Feedback | A placeholder (`thinking_animation_placeholder`) injects temporary CSS overrides to scale LUNA's header logo (`.glass-header-wrapper`) and trigger a fast, colorful glowing animation indicating background computation. |
| **5** | **Context Formulation** | Pipeline Preparation | Prepares the `system_instruction` prompt directing LUNA to act as a style-conscious tech expert, verify all pricing in INR, and forbid fabricated URLs. Trims history to the **last 6 messages** for context. |
| **6** | **Search Tool Binding** | Model Setup | Instantiates `genai.GenerativeModel` targeting `gemini-2.5-flash` with the search tool enabled: `genai.protos.Tool(google_search=genai.protos.Tool.GoogleSearch())`. |
| **7** | **Inference & Grounding** | API Query | Gemini automatically calls Google Search to find current laptop models, specs, and local Indian pricing to ground its responses. |
| **8** | **Output Streaming** | Render Output | Streams the text chunks back using `st.write_stream`, rendering the typing response character by character. |
| **9** | **History Commit** | State Management | Commits the full AI response text into `st.session_state.messages`. |
| **10** | **Animation Cleanup** | Cleanup | The `finally` block executes, calling `.empty()` on the animation placeholder. This deletes the pulsing CSS override, reverting the logo back to its normal, static state. |

---

## Sequence Execution Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Streamlit UI
    participant Place as CSS Placeholder
    participant SDK as GenAI SDK / History
    participant LLM as Gemini 2.5 (Flash)
    participant Search as Google Search Engine
    
    User->>UI: Types query in input box
    UI->>UI: Append query to messages history
    UI->>Place: Inject thinking CSS (Fast glow + Scale up)
    Place-->>UI: Logo animates state change
    
    UI->>SDK: Extract last 6 messages + instructions
    UI->>LLM: generate_content(history, stream=True) with GoogleSearch Tool
    
    loop API Grounding Check
        LLM->>Search: Queries latest pricing/specs
        Search-->>LLM: Returns verified web search results
    end
    
    loop Stream Yield
        LLM->>UI: Yield chunks of response text
        UI->>UI: Render live text via st.write_stream()
    end
    
    UI->>SDK: Save full response to messages list
    UI->>Place: empty() (Nuke temporary CSS)
    Place-->>UI: Logo scales down to resting state
    UI-->>User: Complete response visible
```

---

## Technical Highlights

1. **State-Driven Animation Hooks**:
   By using `st.empty()` and inserting CSS properties dynamically in a `try...finally` block, the app achieves clean status transitions without blocking UI updates or introducing lagging widgets.
2. **Native Google Grounding (Search)**:
   The model does not rely on a static/outdated dataset for computer hardware. Using `google_search` tools inside the Gemini SDK, it retrieves live, current market pricing in Indian Rupees (₹).
3. **No-Link Hallucination Constraint**:
   LUNA is strictly instructed not to make up URLs, eliminating dead links or phishing domains that generative models occasionally construct.
