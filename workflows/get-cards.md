---
description: get last deck results from th cards
---

<!-- 1️⃣ Ask cardecide for the most-recent session -->
<tool_call>
  <mcp>cardecide</mcp>
  <tool_name>mcp1_list_active_sessions</tool_name>
</tool_call>

<!-- 2️⃣ Pick the first (latest) session from that list and feed it below -->
<tool_call>
  <mcp>cardecide</mcp>
  <tool_name>receive_triaged_results</tool_name>
  <parameters>
    <sessionId><![CDATA[{latest_session_id}]]></sessionId>
  </parameters>
</tool_call>