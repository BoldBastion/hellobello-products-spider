[Hellobello Products Spider](https://apify.com/getdataforme/hellobello-products-spider?fpr=data)

## Introduction

The Hellobello Products Spider is a powerful Apify Actor designed to scrape detailed product information from Hellobello.com, a popular online retailer specializing in baby and toddler products. This scraper extracts comprehensive data including product names, descriptions, images, pricing, availability, and variant details, enabling users to gather actionable insights efficiently. Ideal for e-commerce professionals, researchers, and businesses seeking accurate, structured data for market analysis or competitive monitoring.

## Features

- **Comprehensive Data Extraction**: Scrapes product details, offers, variants, and tracking information from Hellobello product pages.
- **High Reliability**: Utilizes robust scraping techniques with built-in error handling to ensure data accuracy.
- **Proxy Support**: Integrates Apify's proxy configuration for residential IPs, helping avoid IP bans and ensuring smooth operation.
- **Structured Output**: Delivers clean, JSON-formatted data compatible with various export formats like CSV and Excel.
- **Scalable Performance**: Handles multiple URLs efficiently, making it suitable for batch processing.
- **Real-Time Availability**: Captures current stock status and pricing for up-to-date insights.
- **Easy Integration**: Seamlessly works within the Apify platform for automated workflows.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes | A list of URLs to scrape product data from Hellobello.com. Each URL should point to a specific product page. | `["https://www.hellobello.com/products/diapers"]` |
| proxyConfiguration | object | No | Configures proxy settings to mask the scraper's origin and improve success rates. Defaults to using Apify's residential proxies. | `{"useApifyProxy": true, "apifyProxyGroups": ["RESIDENTIAL"]}` |

## Example Usage

To run the actor, provide the input parameters in JSON format. Here's an example:

```
{
  "Urls": ["https://www.hellobello.com/products/diapers"],
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

The actor will output a JSON array of product data. Example output:

```
[
  {
    "product": {
      "name": "Diapers",
      "url": "https://www.hellobello.com/products/diapers",
      "description": "Serious leak protection. Seriously soft. Insanely cute. (You can\u2019t be serious all the time.)",
      "brand": "hello_bello",
      "images": [
        "https://hellobellocdn.com/cdn-cgi/image/width=1200,quality=75,format=jpeg,metadata=copyright/https://media.hellobellocdn.com/BusyBees_BalloonBuddies.png"
      ]
    },
    "offers": [
      {
        "availability": "https://schema.org/InStock",
        "price": "12.99",
        "currency": "USD",
        "offer_url": "https://www.hellobello.com/products/diapers?item=683c710d037ee24a45e1fec9",
        "variant_name": "N / Busy Bees // Diapers",
        "sku": "HBJUMBUSYBEESZNBCT32",
        "variant_image": "https://hellobellocdn.com/cdn-cgi/image/width=1200,quality=75,format=jpeg,metadata=copyright/https://media.hellobellocdn.com/BusyBees-2.png",
        "weight": 0,
        "weight_unit": "POUNDS",
        "variant_url": "https://www.hellobello.com/products/diapers?item=683c710d037ee24a45e1fec9"
      }
      // Additional offers...
    ],
    "tracking_data": {
      "Name": "Diapers",
      "ProductID": "6979301408827",
      "ImageURL": "https://hellobellocdn.com/cdn-cgi/image/width=1200,quality=75,format=jpeg,metadata=copyright/https://media.hellobellocdn.com/BusyBees_BalloonBuddies.png",
      "URL": "https://www.hellobello.com/products/diapers",
      "Brand": "hello_bello",
      "Price": "$12.99"
    }
  }
]
```

## Use Cases

- **Market Research**: Analyze product trends, pricing strategies, and consumer preferences in the baby products market.
- **Competitive Intelligence**: Monitor competitors' offerings, stock levels, and pricing on Hellobello.
- **Price Monitoring**: Track price changes and availability for dynamic pricing adjustments.
- **Content Aggregation**: Collect product data for building comparison sites or catalogs.
- **Academic Research**: Gather data for studies on e-commerce patterns or consumer behavior.
- **Business Automation**: Integrate into workflows for automated data collection and reporting.

## Installation and Usage

1. Search for "Hellobello Products Spider" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters (e.g., provide URLs and proxy settings).
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The actor outputs a JSON array of objects, each representing a scraped product. Key fields include:

- **product**: Core details like name, URL, description, brand, and images.
- **offers**: An array of variant-specific data, including availability, price, currency, SKU, and images.
- **tracking_data**: Simplified fields for easy tracking, such as name, product ID, image URL, and price.

Data is structured for easy parsing and integration into databases or analytics tools.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---