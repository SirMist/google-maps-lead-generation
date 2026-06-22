[Google Maps Lead Generation](https://apify.com/scraplib/google-maps-lead-generation?fpr=data)

# 📍 Google Maps Business Data Scraper for Apify

Extract **complete business details**, including **emails**, **phone numbers**, **social media links**, **opening hours**, and more directly from Google Maps listings. This powerful Apify actor helps you automate **lead generation**, **market research**, and **business outreach** at scale.

---

## 🚀 Use Cases

- Generate verified **B2B leads** for outreach or cold email campaigns
- Build targeted **contact lists** from local businesses
- Perform **market research** or competitor analysis
- Enrich CRM or sales databases with **real business info**

---

## 🔍 Features

✅ **Full Business Details**

- Name, category, rating, number of reviews
- Full address, phone number, website
- Business status, opening hours
- Booking/reservation links
- Google Maps listing URL

✅ **Contact Discovery**

- Emails extracted from business websites
- Social media links:

- Facebook, Instagram, Twitter/X
- LinkedIn, YouTube, TikTok, Pinterest

✅ **Performance Optimized**

- Parallel scraping with browser pooling
- Automatic pagination and smart delays
- Duplicate prevention and memory-efficient design

---

## Input Configuration

```
{
    "searchTerms": ["restaurants"],     // List of business types or keywords to search for
    "location": "New York",           // Location to search within (e.g., "New York, NY")
    "maxResults": 100                 // Maximum number of results to collect (default: 10)
}
```

### Input Parameters

| Field | Type | Description |
| --- | --- | --- |
| `searchTerms` | array | List of business types or keywords to search for |
| `location` | string | Location to search within (e.g., "New York, NY") |
| `maxResults` | number | Maximum number of results to collect (default: 10) |

## Output Format

The actor saves results to the default dataset in the following format:

```
{
    name: string | null;              // Business name
    category: string | null;          // Business category
    rating: number | null;            // Rating (0-5)
    totalReviews: number | null;      // Number of reviews
    address: string | null;           // Full address
    phone: string | null;             // Phone number
    website: string | null;           // Website URL
    businessStatus: string | null;    // Operating status
    hours: {                          // Operating hours
        open: string;
        close: string;
    } | null;
    bookingLinks: string | null;      // Booking/reservation links
    googleMapsUrl: string;            // Google Maps listing URL
    emails: string[];                 // Discovered email addresses
    socialLinks: {                    // Social media profiles
        facebook?: string;            // Facebook profile URL
        instagram?: string;           // Instagram profile URL
        twitter?: string;             // Twitter/X profile URL
        linkedin?: string;            // LinkedIn company/profile URL
        youtube?: string;             // YouTube channel URL
        tiktok?: string;             // TikTok profile URL
        pinterest?: string;           // Pinterest profile URL
    };
}
```

## Performance Optimization

- Uses browser pooling
- Implements smart delays
- Efficiently manages memory usage
- Handles pagination automatically

## Tips

1. Start with a small `maxResults` to test the output
2. Use specific search terms for better targeting
3. Include country/city in location for precise targeting
4. Monitor memory usage for large extractions

## Support

- For technical questions, contact the developer through email at [coredev.dan@gmail.com](mailto:coredev.dan@gmail.com)
- For issues and feature requests, create an issue in the Isuues section

Google Maps scraper, Google Maps lead extractor, Extract emails from Google Maps, Google Maps business scraper, Google Maps contact extractor, Google Maps email scraper, Scrape Google Maps business data, Apify Google Maps scraper, Lead generation from Google Maps, Google Maps B2B leads, Social media scraper Google Maps, Extract phone numbers from Google Maps, Business data scraper, Local business lead generator, Google Maps business listings, Scraping business details from Google, Google Maps automation tool, Google Maps contact information, Google Maps crawler, Extract social profiles from websites, How to extract contact details from Google Maps, Scrape emails, phone numbers, and social media from business listings, Build targeted email lists from Google Maps, B2B email scraper from Google Maps listings, Scraping local business data for lead generation, Extract LinkedIn, Facebook, and Instagram from Google Maps businesses, Apify actor, No-code web scraper, Headless browser scraping, Dataset export, JSON output, Puppeteer crawler, Smart scraper automation -->