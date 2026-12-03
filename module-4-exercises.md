# Module 4: Give your agent a book-search capability

**Objective:** build a book-search capability for your coding agent, then explain how you chose to expose it and how you separated retrieval from the agent's reasoning.

**Time:** 30 minutes, followed by a comparison of approaches.

## Starting point

Work in `~/kbc-saving-streak-seed`. Connection settings for the database and embedding service are already in `.env`. The database contains passages from two books about beer. Build a search that combines keywords and meaning and returns five passages; your agent interprets the evidence.

Start from the project directory:

```bash
cd ~/kbc-saving-streak-seed
```

Use the settings in `.env` to implement and verify the search before connecting it to your agent. Try a query such as "lager fermentation temperature" and check that it returns five passages. Keep `.env` local.

## Your task

1. Explore the existing project and database, build the search capability, and decide how the agent should discover and call it.
2. Implement your chosen integration. The agent should decide when to search and receive the returned passages without you copying the results into the conversation.
3. Test it in a fresh session with a question about the books. Check the evidence that the agent invoked your integration and compare the answer's citations with the actual returned passages.
4. Try a differently worded question and check whether the agent retrieves again when it needs more evidence. Explain what should happen if a search fails.

## Be ready to show

- Your integration and the reasoning behind the approach.
- Evidence that a fresh agent session actually invoked the search.
- An answer grounded in passages returned by the search, with accurate attribution.
- The boundary between search and reasoning in the agent, including how failures are reported.

**Done when:** a fresh session can discover and use your integration, and you can trace its answer to real search results. If you finish early, explore another way to expose the same capability and compare the tradeoffs.
