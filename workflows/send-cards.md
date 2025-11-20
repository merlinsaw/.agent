---
description: Generates interactive cards from text for user feedback. Requires a deckTitle, sessionId, and text with numbered items. Each item becomes a swipeable card, enabling users to sort and prioritize ideas, suggestions, or tasks.
---

<!--
  A complete, reliable XML prompt to execute the 'create_cards_from_text' tool call.
  Replace the [PLACEHOLDER] content with your specific information.
-->
<instruction>Execute the following tool call with the specified parameters:</sinsruction>
<tool_call>
  <mcp>cardecide</mcp>
  <tool_name>create_cards_from_text</tool_name>
  <parameters>
    <deckTitle>[YOUR DECK TITLE HERE]</deckTitle>
    <sessionId>[A-UNIQUE-SESSION-ID-HERE]</sessionId>
    <text>
      <![CDATA[
**DECK TITLE: [YOUR DECK TITLE HERE]**

1.  **[ITEM 1 TITLE]**: [Item 1 description...]
2.  **[ITEM 2 TITLE]**: [Item 2 description...]
3.  **[ITEM 3 TITLE]**: [Item 3 description...]
4.  **[ITEM 4 TITLE]**: [Item 4 description...]
5.  **[ITEM 5 TITLE]**: [Item 5 description...]
6.  **[ITEM 6 TITLE]**: [Item 6 description...]
      ]]>
    </text>
  </parameters>

<note>if you are not provided with the parameters generate 6 crad</note>
</tool_call>