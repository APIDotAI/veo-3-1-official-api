# Veo 3.1 Official cURL Quickstart

## What this example shows

This example shows how to submit a Veo 3.1 Official generation task through APIDot, store the returned `task_id`, and poll the shared status endpoint for the result.

## When to use it

Use this example when you need a server-side cURL quickstart in a product backend, prototype, or media workflow. For production apps, submit the task from your backend, persist `task_id`, and add webhooks after your callback receiver is deployed.

## Requirements

- An APIDot account.
- An APIDot API key stored server-side.
- `curl` installed locally.
- A backend or terminal environment that does not expose API keys to browser code.

## Environment variables

Use placeholders only. Do not commit real credentials.

```env
APIDOT_API_KEY=YOUR_API_KEY_HERE
```

## How to run

Add `callback_url` only when you have a real webhook receiver. See the [webhooks docs](https://apidot.ai/docs/webhooks) for the production callback flow.

```bash
export APIDOT_API_KEY="YOUR_API_KEY_HERE"

curl --fail-with-body --request POST \
  --url https://api.apidot.ai/api/generate/submit \
  --header "Authorization: Bearer $APIDOT_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "veo3.1-fast-official",
  "input": {
    "prompt": "A cinematic product launch shot of a compact electric bike rolling through a rain-lit city street, slow tracking camera, realistic reflections, confident commercial pacing.",
    "duration": 8,
    "aspect_ratio": "16:9",
    "resolution": "1080p",
    "sound": true
  }
}'
```

Store the returned `data.task_id`, then poll status:

```bash
curl --fail-with-body --request GET \
  --url https://api.apidot.ai/api/generate/status/task-unified-example \
  --header "Authorization: Bearer $APIDOT_API_KEY"
```

## Request variants

### Fast Official text-to-video

```json
{
  "model": "veo3.1-fast-official",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "prompt": "A cinematic product launch shot of a compact electric bike rolling through a rain-lit city street, slow tracking camera, realistic reflections, confident commercial pacing.",
    "duration": 8,
    "aspect_ratio": "16:9",
    "resolution": "1080p",
    "sound": true
  }
}
```

### Lite Official image-to-video

```json
{
  "model": "veo3.1-lite-official",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "prompt": "Animate this product photo into a clean ecommerce teaser with a gentle camera push and soft studio lighting.",
    "duration": 8,
    "aspect_ratio": "auto",
    "resolution": "720p",
    "sound": false,
    "image_urls": [
      "https://your-domain.com/product.webp"
    ]
  }
}
```

### Lite Official first/last-frame

```json
{
  "model": "veo3.1-lite-official",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "prompt": "Start with the engineer standing at the entrance of the vertical farm aisle holding a tablet, then move smoothly down the hydroponic corridor as they crouch to inspect basil leaves near the final frame, clean morning light, realistic greenhouse motion, calm documentary pacing.",
    "duration": 8,
    "aspect_ratio": "auto",
    "resolution": "720p",
    "sound": true,
    "generation_type": "frame",
    "image_urls": [
      "https://your-domain.com/veo31-official-first-frame-start.png",
      "https://your-domain.com/veo31-official-first-frame-end.png"
    ]
  }
}
```

### Quality Official reference

```json
{
  "model": "veo3.1-quality-official",
  "callback_url": "https://your-domain.com/callback",
  "input": {
    "prompt": "Create an 8-second premium brand film that keeps the product shape and material language close to the reference images.",
    "duration": 8,
    "aspect_ratio": "16:9",
    "resolution": "1080p",
    "sound": true,
    "generation_type": "reference",
    "image_urls": [
      "https://your-domain.com/reference-1.webp",
      "https://your-domain.com/reference-2.webp",
      "https://your-domain.com/reference-3.webp"
    ]
  }
}
```

## Expected response

Submit response:

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "not_started",
    "created_time": "2026-07-04T10:00:00"
  }
}
```

Shortened status response:

```json
{
  "code": 200,
  "data": {
    "task_id": "task-unified-example",
    "status": "finished",
    "output": {
      "files": [
        {
          "file_url": "https://example.com/generated-video.mp4",
          "file_type": "video"
        }
      ]
    },
    "error_message": null
  }
}
```

## Production notes

- Store `data.task_id` before polling or waiting for a webhook.
- Keep APIDot API keys on the server side only.
- Poll at a moderate interval and avoid hot loops.
- Treat `finished` and `failed` as terminal states.
- Store selected model, request payload, user ID, and task ID together for support and retries.
- Use `callback_url` only after your webhook receiver can process duplicate callbacks idempotently.

## Common mistakes

- Committing a real API key or `.env` file.
- Calling APIDot directly from browser code.
- Losing the returned `task_id` before the task reaches a terminal state.
- Polling continuously without delay.
- Assuming every video model accepts the same duration, resolution, or aspect ratio fields.

## Related links

- Website: https://apidot.ai
- Docs: https://apidot.ai/docs
- Veo 3.1 Official docs: https://apidot.ai/docs/veo-3-1-official
- Video models: https://apidot.ai/models/video
- Quickstart: https://apidot.ai/docs/quickstart
- Webhooks: https://apidot.ai/docs/webhooks
- GitHub: https://github.com/APIDotAI
- Examples: https://github.com/APIDotAI/apidot-examples
- Related landing page: https://apidot.ai/models/veo-3-1-official
