# Youtube Channel & User Scraper (Pay Per Result)

> A powerful YouTube channel and user data scraper designed for high-volume, flexible, and accurate data extraction.
> This tool retrieves in-depth channel insights, supports geotargeting, and delivers fast, cost-effective results for researchers, marketers, and analysts.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>🏯 Youtube Channel & User Scraper (Pay Per Result)</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This scraper collects detailed information from YouTube channels, including metadata, engagement metrics, keywords, tags, locations, and more.
It solves the challenges of manual research and limited API access by providing a scalable, reliable tool for bulk channel discovery and analysis.
Ideal for marketers, analysts, content creators, lead generation teams, and data-driven organizations.

### Why This Scraper Matters

- Retrieve complete, structured YouTube channel information automatically.
- Search channels using keywords, countries, languages, and advanced filters.
- Perform large-scale discovery with high speed and reliable output.
- Supports both direct URLs and keyword-based search workflows.
- Designed for precision, scale, and maximum flexibility.

## Features

| Feature | Description |
|--------|-------------|
| Query Wizard | Build powerful search queries without understanding complex syntax. |
| Keyword, Country & Language Search | Target channels based on keywords, regions, and languages. |
| Geotargeting | Collect localized results using gl/hl parameters. |
| Extremely Fast | Processes hundreds of channels per second depending on input. |
| Affordable at Scale | Optimized for high-volume channel extraction at low cost. |
| Detailed Channel Metadata | Retrieves subscribers, tags, keywords, description, and availability. |
| Flexible Input Options | Accepts URL lists, handles, or search keywords. |
| No Proxy Required | Works without additional proxy configuration. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|------------|------------------|
| type | The type of item returned (e.g., "channel"). |
| id | Unique YouTube channel identifier. |
| name | Channel’s display name. |
| thumbnails | List of channel avatar URL variations. |
| isVerified | Indicates whether the channel is verified. |
| isVerifiedArtist | Shows whether the channel is an official artist profile. |
| url | Direct link to the channel. |
| description | Channel description text. |
| subscriberCount | The number of subscribers. |
| videosCount | Total number of videos on the channel. |
| keywords | Channel-related keywords extracted from metadata. |
| availableCountries | List of countries where the channel is available. |
| tags | Tags associated with the channel. |

---

## Example Output


    [
        {
            "type": "channel",
            "id": "UCX6OQ3DkcsbYNE6H8uQQuVA",
            "name": "MrBeast",
            "thumbnails": [
                {
                    "url": "https://yt3.googleusercontent.com/...=s176-no-rj",
                    "width": 176,
                    "height": 176
                },
                {
                    "url": "https://yt3.googleusercontent.com/...=s88-no-rj",
                    "width": 88,
                    "height": 88
                },
                {
                    "url": "https://yt3.googleusercontent.com/...=s48-no-rj",
                    "width": 48,
                    "height": 48
                }
            ],
            "isVerified": true,
            "isVerifiedArtist": false,
            "isModerator": false,
            "isFamilySafe": true,
            "url": "https://www.youtube.com/@MrBeast",
            "description": "SUBSCRIBE FOR A COOKIE!...",
            "subscriberCount": "244M subscribers",
            "videosCount": "780 videos",
            "keywords": "mrbeast6000 beast mrbeast Mr.Beast mr",
            "availableCountries": ["NG","SV","SK","MY"],
            "tags": ["mrbeast6000","beast","mrbeast","Mr.Beast","mr"]
        }
    ]

---

## Directory Structure Tree


    Youtube Channel & User Scraper (Pay Per Result)/
    ├── src/
    │   ├── main.js
    │   ├── utils/
    │   │   ├── parser.js
    │   │   ├── validator.js
    │   │   └── geo.js
    │   ├── extractors/
    │   │   ├── channelExtractor.js
    │   │   └── searchExtractor.js
    │   ├── services/
    │   │   └── youtubeClient.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── tests/
    │   ├── extractor.test.js
    │   └── parser.test.js
    ├── package.json
    └── README.md

---

## Use Cases

- **Lead generation teams** use it to discover channels matching demographic or niche criteria, enabling targeted outreach campaigns.
- **Marketing agencies** research competitive channels to plan sponsorships, ad placements, and influencer collaborations.
- **Market analysts** track channel growth and audience trends to support strategic business insights.
- **Content creators** analyze competitors and find partnership opportunities within their niche.
- **Brand managers** identify relevant channels for brand deals, product launches, and promotions.

---

## FAQs

**Q: Why am I getting fewer results than expected?**
A: Check your `maxItems` setting and ensure your search parameters are not too restrictive. Broader keywords or country settings usually yield more data.

**Q: Why are some outputs missing fields?**
A: Some YouTube channels do not expose every data point publicly. Review all stored outputs via the storage viewer to confirm completeness.

**Q: Why am I not getting any results from keyword search?**
A: Verify that the language (`hl`) and location (`gl`) settings match a region where those keywords return results.

**Q: Can I process very large batches?**
A: Yes, but for optimal stability, break extremely large lists into smaller chunks to avoid rate-related throttling or log-skipping events.

---

## Performance Benchmarks and Results

**Primary Speed Metric:** Capable of processing hundreds of channels per second depending on query type and filters.
**Reliability Metric:** Designed for a high success rate with consistent data retrieval across diverse channel profiles.
**Efficiency Metric:** Handles large datasets with minimal resource overhead due to optimized extraction logic.
**Quality Metric:** Provides high-completeness data with consistent metadata across multiple countries, languages, and query methods.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/za2122/footer-section/blob/main/media/review3.gif" alt="Review 3" width="35%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        “Exceptional results, clear communication, and flawless delivery. Bitbash nailed it.”
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
