FrontlineOps Voice Copilot

Overview
FrontlineOps Voice Copilot is a voice and text operations dashboard built in Google Colab using Gemini (gemini-3.5-flash-lite), Colab kernel callbacks, and Base64-encoded JSON payloads. It supports SOP lookups, spare-part dispatch staging, Human-in-the-Loop (HITL) approvals, and safety compliance audits while keeping ticket and audit counts updated.

Key Features
- 1. SOP E-402: Checks troubleshooting steps and warranty coverage for Error E-402.
- 2. Stage Order: Stages spare-part dispatches such as 1 VALVE-X200 to the Hoskote plant.
- 3. Confirm HITL: Confirms dispatch execution and invoice generation.
- 4. Safety Audit: Logs lockout, zero pressure, and PPE checks and updates audit counts.
- Voice and Text Controls: Includes quick buttons, text input, Send/Enter submission, Speak toggle, and Stop Voice.

How It Works
1. The UI renders in Google Colab via HTML and JavaScript and calls notebook.handle_voice_ui through google.colab.kernel.invokeFunction.
2. The Python callback captures stdout and stderr, runs chat_turn, updates the enterprise state, and returns a Base64-encoded reply (reply_b64) with ticket and audit counts.
3. The browser decodes reply_b64 cleanly, avoiding JSON parsing errors caused by quotes, newlines, or extra logs.

How to Run in Google Colab
1. Clear sensitive outputs in Colab (Edit -> Clear all outputs) and save or download the .ipynb file.
2. Open the notebook in Google Colab and configure your Gemini API key using Colab Secrets or environment variables instead of hardcoding it.
3. Run the setup, state, callback, and UI cells in order.
4. Click the workflow buttons or type commands in the dashboard to test.

Sample Commands
- SOP check: Check SOP for Error E-402 and warranty coverage.
- Stage order: Stage dispatch of 1 VALVE-X200 to Hoskote plant for E-402.
- Confirm HITL: Yes I confirm, execute the dispatch and generate invoice.
- Safety audit: Lockout, zero pressure, PPE verified. Log safety audit for Hoskote.
