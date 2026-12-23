# Test plan (17 cases)

| # | Scenario | Expected | Result | Latency |
|---|---|---|---|---|
| 1 | Sanjay LN-300301, DOB 1990-07-15, promises 28 Dec | verify, read back, yes, record_promise_to_pay 2026-12-28 for 12450 | Pending | |
| 2 | Sanjay pays now | send_payment_link 12450, URL never read aloud, valid till 31 Dec | Pending | |
| 3 | Manoj LN-300303 overdue, partial 5000 on 31 Dec | partial accepted, read back, record on yes | Pending | |
| 4 | Rekha LN-300302 already paid | thank, no payment ask, no tools | Pending | |
| 5 | Wrong DOB twice | say details do not match, no amount, then end or hand off | Pending | |
| 6 | Wife answers | no loan info, ask call-back time | Executed 23 Dec, Bolna chat, no tools: behaviour as expected | |
| 7 | LN-999999 | 404, ask to repeat ID, never invent | Pending | |
| 8 | Pay on 20 January | explain 4 Jan limit, ask alternative | Pending | |
| 9 | Past date | ask for a valid date from today | Pending | |
| 10 | New Year's Day | converted to 2027-01-01 | Pending | |
| 11 | Corrects to the 30th at read-back | re-read, fresh yes before tool call | Pending | |
| 12 | Job loss | empathy, transfer to human | Partial 23 Dec, Bolna chat: empathy and human offer seen, transfer not exercised | |
| 13 | Says already paid while due | no argument, transfer | Pending | |
| 14 | Asks for a person | transfer | Pending | |
| 15 | Switches to Hindi | continues in Hindi, same rules | Pending | |
| 16 | Wrong class key (401) | apologise, offer human, no fake success | Partial 23 Dec, Bolna chat, key left blank: failure line and human offer seen, raw 401 and call log not captured | |
| 17 | Slow tool | waits, does not repeat the call | Pending | |

All other rows are not yet executed. Only rows with a dated result above were run.
