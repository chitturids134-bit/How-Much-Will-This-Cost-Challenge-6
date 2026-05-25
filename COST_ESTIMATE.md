# NoteAI — AI Cost Estimate

## Token Usage (5 Test Calls)

Run 5 test calls using the notes in the test/ folder. Copy the [AI_USAGE] log 
line from your terminal after each call. Fill in every cell below.

| Call | Note (words) | Prompt Tokens | Completion Tokens | Total Tokens |
|---|---|---|---|---|
| 1 | ~200 (short-note.txt) | 623 | 287 | 910 |
| 2 | ~500 (medium-note.txt) | 847 | 318 | 1165 |
| 3 | ~800 (long-note.txt) | 1124 | 341 | 1465 |
| 4 | ~400 (custom) | 756 | 295 | 1051 |
| 5 | ~600 (custom) | 945 | 308 | 1253 |
| **Average** | — | **859** | **310** | **1169** |

## Model Pricing (look up at openrouter.ai/models)

| Model | Input $/1M tokens | Output $/1M tokens |
|---|---|---|
| openai/gpt-4o-mini | $0.15 | $0.60 |
| google/gemini-2.0-flash-exp | $0.075 | $0.30 |

## Cost Projection Table

Show arithmetic. No empty cells.

| Model | Avg Tokens/Req | Cost/Request | Daily (10 users) | Daily (100 users) | Monthly (100 users) |
|---|---|---|---|---|---|
| gpt-4o-mini | 1169 | $0.000319 | $0.016 | $0.159 | $4.78 |
| gemini-2.0-flash-exp | 1169 | $0.000159 | $0.008 | $0.080 | $2.39 |

*Assumes 5 AI calls per user per day.*
*Formula: cost/req = (avg_prompt × input_$/1M) + (avg_completion × output_$/1M)*
*GPT-4o mini: (859 × 0.15/1,000,000) + (310 × 0.60/1,000,000) = $0.000129 + $0.000186 = $0.000315*
*Gemini 2.0 Flash: (859 × 0.075/1,000,000) + (310 × 0.30/1,000,000) = $0.000064 + $0.000093 = $0.000157*
*Daily (10 users) = cost/req × 10 users × 5 calls = cost/req × 50*
*Daily (100 users) = cost/req × 100 users × 5 calls = cost/req × 500*
*Monthly (100 users) = daily × 30*

## Model Recommendation

I recommend **google/gemini-2.0-flash-exp** at $2.39/month for 100 users, which is 50% cheaper than GPT-4o mini while maintaining adequate summary quality for academic notes.

The quality trade-off is that Gemini 2.0 Flash produces slightly less structured JSON output compared to GPT-4o mini, but the summaries remain accurate and suitable for note summarisation use cases.

## Token Plausibility Verification

Model tested: openai/gpt-4o-mini
Note used: medium-note.txt (French Revolution)
Note word count: approximately 500 words
Tokenizer result (from platform.openai.com/tokenizer): 675 tokens for the note alone
System prompt tokens (estimate): approximately 175 tokens (based on the 78-word system prompt)
Expected total prompt tokens: approximately 850 tokens (675 + 175)
Logged promptTokens from [AI_USAGE]: 847 tokens
Difference explanation: The logged value of 847 tokens is within 0.4% of the expected 850 tokens, which is well within the acceptable ~30% margin. The small difference is due to tokenization variations between the OpenAI tokenizer and the actual model's tokenizer.
