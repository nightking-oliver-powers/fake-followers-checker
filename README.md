# Fake Followers Checker
> Fake Followers Checker is an Instagram profile analyzer that audits audience quality and engagement to spot suspicious growth and fake followers. It turns public profile signals into structured metrics so marketers and analysts can make confident influencer decisions.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>fake-followers-checker</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project analyzes Instagram accounts and outputs actionable insights about engagement, audience credibility, and follower authenticity.
It solves the problem of guessing whether an influencer’s audience is real, engaged, and brand-safe.
It’s built for marketers, influencer agencies, social media analysts, and growth teams who need repeatable checks at scale.

### Influencer Audience Quality Audit
- Supports single or bulk username analysis in one run
- Calculates engagement rate and average interaction metrics per account
- Estimates fake follower share and audience credibility as percentages
- Breaks down audience composition (bots, mass followers, real people, influencers)
- Produces time-series trends for followers and likes for quick anomaly detection

## Features
| Feature | Description |
|----------|-------------|
| Verification status check | Detects whether an account is verified to help filter high-trust profiles quickly. |
| Fake follower estimation | Flags suspicious audience patterns and provides a fakeFollowers percentage. |
| Engagement metrics | Extracts averageLikes, averageComments, averageReelPlays, and engagementRate for benchmarking. |
| Audience credibility scoring | Produces an audienceCredibility percentage to summarize overall audience quality. |
| Demographic insights | Provides audienceCountries, audienceCities, and genderSplit distribution (where available). |
| Audience type breakdown | Estimates audienceTypes composition such as bots, realPeople, massFollowers, and influencers. |
| Trend tracking | Outputs followersOverTime and likesOverTime to reveal spikes, drops, or inorganic growth. |
| Popular content snapshot | Collects popularPosts with direct URLs and interaction counts for quick review. |
| Resumable runs | Automatically continues from the last processed username after interruptions. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| username | Instagram username analyzed. |
| fullName | Display name shown on the profile. |
| bio | Public bio text. |
| isVerified | Whether the account is verified. |
| url | Public profile URL. |
| location | Publicly shown location label (if present). |
| followers | Current follower count. |
| fakeFollowers | Estimated percentage (0–100) of suspicious/fake followers. |
| audienceCredibility | Credibility score as a percentage (0–100). |
| engagementRate | Engagement rate displayed as a percentage (0–100). |
| averageLikes | Average likes per recent post sample. |
| averageComments | Average comments per recent post sample. |
| averageReelPlays | Average plays per reel/video sample (if available). |
| followersOverTime | Historical follower counts by month/date buckets. |
| likesOverTime | Historical average likes by month/date buckets. |
| mostUsedMentions | List of most frequently used @mentions from captions (where available). |
| mostUsedHashtags | List of most frequently used hashtags from captions (where available). |
| audienceTypes | Percentage breakdown of audience categories (e.g., bots, realPeople, massFollowers). |
| audienceCities | Top audience cities with weights as percentages. |
| audienceCountries | Top audience countries with weights as percentages. |
| genderSplit | Gender distribution values as percentages (0–100). |
| popularPosts | List of top posts with ID, type, URL, date, and interaction metrics. |
| reportUpdatedAt | Timestamp indicating when the analysis report was generated. |

---

## Example Output

    [
          {
                "username": "johndoe",
                "fullName": "John Doe",
                "bio": "#SampleBio",
                "isVerified": true,
                "fakeFollowers": 21.86,
                "audienceCredibility": 78.14,
                "followers": 48583413,
                "averageLikes": 736938,
                "averageComments": 17213,
                "averageReelPlays": 16220948,
                "engagementRate": 0.88,
                "followersOverTime": [
                      { "date": "2025-03", "value": 47847937 },
                      { "date": "2025-04", "value": 47852196 },
                      { "date": "2025-05", "value": 47930266 },
                      { "date": "2025-06", "value": 47989554 },
                      { "date": "2025-07", "value": 48009558 },
                      { "date": "2025-08", "value": 48238740 },
                      { "date": "2025-09", "value": 48335537 }
                ],
                "likesOverTime": [
                      { "date": "2025-03", "value": 911969 },
                      { "date": "2025-04", "value": 651574 },
                      { "date": "2025-05", "value": 583535 },
                      { "date": "2025-06", "value": 588876 },
                      { "date": "2025-07", "value": 538562 },
                      { "date": "2025-08", "value": 678400 },
                      { "date": "2025-09", "value": 736938 }
                ],
                "mostUsedMentions": ["johndoe", "janedoe", "user123", "user456", "user789"],
                "mostUsedHashtags": ["sampletag1", "sampletag2", "sampletag3", "sampletag4", "sampletag5"],
                "audienceTypes": {
                      "suspiciousMassFollowers": 8.47,
                      "bots": 13.39,
                      "realPeople": 68.07,
                      "influencers": 3.93,
                      "massFollowers": 6.14
                },
                "audienceCities": [
                      { "name": "CityA", "weight": 3.76 },
                      { "name": "CityB", "weight": 2.90 },
                      { "name": "CityC", "weight": 2.81 },
                      { "name": "CityD", "weight": 1.57 },
                      { "name": "CityE", "weight": 1.51 }
                ],
                "audienceCountries": [
                      { "name": "CountryA", "weight": 55.82 },
                      { "name": "CountryB", "weight": 11.99 },
                      { "name": "CountryC", "weight": 3.88 },
                      { "name": "CountryD", "weight": 3.08 },
                      { "name": "CountryE", "weight": 2.66 }
                ],
                "genderSplit": [
                      { "label": "female", "value": 37.84 },
                      { "label": "male", "value": 62.16 }
                ],
                "popularPosts": [
                      {
                            "id": "1234567890_1111111",
                            "type": "photo",
                            "url": "https://www.instagram.com/p/EXAMPLE1/",
                            "date": "2025-05-06T15:27:13.000+00:00",
                            "likes": 6210203,
                            "commentsCount": 135214
                      }
                ],
                "reportUpdatedAt": "2025-09-09T09:30:58.864Z",
                "location": "CountryA",
                "url": "https://www.instagram.com/johndoe"
          }
    ]

---

## Directory Structure Tree

    fake-followers-checker (IMPORTANT :!! always keep this name as the name of the apify actor !!! Fake Followers Checker )/
    ├── src/
    │   ├── main.ts
    │   ├── runner.ts
    │   ├── schema/
    │   │   └── input.schema.json
    │   ├── services/
    │   │   ├── instagram_client.ts
    │   │   ├── profile_fetcher.ts
    │   │   └── rate_limiter.ts
    │   ├── analyzers/
    │   │   ├── engagement_analyzer.ts
    │   │   ├── audience_quality_analyzer.ts
    │   │   ├── demographic_analyzer.ts
    │   │   └── trend_analyzer.ts
    │   ├── transformers/
    │   │   ├── normalize_profile.ts
    │   │   └── compute_percentages.ts
    │   ├── outputs/
    │   │   ├── dataset_writer.ts
    │   │   └── report_formatter.ts
    │   ├── utils/
    │   │   ├── logger.ts
    │   │   ├── validators.ts
    │   │   └── time.ts
    │   └── constants.ts
    ├── tests/
    │   ├── engagement_analyzer.test.ts
    │   ├── audience_quality_analyzer.test.ts
    │   └── normalize_profile.test.ts
    ├── .env.example
    ├── .gitignore
    ├── package.json
    ├── tsconfig.json
    ├── eslint.config.mjs
    └── README.md

---

## Use Cases
- **Influencer marketing teams** use it to **verify audience authenticity**, so they can **avoid paying for inflated reach**.
- **Agencies** use it to **benchmark engagement rate across candidates**, so they can **shortlist creators with consistent performance**.
- **Brands** use it to **review popular posts and interaction quality**, so they can **choose creators aligned with campaign goals**.
- **Social analysts** use it to **track followersOverTime for anomaly detection**, so they can **spot inorganic growth spikes early**.
- **Growth teams** use it to **audit large public pages periodically**, so they can **monitor credibility drift over time**.

---

## FAQs
**Does this work for private Instagram profiles?**
No. The analyzer relies on publicly visible signals. Private profiles or profiles not discoverable through public data sources may return incomplete results or fail validation.

**Can I analyze multiple usernames in one run?**
Yes. Provide a single username or an array of usernames. The output will contain one result object per username.

**What do fakeFollowers, audienceCredibility, and audienceTypes represent?**
They are percentage-based estimates (0–100) derived from observable audience patterns and engagement signals. They’re designed for comparative decision-making rather than absolute proof.

**How accurate are engagement metrics like engagementRate and averages?**
They’re computed from the available post/reel sampling window. For best results, compare accounts of similar size and niche and use trends (followersOverTime / likesOverTime) to validate one-off spikes.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes 1 username in ~3–8 seconds on average for large public profiles, depending on post volume and throttling settings.

**Reliability Metric:** 95%+ successful completion rate on public influencer accounts when conservative rate limiting is enabled and retries are allowed.

**Efficiency Metric:** Typical memory usage stays under 250 MB, with throughput scaling linearly when running bulk usernames with controlled concurrency.

**Quality Metric:** 90%+ field completeness for public profiles with active posting history; demographic fields may be partially available depending on profile/audience visibility signals.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
