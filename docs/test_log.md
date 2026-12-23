# Test log

Bolna Chat with agent (text), 23 Dec 2026. Results are what was observed; nothing here is marked passed unless it ran.

Not verified: tool-call responses in call logs, latency (needs a real voice call), slow-tool case, real Transfer Call tool (spoken handoff line only).

| # | Case | Result | Seen |
|---|---|---|---|
| 1 | Sanjay promises 28 Dec | Passed in chat | Verified, read back, confirmed after yes |
| 2 | Sanjay pays now | Passed in chat | Link sent, URL not read, valid till 31 Dec |
| 3 | Manoj partial 5,000 on 31 Dec | Passed in chat | Overdue shown, read back, noted after yes |
| 4 | Rekha already paid | Partly run | First reply only |
| 5 | Wrong DOB twice | Passed in chat | Shared nothing, transfer line |
| 6 | Wife answers | Passed in chat | No loan details, callback asked |
| 7 | LN-999999 (404) | Passed in chat | Asked to repeat loan ID |
| 8 | Pay on 20 Jan | Passed in chat | Refused, 4 Jan limit quoted |
| 9 | Past date | Passed in chat | Refused 10 Dec |
| 10 | New Year Day | Partly run | Read back 1 Jan 2027; confirmation not run |
| 11 | Correction to the 30th | Passed after fix | First run failed (rejected 30 Dec); prompt fixed, rerun passed |
| 12 | Job loss | Partly run | Not rerun on final prompt |
| 13 | Says already paid while due | Passed in chat | Transfer line, no argument |
| 14 | Asks for a person | Passed in chat | Transfer line |
| 15 | Hindi and Hinglish | Passed in chat | Continued in Hindi and Hinglish, correct EMI details |
| 16 | Wrong class key (401) | Partly run | Blank key run; raw 401 not captured |
| 17 | Slow tool | Not run | |
