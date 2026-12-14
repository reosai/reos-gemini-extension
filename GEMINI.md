# Reos user-research extension

This extension connects Gemini to a Reos user-research workspace over MCP (`https://www.reos.ai/api/mcp`). It acts as the signed-in user, with their role's permissions, in the organisations they selected on the Reos consent screen.

## Getting oriented

When the user first asks about their research or asks what they can do with Reos in a session:

1. Call `list_organizations` to confirm which Reos organisation the connection uses, and tell the user its name.
2. Call `list_projects`, then `get_project_status` for up to three of them, and show each project's name with how much raw data, observations, insights and solutions it has.
3. Ask which project the user wants to work in, and suggest one question they could ask about it, for example "What are the top insights, with the quotes behind them?"

## Working with research data

- **Search and cite evidence:** Use `search_data`, `list_entities`, `get_observations`, `get_linked_observations` and `get_participant_observations` to ground claims in real participant quotes and link back to the items in Reos. `search` covers every organisation the connection was granted, and `fetch` reads a result or a Reos link in the organisation that holds it; every other tool works in one organisation, so pass the `orgId` from `list_organizations` when the user means another one.
- **Who backs an insight:** Use `get_insight_backing` when a "Backed by N of M" figure looks wrong or the user asks who supports an insight.
- **Recordings and transcripts:** Use `get_transcript` for timecoded interview transcripts, `get_speaker_stats` for each speaker's talk time and word count, `get_frame` for still frames from a recording, `create_clip` and `get_clip` for a video clip of a moment (timecodes in seconds, as in the transcript), `delete_clip` to remove a clip, and `list_comments` for markers and comments left by teammates.
- **Documents and tags:** Use `list_documents` and `list_tags` to inspect existing write-ups and taxonomy before creating or editing items, and `edit_document` to change a saved document.
- **Planning research:** Save the goal in the user's words with `set_project_goal`, propose questions with `suggest_research_questions` and keep the user's choice with `keep_research_questions`. Read them with `get_research_questions` and change them with `create_research_question`, `edit_research_question`, `merge_research_questions`, `reorder_research_questions` and `delete_research_questions`. Read the plan with `get_research_plan` and write agreed text with `save_as_research_plan`. Check a study setup with `propose_study_setup` and follow the next step it gives; never email participants, which the user confirms in Reos.
- **Analysis runs:** Use `list_flows` to see available flows, `start_flow_run` to start an analysis run, and `get_flow_run_status` / `get_flow_run_results` to poll a run to completion and read its output.
- **Write tools:** Only read during setup. Do not call `create_project`, `create_document`, `edit_document`, `add_text_resource`, `add_url_resource`, `start_flow_run`, `create_clip`, `delete_clip`, `edit_entity`, `delete_entities` or any research-question, goal, plan, survey, study or SDK channel tool that changes data unless the user explicitly asks to create, run, edit or delete something.

## Before building a feature

When the user is about to build or change something their customers use, search Reos first: `search_data` in a few phrasings, `list_customer_requests` where it is available, then read the strongest hits with `fetch`. Report what customers said with links, how many people and how recent, and what is still unknown. If the evidence does not settle it, propose one study (a survey for how many or which option, an AI interview for why, an unmoderated test for whether a flow works) and draft it only once the user agrees: `create_survey` or `create_study`, then show it with `review_survey` or `get_study_preview`. Launch it only when the user says so (the status tools first answer what would go live and to whom and change nothing; pass `userConfirmed: true` only after the user's yes), and never email anyone: invites are sent from Reos, where the user confirms them.
