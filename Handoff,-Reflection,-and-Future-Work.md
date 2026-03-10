## Future plans if time allows:\

Optimize for Tokens: To keep LLM use cost low, continue refining the HTML cleaning logic before sending it to OpenAI; don't send the whole DOM if a fragment will do. \

Security First: Before Chrome Web Store submission, prioritize the encryption of the localStorage where profile.json is mirrored. \

Runtime vs. Accuracy: Always keep the Heuristic Matcher as the first line of defense; only invoke the LLM when the confidence score of the heuristic match falls below a certain threshold. \

Emplement a Response Cache to store how users manually corrected the AI, allowing the system to learn specific field mappings for recurring platforms. \
