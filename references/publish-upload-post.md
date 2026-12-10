# Publish to social platforms: finished film → TikTok / Instagram / YouTube / LinkedIn / X …

Post the delivered MP4 in one go to TikTok, Instagram (Reels or Stories), YouTube (including Shorts),
LinkedIn, Facebook, X, Threads, Pinterest and Bluesky, either immediately or on a schedule.
The script is `publish/upload_post.py`, which works through the [Upload-Post](https://upload-post.com) API and
uses only the Python standard library (no venv / pip needed).

**When to trigger**: only when the user **proactively asks** to post the film to social platforms (for example "post it to
TikTok and YouTube for me"). It is not a 4th recommendation beyond the delivery wrap-up 1-2-3, so do not push it proactively.
Publishing is public and hard to undo, so **the user must first confirm the caption and the platform list** before anything is actually posted.

> **Note**: Upload-Post is a third-party hosted service. The free tier allows 10 uploads per month and covers all the platforms above except
> TikTok (TikTok needs a paid tier). This flow goes online only if the user has configured their own API key.

## 1. One-time setup (done by the user)

1. Sign up at https://upload-post.com, create a profile, and connect the social accounts to post to this profile.
2. Create an API key in the dashboard.
3. Set the environment variables (or put them in the user's own shell config):

```bash
export UPLOAD_POST_API_KEY=...
export UPLOAD_POST_USER=<profile name>
```

When either variable is missing, tell the user the three steps above, stop and wait, and do not try to publish.

## 2. Choose the file and prepare the caption

- **File**: use the delivered film. A film with BGM has two versions (with BGM / without BGM), and by default post
  the **with-BGM version**; follow the user if they ask otherwise.
- **Aspect ratio**: TikTok, Reels and Shorts need vertical 9:16. When the film is landscape 16:9, tell the user honestly
  (these platforms add black bars or crop), and suggest posting to YouTube / LinkedIn / X / Facebook instead, or rendering
  a separate vertical version.
- **Caption `--title`**: on TikTok / Instagram / X / Threads this is the body text, so write it as a social caption
  (one hook line + 2–4 hashtags), not as a YouTube title. When YouTube is included, keep it ≤100 characters.
  If the user agreed to mention the author in item 1 of the delivery wrap-up, put that line in the caption.
- **Long description `--description`**: used by YouTube / LinkedIn / Facebook / Pinterest.
- **AI disclosure `--ai-generated`**: ask the user whether to label AI-generated content. The film is rendered by the agent as code,
  and generally does not count as "realistic synthetic imagery", so by default it is not labeled; when AI-generated visuals or an AI voiceover were used, labeling is recommended.

Put "caption + description + platform list + schedule (if any) + each platform's privacy settings" in front of the user, and move on to the next step
**only after explicit confirmation**.

## 3. Dry-run first (no publishing)

```bash
python3 publish/upload_post.py --video out/promo.mp4 --title "<caption>" \
  --description "<long description>" --platforms tiktok,instagram,youtube --dry-run --json-out
```

Check the output: `authOk` is `true`; a non-empty `missingPlatforms` means those platforms are not connected to the profile and
will be skipped, so tell the user to connect them in the dashboard, or remove them from the list.

## 4. Publish

Rerun without `--dry-run`. The script waits for each platform's result (up to 10 minutes by default) and prints a link or an error per platform.

- **Run each publish command only once.** Whether it times out, loses the network, errors, or returns `status: "unknown"`, **do not
  rerun the publish command**; a rerun generates a new request_id, and the same video would be posted twice. Only query:
  `python3 publish/upload_post.py --status <requestId> --json-out`
- How the script distinguishes: only **400 / 401 / 403 / 422** (clear rejection before the server accepted it) count as failure, in which case
  nothing was sent out, and it can be sent again after fixing the parameters. 5xx, gateway errors, timeouts, lost network, and a 2xx with no valid
  JSON are all "uncertain", and the video may already have been accepted. The script automatically queries with the same request_id: if it finds the result, it
  continues as usual; if it still cannot confirm, it outputs `status: "unknown"` (exit code 2), the `requestId` and the
  `statusCommand`, along with `doNotRerun: true`.
- The script prints the `request_id` and the matching `--status` command to stderr **before sending**. If the process is
  interrupted midway, use that command to query, and do not rerun the publish.
- Scheduled publishing (`--schedule 2026-10-01T09:00:00 --timezone Asia/Shanghai`) returns immediately with
  `jobId` + `requestId` and a `statusCommand`. A scheduled job is queried by **`jobId`**:
  `python3 publish/upload_post.py --status <jobId> --json-out` (the `statusCommand` in the output
  is exactly this command).

## 5. Report to the user

One line per platform: the link, or the reason.

| Platform result | Meaning |
|---|---|
| `completed` + `url` | Published. A private post has no public link: YouTube still gives a link the owner can view, and other platforms give `postId` + `note` |
| `skipped` | The profile does not have this platform connected, nothing was sent |
| `failed` / `retryable` | `error` is the reason given by the platform (for example the account authorization expired, reconnect it in the dashboard); `retryable` is retried automatically by the server |
| TikTok `inbox: true` | TikTok put the video in drafts, and the user has to tap publish in the TikTok app |
| Overall `status: "unknown"` | It cannot be confirmed whether it was accepted. Tell the user the `requestId` as is and query later with `statusCommand`; **do not rerun the publish command** |

## 6. Parameter quick reference

| Parameter | Description |
|---|---|
| `--video` / `--title` | Path of the film / the caption shared by all platforms |
| `--description` / `--description-file` | Long description |
| `--platforms` | `tiktok,instagram,youtube,linkedin,facebook,x,threads,pinterest,bluesky` (aliases `twitter` `reels` `shorts`) |
| `--user` | Profile name, defaults to `$UPLOAD_POST_USER` |
| `--schedule` + `--timezone` | Scheduled publishing (≤365 days), IANA time zone, defaults to UTC |
| `--first-comment` | Automatically post a first comment after publishing |
| `--ai-generated` | AI-generated content disclosure (TikTok / Instagram / YouTube / X) |
| `--thumbnail` | Custom cover (YouTube, LinkedIn) |
| `--youtube-privacy` | `private` (default) / `unlisted` / `public` |
| `--tags` | YouTube tags, comma-separated |
| `--tiktok-privacy` / `--tiktok-draft` | TikTok privacy (defaults to the account setting) / save as draft only |
| `--instagram-story` | Post to Stories instead of Reels |
| `--facebook-page-id` / `--linkedin-page-id` | Specify the Facebook page / publish as a LinkedIn company page |
| `--pinterest-board` | Required for Pinterest |
| `--status ID` | Query an earlier publish: use the request_id for immediate posts and the job_id for scheduled ones |
| `--dry-run` / `--json-out` | Validate only without publishing / output a single line of JSON |

Error types (`errorType`): `auth` (key missing or wrong), `validation` (bad parameters, or none of the selected platforms is connected),
`forbidden` (the plan does not support it, such as posting to TikTok on the free tier), `quota` (rate or plan limit), `http` (network / server side).

Offline unit tests: `python3 -m unittest publish/test_upload_post.py -v`
