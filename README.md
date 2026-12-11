[![TikTok Media Scraper](https://github.com/oxylabs/tiktok-media-scraper/blob/main/TikTok-Media-Scraper-banner.png)](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

# Web API TikTok Media Scraper

A developer-friendly overview of the TikTok media scraper available in Oxylabs [Web API](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&groupid=877). Use this repository to understand what the scraper does, how a request flows from a TikTok video URL to a file in your storage bucket, and which parameters you can control.

> Part of the Oxylabs Web API family. See the main Web API repository: **[Web API repository](https://github.com/oxylabs/web-api)**

## Table of contents

- [How the Oxylabs TikTok media scraper works with Web API](#how-the-oxylabs-tiktok-media-scraper-works-with-web-api)
- [Code example](#code-example)
- [Request parameters](#request-parameters)
- [Output](#output)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contact us](#contact-us)


Oxylabs TikTok media scraper is a dedicated Web API endpoint that downloads a TikTok video from its URL and uploads it straight to your own storage bucket.
If you need to scrape TikTok videos at scale, the scraper takes care of the download and delivery. You send a TikTok video link and the destination for the file. You choose the video quality, and the result lands in your bucket, so there is no local download step to build and maintain.
In short, it works as a TikTok video scraper for the video files themselves, and as a TikTok video data scraper when you want the media to feed into your own pipelines, storage, or analysis tools.

**At a glance**

| | |
|---|---|
| Endpoint | `POST /v1/async/scrape/media` |
| Supported TikTok URL formats | `tiktok.com/@{user}/video/{id}`, `tiktok.com/embed/{id}`, `vm.tiktok.com/{id}`, `vt.tiktok.com/{id}` |
| Modes | `async`, `batch` |
| Delivery | Your storage bucket (`s3`, `s3_gzip`, `s3_compatible`, `gcs`, or `tos`) |
| Quality options | `best`, `worst`, or a resolution from `144` up to `4320` (8K) |
| Default TikTok quality | `720` |
| Limits | Max video length: 12 hours. Max download time: 1 hour |

### What makes this media scraper different

- **File delivery to your storage.** The video is uploaded to your bucket instead of being returned in the API response.
- **Quality control per request.** Pick `best`, `worst`, or a specific resolution, up to 8K.
- **Built for async and batch workflows.** Submit jobs, then get notified through a webhook when they finish.
- **Flexible URL input.** Standard video links, embed links, and short links (`vm.` and `vt.`) are accepted, with or without `http://`, `https://`, `www.`, or query strings.
- **Clear failure signals.** Videos that can't be downloaded fail with a media-specific error code (`11201`–`11304`).
- **One endpoint, more than TikTok.** The same `/media` endpoint also downloads videos from BiliBili. Web API also includes dedicated YouTube media scrapers. See the [media scrapers documentation](https://developers.oxylabs.io/api-reference/dedicated-scrapers/media-scrapers?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&groupid=877).

## How the Oxylabs TikTok media scraper works with Web API

The TikTok media scraper is one of the dedicated scrapers in Oxylabs Web API. The flow is short:

1. **Submit a job.** Send a `POST` request to `/v1/async/scrape/media` with a TikTok video URL and a `storage` object that tells Web API where to put the file.
2. **Web API downloads the video.** It fetches the video at the quality you requested (or the default of `720` for TikTok).
3. **The file is uploaded to your bucket.** Supported storage types are `s3`, `s3_gzip`, `s3_compatible`, `gcs`, and `tos`.
4. **You get notified.** If you set a `callback_url`, Web API sends the finished job to that webhook.

```
Your app ──POST /v1/async/scrape/media──▶ Web API ──download──▶ TikTok video
                                             │
                                             ├──upload──▶ Your storage bucket
                                             └──webhook──▶ Your callback_url
```

This endpoint supports **async** and **batch** modes. Since delivery goes to a storage bucket, `storage` is required and works in async mode only.

## Code example

Before you start, create a Web API instance in the [Oxylabs dashboard](https://dashboard.oxylabs.io/en/registration?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&groupid=877) and copy your API key. You can start for free.

#### cURL

```bash
curl -X POST "https://webapi.oxylabs.io/v1/async/scrape/media" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://www.tiktok.com/@username/video/1234567890123456789",
    "storage": {
      "type": "s3",
      "url": "bucket-name/folder/"
    },
    "video_quality": "720",
    "callback_url": "https://your-server.example.com/callback"
  }'
```

#### Python

```python
import requests

payload = {
    "url": "https://www.tiktok.com/@username/video/1234567890123456789",
    "storage": {
        "type": "s3",
        "url": "bucket-name/folder/",
    },
    "video_quality": "720",
    "callback_url": "https://your-server.example.com/callback",
}

response = requests.post(
    "https://webapi.oxylabs.io/v1/async/scrape/media",
    headers={"Authorization": "Bearer YOUR_API_KEY"},
    json=payload,
)

print(response.status_code)
print(response.json())
```

> Replace `YOUR_API_KEY`, the video URL, and the storage `url` with your own values. For storage setup and other details, follow the [Web API documentation](https://developers.oxylabs.io/api-reference/dedicated-scrapers/media-scrapers?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&groupid=877).

## Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Video URL. For TikTok: `tiktok.com/@{user}/video/{id}`, `tiktok.com/embed/{id}`, `vm.tiktok.com/{id}`, `vt.tiktok.com/{id}`. `http://`, `https://`, `www.` prefixes and query strings are accepted. |
| `storage` | object | Yes | Delivers the result to a storage bucket: `{"type": string, "url": string}`. `type` is `s3`, `s3_gzip`, `s3_compatible`, `gcs`, or `tos`. Async only. The `url` is not validated. |
| `video_quality` | string | No | `best`, `worst`, or a resolution: `144`, `360`, `480`, `720`, `1080`, `1440`, `2160` (4K), `4320` (8K). Default for TikTok: `720`. |
| `callback_url` | string | No | Webhook URL for the finished job. Malformed URLs are rejected with `400`. |

**Good to know**

- Storage types `s3`, `s3_gzip`, `s3_compatible`, and `tos` are validated. An invalid value returns `400` before the request is created.
- Videos that can't be downloaded fail with a media-specific error code (`11201`–`11304`). See [media error codes](https://developers.oxylabs.io/api-reference/errors-and-status-codes?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&groupid=877#media-specific-errors) in the documentation.

## Output

The TikTok media scraper is asynchronous: your request **submits a job**, it doesn't return the video. This is what happens next:

1. **Immediate response.** The API acknowledges the job with `202 Accepted`. Running the Python example above prints `202`.
2. **The video file.** When the job finishes, the downloaded video is uploaded to the storage bucket you set in `storage`, at the requested `video_quality`.
3. **Webhook (optional).** If you set a `callback_url`, the finished job is posted to that URL, so you don't need to poll.

#### JSON
```{
  "state": "pending",
  "params": {
    "url": "https://www.tiktok.com/@natgeo/video/7549930445127896333",
    "output": ["video"],
    "storage": {
      "type": "s3",
      "url": "bucket_name/tiktok/7529500856513765377.{{ extension }}"
    },
    "callback_url": "https://your-server.example.com/callback",
    "client_notes": null,
    "video_quality": "720"
  },
  "metadata": {
    "timestamp": 1795172895,
    "request_id": "7529500856513765377"
  }
}
```

| Outcome | What happens |
|---|---|
| Job submitted | `202 Accepted` |
| Job finished | The video file is in your storage bucket. The finished job is posted to your `callback_url`, if set. |
| Video can't be downloaded | The job fails with a media-specific error code (`11201`–`11304`). |
| Invalid storage type or malformed `callback_url` | The request is rejected with `400` before the job is created. |

## Practical use cases


Here are some ways developers use a TikTok video scraper like this one:

| Use case | What the scraper does |
| --- | --- |
| Build video archives | Saves TikTok videos to your own S3, GCS, S3-compatible or TOS bucket |
| Feed downstream pipelines | Delivers files to a bucket your processing or machine learning workflows already read |
| Collect media in bulk | Processes many video URLs in batch mode, with no download infrastructure of your own |
| Control storage cost and fidelity | Takes `worst` or a low resolution for lightweight files, `best`, 4K or 8K when quality matters |
| Automate with webhooks | Calls a `callback_url` as soon as a job finishes, so your own logic can run |
| Keep collection reproducible | Records the source URL and settings with each file, so a run can be repeated |

## Why choose Oxylabs

- **Delivery built in.** Files go straight to your storage bucket, with `s3`, `s3_gzip`, `s3_compatible`, `gcs`, and `tos` supported.
- **Predictable controls.** Set quality per request, from 144p to 8K, and rely on documented limits (12-hour max video length, 1-hour max download time).
- **Built for scale.** Async and batch modes fit high-volume workflows.
- **Event-driven.** Webhook callbacks let you react to finished jobs without polling.
- **Part of a broader product.** The same Web API also offers dedicated YouTube media scrapers for metadata, subtitles, downloads, channels, search, autocomplete, and trainability signals.
- **Documented errors.** Media-specific error codes make failed downloads easier to understand and handle.

## FAQ

**What does the TikTok media scraper do?**
It downloads a video from a TikTok URL and uploads it to your storage bucket.

**Which TikTok URL formats are supported?**
`tiktok.com/@{user}/video/{id}`, `tiktok.com/embed/{id}`, `vm.tiktok.com/{id}`, and `vt.tiktok.com/{id}`. The `http://`, `https://`, and `www.` prefixes and query strings are accepted.

**Is this a TikTok scraper API I can call from any language?**
Yes. It is an HTTP API, so you can call it from any language that can send a `POST` request. The examples above use cURL and Python.

**What video quality can I get?**
Use `best`, `worst`, or a specific resolution: `144`, `360`, `480`, `720`, `1080`, `1440`, `2160` (4K), or `4320` (8K). The default for TikTok is `720`.

**Where are the videos delivered?**
To your storage bucket. Supported types are `s3`, `s3_gzip`, `s3_compatible`, `gcs`, and `tos`.

**Which modes are supported?**
`async` and `batch`.

**Are there limits on video length or download time?**
Yes. The maximum video length is 12 hours and the maximum download time is 1 hour.

**How do I know when a job is done?**
Set a `callback_url`. Web API will send the finished job to that webhook.

**What happens if a video can't be downloaded?**
The job fails with a media-specific error code (`11201`–`11304`). See the [media error codes](https://developers.oxylabs.io/api-reference/errors-and-status-codes?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&groupid=877#media-specific-errors).

**Can I use the same endpoint for other platforms?**
The `/media` endpoint also supports BiliBili video URLs. Web API additionally offers dedicated YouTube media scrapers. See the [media scrapers documentation](https://developers.oxylabs.io/api-reference/dedicated-scrapers/media-scrapers?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&groupid=877).

## Learn more

- [Media scrapers documentation](https://developers.oxylabs.io/api-reference/dedicated-scrapers/media-scrapers?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&groupid=877)
- [Media error codes](https://developers.oxylabs.io/api-reference/errors-and-status-codes?utm_source=github&utm_medium=referral&utm_content=tiktok-media-scraper&groupid=877#media-specific-errors)
- [Web API repository](https://github.com/oxylabs/web-api)
- [Web API Agent-Skills](https://github.com/oxylabs/web-api-skills)

## Contact us

Questions about the TikTok media scraper or Web API? We're here to help.

- Email: [support@oxylabs.io](mailto:support@oxylabs.io)
- Live chat: available 24/7 on the Oxylabs website
- Oxylabs on [YouTube](https://www.youtube.com/channel/UCvVIcCb6kpeSVyRkZjGowQw)
- Discord: [join the community](https://discord.com/invite/Vvna2xy79b)

---

<p align="center">
  <sub>Made by <a href="https://github.com/oxylabs">Oxylabs</a>. If this repository helped you, consider giving it a ⭐</sub>
</p>
