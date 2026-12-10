# Morning market brief: fixed format (the same every day)

This file is the fallback spec for the "morning-market-brief" skill. Whoever writes the brief (the scheduled task, or Claude on request) must follow it exactly, so the dashboard card and the later analysis always see the same fields.

## Output
Write ONE JSON file twice, in the algo_panel folder:
1. `morning_brief.json` (the dashboard card reads this; overwritten every day)
2. `briefs/YYYY-MM-DD.json` (history; never overwritten, used for the Stage 2 analysis)

## Fields (all required, keys exactly as written)
- `date`: IST date, YYYY-MM-DD (must be today's IST date: the bot ignores any other date)
- `generated_at`: e.g. "08:05 IST"
- `bias`: "up" | "down" | "neutral"
- `confidence`: "low" | "medium" | "high"
- `score`: integer, the sum of the checklist below
- `headline`: one line, max 110 characters
- `reasons`: 3 to 5 short strings, strongest first, include the one or two that argue against the bias
- `cues`: object with these keys: gift_nifty, us_close, fed, asia, brent_crude, usd_inr, fii_dii_prev_day, india_vix, nifty_range (value "not found" if a cue cannot be sourced; never guess)
- `event_flag`: true on a major-event day (Fed/RBI decision or reaction day, budget, election result, big index expiry plus a macro event, war/geopolitical shock), else false
- `events_today`: list of strings (empty list if none)
- `watch`: 1 to 3 levels or things to watch
- `sources`: list of {title, url}, 3 to 6 entries, only pages actually read

## Scoring checklist (decides `bias`, so two different days are judged the same way)
Each line scores +1, 0 or -1 for the Indian market today, using information available BEFORE 09:15 IST:
1. GIFT Nifty vs Nifty's last close: above +0.25% = +1, below -0.25% = -1, else 0
2. US close (S&P 500 and Nasdaq average): +0.4% or more = +1, -0.4% or less = -1, else 0
3. Asia at the time of writing (Nikkei, Kospi, Hang Seng): most up = +1, most down = -1, else 0
4. Brent crude change: down 1.5% or more = +1, up 1.5% or more = -1, else 0
5. FII net flow on the previous day: net buy above Rs 1,000 cr = +1, net sell below -1,000 cr = -1, else 0 (mention DII flow in the reasons, but it does not score)
6. Event or news tone (Fed/RBI outcome, major news): clearly supportive = +1, clearly hostile (for example a hawkish surprise) = -1, else 0
7. India VIX: fell more than 3% on the day = +1, rose more than 3% = -1, else 0 (0 if not found)
Total: +2 or more = "up", -2 or less = "down", otherwise "neutral".
Confidence: "high" if |score| >= 4 and no scored line points the other way; "medium" if |score| is 3, or 4 with one line against; otherwise "low".

## Rules
- Use web search for every cue; cite what was read. Never invent a number: write "not found".
- The brief is a forecast for context only. The bot records it next to each trade and does NOT trade on it.
- If run after 09:15 IST, use only pre-open information and say "(late)" in `generated_at`.
- No market holiday or weekend: skip the day. On an NSE holiday write nothing.
- Never touch any other file in the folder and never ask for or write a broker token.
