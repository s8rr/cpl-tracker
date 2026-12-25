# cpl-tracker

```bash
282/A 263/A 1/A 617/A 50/A 17/A 1/A
```
# How the Codeforces API part works

## Request

For each student, the checker sends:

```
GET https://codeforces.com/api/user.status?handle=USERNAME
```

No API key is needed, so only public data is returned.

## Response

The reply is JSON. On success, `status` is `OK` and `result` is a list of submissions. On failure, `status` is `FAILED` and `comment` gives the reason.

Fields the checker uses from each submission:

| Field | Used for |
|---|---|
| `id` | Submission link |
| `contestId` | Submission link |
| `problem.contestId`, `problem.index` | Matching a problem such as `4A` |
| `problem.rating` | Copy warnings |
| `verdict` | `OK` means accepted |
| `creationTimeSeconds` | Solve time (Unix seconds) |
| `programmingLanguage` | Language shown in results |

## Processing

1. Join `problem.contestId` and `problem.index`, and compare the result with each assigned problem.
2. If any match has the verdict `OK`, take the earliest one. It is **Solved**, or **Late** if it is after the deadline.
3. If there are matches but none are `OK`, it is **Tried, not solved**.
4. If there are no matches, it is **Not tried**.

## Rate limit

Codeforces allows one request every 2 seconds. The checker waits 2.1 seconds between students.
