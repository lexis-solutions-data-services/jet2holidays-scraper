# Jet2Holidays Scraper

![Jet2Holidays Scraper](https://i.ibb.co/schjmV9/Screenshot-2025-10-27-at-3-25-02-PM.png)

This Apify actor allows you to scrape holiday package data from Jet2Holidays (`jet2holidays.com`), one of the UK's leading package holiday providers. Extract comprehensive hotel and holiday information including pricing, availability, facilities, room details, and travel information — perfect for travel market research, price comparison, and holiday planning platforms.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-I8GsWnehgBMBvaeEl-MEHXx7mDo2-Jet2-Net-Zero-Logos_2022_Secondary-Red.png" alt="Jet2Holidays Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/jet2holidays-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


---


## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `1.0.1` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `jet2holidays-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## 🚀 Key Features

- 🔎 Scrape listings from Jet2Holidays search pages or individual hotel detail pages
- 🏨 Extract detailed hotel information (ratings, facilities, reviews, images)
- 💰 Comprehensive pricing data across multiple board types and room options
- 📍 Location data with coordinates and resort information
- ✈️ Flight and travel details (airports, dates, duration)
- 🛏️ Detailed room type information with facilities and images
- 🌐 Proxy support for stable, anonymous scraping

---

## ❓ Why Use This Actor

- ✅ Automate holiday package data collection from Jet2Holidays
- ✅ Save hours of manual browsing and price comparison
- ✅ Build datasets for travel market analysis and price tracking
- ✅ Monitor holiday availability and pricing trends
- ✅ Integrate data into travel comparison platforms
- ✅ Research hotel ratings, facilities, and customer reviews

---

## 👥 Who Is This Actor Suitable For?

- ✈️ Travel agencies and tour operators
- 📈 Travel market researchers and analysts
- 🧠 Data scientists studying tourism trends
- 🧰 Developers building travel comparison platforms
- 📚 Academic researchers studying travel markets
- 💼 Price monitoring and competitive intelligence teams

---

## 📥 Input Schema

The actor accepts the following input parameters:

```json
{
  "startUrls": [
    {
      "url": "https://www.jet2holidays.com/search/results?airport=4&date=29-10-2025&duration=4&occupancy=r2c&destination=1_38&sortorder=1&page=1"
    },
    {
      "url": "https://www.jet2holidays.com/holidays/costa-del-sol/estepona/gran-hotel-elba-estepona-and-thalasso-spa"
    }
  ],
  "maxItems": 100,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"],
    "apifyProxyCountry": "GB"
  }
}
```

### Input Parameters

- **startUrls** (required): Array of Jet2Holidays search or detail URLs to scrape
- **maxItems** (optional): Maximum number of holidays to scraped.
- **proxyConfiguration** (optional): Proxy settings for anonymous scraping (recommended)

---

## 📤 Output Schema

Each scraped holiday package returns the following structured data:

```json
{
  "hotelId": 12345,
  "hotelName": "Gran Hotel Elba Estepona & Thalasso Spa",
  "resort": "Estepona",
  "area": "Costa del Sol",
  "destination": "Spain",
  "rating": 5,
  "tripAdvisorRating": "4.5",
  "tripAdvisorReviewCount": 2847,
  "customerRating": 4.7,
  "reviewCount": 1523,
  "url": "https://www.jet2holidays.com/holidays/costa-del-sol/estepona/gran-hotel-elba-estepona-and-thalasso-spa",
  "images": [
    "https://images.jet2holidays.com/hotel-12345-pool.jpg",
    "https://images.jet2holidays.com/hotel-12345-beach.jpg"
  ],
  "keySellingPoints": [
    "Beachfront location",
    "Spa & wellness centre",
    "Family friendly",
    "All inclusive available"
  ],
  "location": {
    "latitude": 36.4273,
    "longitude": -5.1486
  },
  "prices": [
    {
      "boardType": "Room Only",
      "totalPrice": 1249.99,
      "pricePerPerson": 624.99,
      "discount": 150.00,
      "deposit": 60.00
    },
    {
      "boardType": "Half Board",
      "totalPrice": 1549.99,
      "pricePerPerson": 774.99,
      "discount": 200.00,
      "deposit": 60.00
    }
  ],
  "facilities": [
    {
      "category": "Pool & Beach",
      "items": [
        {
          "title": "Outdoor Pool",
          "description": "Large outdoor swimming pool with sun terrace"
        },
        {
          "title": "Beach Access",
          "description": "Direct access to sandy beach"
        }
      ]
    },
    {
      "category": "Dining",
      "items": [
        {
          "title": "Main Restaurant",
          "description": "Buffet-style restaurant serving international cuisine"
        },
        {
          "title": "Pool Bar"
        }
      ]
    }
  ],
  "overview": "The Gran Hotel Elba Estepona is a luxurious 5-star beachfront resort...",
  "departureAirport": "Manchester",
  "departureAirportCode": "MAN",
  "destinationAirportCode": "AGP",
  "departureDate": "2025-10-29",
  "returnDate": "2025-11-02",
  "duration": 4,
  "adults": 2,
  "children": 0,
  "boardType": "Half Board",
  "rooms": [
    {
      "roomId": 101,
      "name": "Standard Double Room",
      "sleeps": {
        "minimum": 1,
        "maximum": 2
      },
      "facilities": [
        "Air conditioning",
        "Balcony",
        "Free WiFi",
        "Safe"
      ],
      "description": "Comfortable double room with modern amenities",
      "images": [
        "https://images.jet2holidays.com/room-101-1.jpg"
      ]
    }
  ],
  "season": "Winter 2025/26",
  "scrapedAt": "2025-10-27T08:22:15.123Z",
  "enriched": true
}
```

### Output Fields

- **Core Hotel Info**: ID, name, resort, area, destination, ratings
- **Reviews**: TripAdvisor and customer ratings with review counts
- **Media**: Multiple hotel and room images
- **Pricing**: Detailed price breakdown by board type with discounts
- **Facilities**: Categorized hotel facilities with descriptions
- **Travel Details**: Airports, dates, duration, occupancy
- **Room Information**: Detailed room types with facilities and images
- **Metadata**: Scraping timestamp and enrichment status

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!
