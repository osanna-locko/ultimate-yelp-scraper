# Ultimate Yelp Scraper
> A powerful Yelp data extraction tool that collects business details, events, reviews, menus, images, and more at scale. Built for reliability and flexibility, this scraper helps analysts, researchers, and developers quickly gather structured Yelp data.
> Ideal for automating lead generation, market research, and competitive analysis using Yelp’s public data.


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
  If you are looking for <strong>Ultimate Yelp Scraper</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
The **Ultimate Yelp Scraper** automates the process of gathering structured data from Yelp pages including business listings, individual business details, events, collections, reviews, and photos.
It solves the challenges of manual data collection, inconsistent information formats, and time-consuming research tasks.
Designed for data professionals, engineers, and researchers who need clean, high-volume Yelp data on demand.

### Why This Scraper Matters
- Automates complex multi-page Yelp navigation.
- Extracts consistent, structured data for analytics.
- Supports search queries, lists, collections, and event pages.
- Handles large-scale review and photo scraping.
- Offers user-defined limits for speed and cost control.

## Features
| Feature | Description |
|--------|-------------|
| Unlimited Review Scraping | Collect all available reviews with pagination controls. |
| Detailed Business Data | Extracts addresses, photos, menus, amenities, hours, categories, and more. |
| Flexible Search | Supports keyword and location-based searches. |
| Event Scraping | Retrieves public Yelp event details and subscriber information. |
| Collections Scraping | Extracts user-made Yelp collections and their contents. |
| Photo Extraction | Optionally fetch all or limited photos per business. |
| Proxy Support | Built-in proxy configuration for stable and safe operation. |
| Extendable Output | Custom mapping and jQuery-based extraction extensions. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| businessId | Unique identifier of the business. |
| type | Object type such as business or event. |
| title | Business or event title/name. |
| url | Direct Yelp URL for the entity. |
| rating | Star rating value. |
| reviewCount | Number of reviews on Yelp. |
| address | Full address object with formatted details. |
| coordinates | Latitude/longitude pairs for mapping. |
| categories | Array of business or event categories. |
| primaryPhoto | Main image URL of the entity. |
| reviews | Array of structured reviews with user and metadata. |
| operationHours | Daily operating hours. |
| amenities | Full list of available business amenities. |
| menu | Menu link if available. |
| website | Official business website. |
| phoneNumber | Contact number. |
| media | Array of available media URLs. |
| eventFields | Event-specific fields like date, price, description, subscribers. |

---

## Example Output


    {
      "businessId": "rbcOzsLyUv4D8H1VyfKhcQ",
      "type": "business",
      "url": "https://www.yelp.com/biz/good-grill-express-los-angeles-2",
      "title": "Good Grill Express",
      "rating": 2.9,
      "reviewCount": 44,
      "categories": ["Mexican", "Seafood", "American"],
      "address": {
        "city": "Los Angeles",
        "regionCode": "CA",
        "formatted": "210 E Olympic Blvd 108-127\nSte 127-108\nLos Angeles, CA 90015"
      },
      "reviews": [
        {
          "userName": "Johanna T.",
          "rating": 5,
          "review": "I have a business in the neighborhood..."
        }
      ]
    }

---

## Directory Structure Tree


    Ultimate Yelp Scraper/
    ├── src/
    │   ├── index.js
    │   ├── extractors/
    │   │   ├── businessParser.js
    │   │   ├── eventParser.js
    │   │   ├── reviewParser.js
    │   │   └── photoParser.js
    │   ├── utils/
    │   │   ├── request.js
    │   │   └── helpers.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample-input.json
    │   └── sample-output.json
    ├── package.json
    └── README.md

---

## Use Cases
- **Market analysts** use it to collect local business metadata, enabling them to track trends and competitive landscapes.
- **Restaurant consultants** extract reviews and menus to understand customer sentiment and pricing patterns.
- **Developers** automate lead generation by pulling business information for sales pipelines.
- **Researchers** analyze event activity and community interactions using structured Yelp event data.
- **Local marketing teams** gather images, ratings, and feedback to improve business listings.

---

## FAQs
**Q1: Can I limit the number of items the scraper collects?**
Yes—use the `maxItems` parameter to set a hard limit on the number of records collected.

**Q2: Does the scraper support review pagination?**
Absolutely. You can control both the starting and ending review pages for precise review scraping.

**Q3: Can I extract photos for each business?**
Yes. Enable `includePhotos` and optionally define `endPageForPhotos` to limit how many photo pages get scraped.

**Q4: What kind of URLs can be used in `startUrls`?**
Business detail pages, search results, collections, event pages, and collection detail links are fully supported.

---

### Performance Benchmarks and Results

**Primary Metric:** Scrapes approximately 100 business listings in ~2 minutes under optimal network conditions.

**Reliability Metric:** Maintains a high success rate due to structured request handling and robust pagination logic.

**Efficiency Metric:** Typically consumes lightweight compute resources even with reviews and photos enabled, thanks to optimized request scheduling.

**Quality Metric:** Produces complete and consistent datasets with enriched metadata across business, reviews, photos, and event fields, ensuring high analytical value.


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
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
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
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
